# Voice Services Architecture — CPaaS ⇄ SBC Integration

This document describes the **network architecture** for integrating voice
services between the **application (CPaaS — Communications Platform as a
Service)** and the **SBC (Session Border Controller)**, and explains the
**signaling and media flow for inbound and outbound calls**.

---

## 1. Glossary

| Term | Meaning |
|------|---------|
| **CPaaS** | Communications Platform as a Service. The cloud application that exposes voice APIs/SDKs, runs call control/application logic, and terminates/originates SIP sessions. |
| **SBC** | Session Border Controller. The security and interworking element that sits at the border between the CPaaS/enterprise network and external networks (carriers/PSTN). |
| **PSTN** | Public Switched Telephone Network. |
| **SIP Trunk** | A SIP-based connection between the SBC and an ITSP/carrier that carries call signaling. |
| **SIP** | Session Initiation Protocol — signaling (call setup/teardown). Ports: 5060 (UDP/TCP), 5061 (TLS). |
| **RTP / SRTP** | (Secure) Real-time Transport Protocol — the media (audio) stream. |
| **B2BUA** | Back-to-Back User Agent. The SBC (and often the CPaaS) act as a B2BUA, fully terminating one call leg and originating another. |
| **ITSP** | Internet Telephony Service Provider / carrier. |
| **DID** | Direct Inward Dialing number (a phone number that routes to the platform). |

---

## 2. Design Goals

The SBC is intentionally placed between the CPaaS platform and the external
world so that the CPaaS application servers are **never directly exposed** to
the carrier or the public internet. The SBC provides:

- **Security & topology hiding** — hides internal CPaaS IPs/topology, mitigates
  DoS/DDoS and SIP fraud/toll fraud, and enforces an access control list (ACL)
  of trusted carrier IPs.
- **SIP normalization / header manipulation** — rewrites headers, methods, and
  SDP so that carrier quirks never reach the CPaaS application.
- **Media handling** — anchors/relays RTP, performs NAT traversal, and (where
  needed) **transcoding** between codecs (e.g., G.711 ↔ Opus / G.729).
- **Encryption interworking** — bridges secure internal media (TLS/SRTP) with
  carrier-facing transport (often unencrypted SIP/RTP on private trunks).
- **Routing & load balancing** — least-cost / policy routing across multiple
  carriers and across CPaaS media/signaling nodes, with failover.
- **Demarcation** — a single, monitorable boundary for QoS, CDRs, and SLAs.

---

## 3. Network Architecture

### 3.1 High-level component view

```mermaid
flowchart LR
    subgraph EXT["External Networks"]
        PSTN["PSTN / Mobile Networks"]
        CARRIER["Carrier / ITSP<br/>(SIP Trunks)"]
        PSTN --- CARRIER
    end

    subgraph DMZ["Border / DMZ"]
        SBC["Session Border Controller (SBC)<br/>B2BUA · Security · NAT · Transcoding"]
    end

    subgraph CPAAS["CPaaS Platform (Cloud)"]
        SIPSVC["SIP Signaling Servers<br/>(SIP Proxy / Registrar / B2BUA)"]
        MEDIA["Media Servers<br/>(RTP/SRTP · IVR · Recording · Conferencing)"]
        APPLOGIC["Call-Control / App Logic<br/>(call routing, business rules)"]
        API["Public API & Webhook Layer<br/>(REST / WebSocket / Webhooks)"]
        DB["Config / CDR / State Store"]
    end

    subgraph CUST["Customer / Tenant Application"]
        APP["Customer App / Backend<br/>(uses CPaaS APIs & SDKs)"]
        WEBRTC["WebRTC / SIP Endpoints<br/>(softphones, browsers, apps)"]
    end

    CARRIER <-->|"SIP 5060/5061 + RTP/SRTP"| SBC
    SBC <-->|"SIP/TLS 5061 + SRTP (private)"| SIPSVC
    SBC <-->|"RTP/SRTP media"| MEDIA
    SIPSVC <--> APPLOGIC
    MEDIA <--> APPLOGIC
    APPLOGIC <--> DB
    APPLOGIC <--> API
    API <-->|"HTTPS / Webhooks"| APP
    WEBRTC <-->|"WebRTC / SIP over TLS"| SIPSVC
    WEBRTC <-->|"SRTP"| MEDIA
```

### 3.2 Signaling vs. media planes

Voice integration always separates two planes. Keeping them distinct is the key
to understanding the call flows in Section 4.

```mermaid
flowchart LR
    CARRIER["Carrier / PSTN"]
    SBC["SBC"]
    CPAAS["CPaaS<br/>(SIP + Media servers)"]

    CARRIER -.->|"Signaling — SIP (INVITE/200/ACK/BYE)"| SBC
    SBC -.->|"SIP (normalized, TLS)"| CPAAS
    CARRIER ==>|"Media — RTP/SRTP (audio)"| SBC
    SBC ==>|"RTP/SRTP (anchored)"| CPAAS
```

- **Dotted lines = Signaling (SIP):** sets up, modifies, and tears down calls.
- **Solid lines = Media (RTP/SRTP):** carries the actual audio. The SBC
  **anchors** media so RTP does not flow directly between the carrier and the
  CPaaS media servers — this enables NAT traversal, transcoding, recording, and
  topology hiding.

### 3.3 Deployment / redundancy notes

- The SBC is typically deployed as an **HA pair** (active/standby or
  active/active) behind a virtual IP, with the carrier ACL pinned to the SBC's
  public signaling IPs.
- CPaaS **signaling** and **media** servers scale horizontally; the SBC
  load-balances across them and reroutes on failure.
- Connectivity to carriers can be over the public internet (SIP/TLS + SRTP),
  a private interconnect/VPN, or direct cross-connect, depending on the SLA.

---

## 4. Call Flows

The general principle for both directions:

> The **SBC is the single SIP/RTP touch point** for the carrier. The CPaaS
> platform only ever talks SIP/media to the SBC, and exposes the call to the
> customer application via **APIs and webhooks**.

### 4.1 Inbound call flow (PSTN → CPaaS → Application)

A subscriber on the PSTN dials a DID number that is provisioned to the platform.

```mermaid
sequenceDiagram
    autonumber
    participant PSTN as Caller (PSTN)
    participant CAR as Carrier / ITSP
    participant SBC as SBC
    participant SIP as CPaaS SIP Server
    participant APP as CPaaS App Logic
    participant CUST as Customer App (Webhook/API)
    participant MED as CPaaS Media Server

    PSTN->>CAR: Dials DID number
    CAR->>SBC: SIP INVITE (to DID) + SDP offer
    Note over SBC: ACL check, anti-fraud,<br/>header/SDP normalization,<br/>topology hiding
    SBC->>SIP: SIP INVITE (normalized, TLS) + SDP
    SIP->>APP: Internal call event / routing lookup
    APP->>CUST: Webhook: "incoming call" (HTTPS)
    CUST-->>APP: Instructions (answer, IVR, route to agent, record...)
    APP-->>SIP: Apply call-control decision
    SIP-->>SBC: 100 Trying / 180 Ringing
    SBC-->>CAR: 180 Ringing
    CAR-->>PSTN: Ringback tone
    SIP-->>SBC: 200 OK (SDP answer, media = Media Server)
    SBC-->>CAR: 200 OK (SDP answer, media = SBC)
    CAR-->>SBC: ACK
    SBC-->>SIP: ACK
    Note over CAR,MED: Media established
    CAR->>SBC: RTP / SRTP (audio)
    SBC->>MED: RTP / SRTP (anchored, transcoded if needed)
    MED->>SBC: RTP / SRTP (audio back)
    SBC->>CAR: RTP / SRTP
    Note over PSTN,MED: Two-way audio in progress
    PSTN->>CAR: Hang up
    CAR->>SBC: SIP BYE
    SBC->>SIP: SIP BYE
    SIP->>APP: Call ended → emit CDR / status webhook
    SIP-->>SBC: 200 OK
    SBC-->>CAR: 200 OK
```

**Inbound summary**

1. Carrier delivers the call to the SBC's public signaling IP via `INVITE`.
2. SBC authenticates the source (ACL), screens for fraud/DoS, normalizes
   SIP/SDP, and hides internal topology, then forwards to the CPaaS SIP server.
3. CPaaS app logic resolves the DID to a tenant and fires a **webhook** to the
   customer application, which returns call-control instructions.
4. Ringing/answer (`180`/`200 OK`) flow back through the SBC to the carrier.
5. **Media (RTP/SRTP) is anchored on the SBC** and relayed to the CPaaS media
   server (IVR, agent bridge, recording, conferencing, etc.).
6. On hang-up, `BYE` tears the call down and the platform emits a CDR / status
   webhook.

### 4.2 Outbound call flow (Application → CPaaS → PSTN)

The customer application places a call via the CPaaS API (e.g., REST request or
SDK `dial`), targeting a PSTN number.

```mermaid
sequenceDiagram
    autonumber
    participant CUST as Customer App (API)
    participant API as CPaaS API Layer
    participant APP as CPaaS App Logic
    participant SIP as CPaaS SIP Server
    participant MED as CPaaS Media Server
    participant SBC as SBC
    participant CAR as Carrier / ITSP
    participant PSTN as Callee (PSTN)

    CUST->>API: POST /calls (to: +1..., from: DID, callback URL)
    API->>APP: Create call / routing decision
    APP->>SIP: Originate call (B2BUA leg)
    SIP->>SBC: SIP INVITE (to PSTN number) + SDP (media = Media Server)
    Note over SBC: Least-cost / policy routing,<br/>select carrier trunk,<br/>header & SDP manipulation,<br/>SRTP↔RTP interworking
    SBC->>CAR: SIP INVITE (carrier format) + SDP (media = SBC)
    CAR->>PSTN: Sets up call toward callee
    CAR-->>SBC: 100 Trying / 180 Ringing
    SBC-->>SIP: 180 Ringing
    SIP-->>APP: Call state = ringing
    APP-->>CUST: Status callback (ringing)
    PSTN-->>CAR: Answers
    CAR-->>SBC: 200 OK (SDP answer)
    SBC-->>SIP: 200 OK (SDP answer)
    SIP-->>SBC: ACK
    SBC-->>CAR: ACK
    SIP-->>APP: Call state = answered
    APP-->>CUST: Status callback (answered)
    Note over MED,PSTN: Media established
    MED->>SBC: RTP / SRTP (audio)
    SBC->>CAR: RTP / SRTP (transcoded if needed)
    CAR->>SBC: RTP / SRTP (audio back)
    SBC->>MED: RTP / SRTP
    Note over CUST,PSTN: Two-way audio in progress
    CUST->>API: Hang up (or callee hangs up)
    API->>SIP: Terminate call
    SIP->>SBC: SIP BYE
    SBC->>CAR: SIP BYE
    CAR->>PSTN: Release call
    CAR-->>SBC: 200 OK
    SBC-->>SIP: 200 OK
    SIP->>APP: Emit CDR / final status webhook
```

**Outbound summary**

1. Customer app triggers a call via the CPaaS API/SDK.
2. CPaaS app logic originates a SIP leg; the SIP server sends `INVITE` to the
   SBC with the media offer pointing at a CPaaS media server.
3. SBC applies **policy/least-cost routing**, selects the appropriate carrier
   trunk, manipulates headers/SDP, and bridges SRTP (internal) to RTP (carrier).
4. SBC sends the `INVITE` to the carrier, which sets up the call to the PSTN
   callee. Progress/answer states flow back and are surfaced to the customer
   app as **status callbacks**.
5. **Media is anchored on the SBC** between the CPaaS media server and the
   carrier.
6. Either side hangs up → `BYE` tears down both legs → CDR / final status
   webhook is emitted.

---

## 5. Why route through the SBC (key takeaways)

| Concern | How the SBC addresses it |
|---------|--------------------------|
| Security | Hides CPaaS topology, enforces carrier IP ACLs, mitigates DoS and toll fraud, terminates TLS/SRTP. |
| Interop | Normalizes SIP headers/methods and SDP so carrier-specific behavior never reaches CPaaS app servers. |
| Media | Anchors RTP for NAT traversal, transcoding, recording, and lawful intercept points. |
| Reliability | Multi-carrier routing, failover, and load balancing across CPaaS nodes. |
| Operations | Single demarcation point for QoS metrics, CDRs, and SLA monitoring. |

In short: the **CPaaS** owns application logic, APIs/webhooks, and media
services; the **SBC** owns the secure, carrier-facing border. Together they let
inbound and outbound voice traverse the PSTN safely while keeping the CPaaS
platform isolated and programmable.
