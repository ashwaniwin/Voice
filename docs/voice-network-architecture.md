# Voice Services Network Architecture — CPaaS ↔ SBC Integration

This document describes the network architecture for integrating voice services
between the application platform (a **CPaaS** — Communications Platform as a
Service) and the **SBCs** (Session Border Controllers) that face the carrier /
PSTN networks. It also explains the signalling and media flow for **inbound**
and **outbound** calls.

---

## 1. Goals & Scope

- Provide carrier-grade voice connectivity for the application (CPaaS).
- Terminate and originate calls to/from the PSTN through one or more **SIP
  trunk providers (ITSPs)**.
- Place **SBCs at the network edge** to handle security, SIP normalization,
  NAT/topology hiding, media anchoring/transcoding, and high availability.
- Keep the internal application/media services isolated from the public
  internet and the carrier networks.

### Key components

| Component | Role |
|-----------|------|
| **CPaaS application** | Business logic, call control (REST/WebSocket APIs, webhooks), IVR/voice apps, recording, number management. |
| **Application SIP / Media services** | The SIP server (e.g. SIP proxy / B2BUA / softswitch) and media servers (RTP, transcoding, conferencing, recording) the CPaaS controls. |
| **SBC** | Session Border Controller — the SIP-aware firewall at the edge. Handles signalling + media border control. |
| **ITSP / Carrier** | SIP trunk provider(s) connecting to the PSTN/mobile networks. |
| **PSTN / Mobile** | Public telephone network and end-user phones. |
| **End user / customer app** | WebRTC client, mobile SDK, or SIP endpoint that talks to the CPaaS. |

---

## 2. High-Level Network Architecture

```mermaid
flowchart LR
    subgraph PSTN["PSTN / Mobile Network"]
        PHONE["End-user phones"]
    end

    subgraph CARRIER["Carrier / ITSP (SIP Trunks)"]
        ITSP1["SIP Trunk Provider A"]
        ITSP2["SIP Trunk Provider B"]
    end

    subgraph EDGE["DMZ / Edge Zone (Public-facing)"]
        SBC1["SBC Node 1 (Active)"]
        SBC2["SBC Node 2 (Standby/Active)"]
    end

    subgraph CORE["Internal Voice Core (Private Zone)"]
        SIP["Application SIP Server / B2BUA"]
        MEDIA["Media Servers (RTP / Transcode / Record)"]
        APP["CPaaS Application & Call Control APIs"]
        DB[("Config / CDR / Number DB")]
    end

    subgraph CLIENTS["CPaaS Customers"]
        WRTC["WebRTC / Mobile SDK / SIP endpoints"]
        BIZAPP["Customer business apps (REST / Webhooks)"]
    end

    PHONE <--> ITSP1
    PHONE <--> ITSP2

    ITSP1 <-->|"SIP + RTP (SRTP/TLS)"| SBC1
    ITSP1 <-->|"SIP + RTP"| SBC2
    ITSP2 <-->|"SIP + RTP"| SBC1
    ITSP2 <-->|"SIP + RTP"| SBC2

    SBC1 <-->|"SIP + RTP (internal)"| SIP
    SBC2 <-->|"SIP + RTP (internal)"| SIP
    SBC1 <--> MEDIA
    SBC2 <--> MEDIA

    SIP <--> MEDIA
    SIP <--> APP
    APP <--> DB

    APP <-->|"REST / WebSocket / Webhooks (HTTPS)"| BIZAPP
    WRTC <-->|"SIP over WSS / WebRTC media (SRTP/DTLS)"| SBC1
    WRTC <-->|"SIP over WSS / WebRTC media"| SBC2
```

### Network zones / segmentation

1. **Edge / DMZ zone** — the **SBCs** live here. This is the only tier exposed
   to the carrier networks and (for WebRTC) the public internet. The SBC is the
   demarcation point between "untrusted" and "trusted".
2. **Internal voice core (private zone)** — the application SIP server, media
   servers, call-control logic, and databases. Reachable **only via the SBC**
   for external traffic.
3. **Customer/API zone** — HTTPS APIs, webhooks, and WebRTC signalling exposed
   to CPaaS customers (typically through an API gateway / load balancer, and
   the SBC for WebRTC media).

### What the SBC provides at the edge

- **Security:** SIP-aware firewall, topology hiding, DoS/DDoS protection, rate
  limiting, fraud detection, ACLs / IP allow-lists per trunk.
- **Interworking / normalization:** SIP header manipulation, SIP-I/SIP
  interworking, transport conversion (UDP/TCP/TLS), and adapting carrier quirks
  to a single internal dialect.
- **Media handling:** RTP↔SRTP, transcoding (e.g. G.711 ↔ G.729 ↔ Opus),
  DTMF interworking (RFC 2833 / SIP INFO / inband), media anchoring (so
  internal media topology stays hidden), and NAT traversal.
- **Routing & HA:** trunk selection, least-cost / failover routing, registration
  for hosted endpoints, and active/active or active/standby redundancy.

---

## 3. Signalling & Media Protocols

| Plane | Protocol | Notes |
|-------|----------|-------|
| Signalling (external) | **SIP over TLS** (preferred) / TCP / UDP | Toward ITSP per their spec; toward WebRTC clients via **SIP over Secure WebSocket (WSS)**. |
| Signalling (internal) | **SIP** (TCP/TLS) | SBC ↔ application SIP server. |
| Media (external) | **SRTP** (carrier-dependent) / **DTLS-SRTP** for WebRTC | RTP/UDP if trunk is unencrypted. |
| Media (internal) | **RTP / SRTP** | SBC ↔ internal media servers. |
| Control / app | **HTTPS REST, WebSocket, Webhooks** | CPaaS APIs and event callbacks. |

> Media (RTP/SRTP) and signalling (SIP) are separate flows. The SBC anchors
> media so RTP does not flow directly between the carrier and the internal
> media servers.

---

## 4. Inbound Call Flow (PSTN → CPaaS application)

An inbound call arrives from the PSTN, is delivered by the ITSP over a SIP
trunk, normalized/secured by the SBC, and routed to the application which
decides what to do (IVR, route to a WebRTC/mobile client, record, etc.).

```mermaid
sequenceDiagram
    participant Caller as PSTN Caller
    participant ITSP as ITSP / Carrier
    participant SBC as SBC (Edge)
    participant SIP as App SIP Server / B2BUA
    participant APP as CPaaS Call Control
    participant MEDIA as Media Server
    participant DEST as Destination (WebRTC / Mobile / Agent)

    Caller->>ITSP: Dials a CPaaS DID number
    ITSP->>SBC: SIP INVITE (to DID)
    Note over SBC: ACL check, anti-fraud, SIP normalization, topology hiding
    SBC->>SIP: SIP INVITE (normalized)
    SIP->>APP: Notify incoming call (lookup DID owner / app)
    APP-->>SIP: Routing decision (where to send + media instructions)
    SIP->>MEDIA: Allocate media / start recording / IVR prompt
    SIP->>DEST: SIP INVITE (route to destination)
    DEST-->>SIP: 180 Ringing / 200 OK
    SIP-->>SBC: 180 Ringing / 200 OK (SDP)
    SBC-->>ITSP: 180 Ringing / 200 OK (SDP, media at SBC)
    ITSP-->>Caller: Ringing / Answered
    Note over SBC,MEDIA: RTP/SRTP media anchored: Caller↔SBC↔Media/Dest
    Caller->>DEST: Two-way media (voice)
    Note over APP: CDR written, webhooks fired (ringing, answered, hangup)
```

**Inbound step-by-step:**

1. **Number provisioning:** The DID (phone number) is hosted by the ITSP and
   mapped to the CPaaS in the platform's number database.
2. **Carrier delivery:** The ITSP sends a `SIP INVITE` for the DID to the SBC's
   public signalling address.
3. **SBC edge processing:** Source IP/ACL validation, anti-fraud / rate limits,
   SIP header normalization, transport (TLS) and codec/SRTP handling, topology
   hiding. The SBC anchors media.
4. **Hand-off to core:** SBC forwards the normalized INVITE to the application
   SIP server (B2BUA).
5. **Application logic:** CPaaS looks up the DID owner and the configured voice
   application (IVR, forward-to-agent, voicemail, programmable webhook, etc.),
   then returns a routing/media decision.
6. **Destination routing:** The SIP server routes the call to the destination —
   a WebRTC/mobile SDK client, a SIP endpoint, a call queue/agent, or a media
   server (for IVR/voicemail).
7. **Media establishment:** RTP/SRTP is anchored through the SBC and media
   server; two-way audio flows once answered.
8. **Events & records:** Webhooks/events (ringing, answered, completed) are sent
   to the customer app, and a CDR is recorded on hangup.

---

## 5. Outbound Call Flow (CPaaS application → PSTN)

An outbound call is initiated by the CPaaS (via API, an agent client, or a
voice app), routed internally to the SBC, which selects the best SIP trunk and
sends it to the carrier for delivery to the PSTN.

```mermaid
sequenceDiagram
    participant ORIG as Originator (API / WebRTC / Agent)
    participant APP as CPaaS Call Control
    participant SIP as App SIP Server / B2BUA
    participant MEDIA as Media Server
    participant SBC as SBC (Edge)
    participant ITSP as ITSP / Carrier
    participant Callee as PSTN Callee

    ORIG->>APP: Create call (REST API / dial from client)
    APP->>SIP: Originate to destination number (+ media plan)
    SIP->>MEDIA: Allocate media (anchor / record if needed)
    SIP->>SBC: SIP INVITE (to E.164 destination)
    Note over SBC: Least-cost / failover trunk selection, CLI/caller-ID rules, header & SRTP normalization
    SBC->>ITSP: SIP INVITE (per carrier spec, TLS/SRTP)
    ITSP->>Callee: Sets up call over PSTN
    Callee-->>ITSP: Ringing / Answered
    ITSP-->>SBC: 180 Ringing / 200 OK (SDP)
    SBC-->>SIP: 180 Ringing / 200 OK (SDP)
    SIP-->>APP: Call progress events
    APP-->>ORIG: Webhook / event (ringing, answered)
    Note over SBC,MEDIA: RTP/SRTP anchored: Media/Originator↔SBC↔Carrier
    ORIG->>Callee: Two-way media (voice)
    Note over APP: CDR written, billing event on completion
```

**Outbound step-by-step:**

1. **Origination:** A call is triggered via the CPaaS REST API, from a WebRTC /
   mobile SDK client, or by a voice app (e.g. outbound dialer / click-to-call).
2. **Call control:** The CPaaS validates the request (permissions, caller-ID,
   destination, rate limits) and instructs the SIP server to originate.
3. **Internal setup:** The SIP server (B2BUA) builds the outbound leg, allocates
   media on the media server (for anchoring, recording, or transcoding), and
   sends a `SIP INVITE` to the SBC.
4. **SBC trunk selection:** The SBC applies **routing policy** — least-cost
   routing, carrier failover, number formatting (E.164), caller-ID (CLI) rules,
   SIP normalization per carrier, and TLS/SRTP toward the trunk.
5. **Carrier delivery:** The chosen ITSP receives the INVITE and sets up the
   call to the PSTN/mobile callee.
6. **Progress & media:** Ringing/answer responses flow back; RTP/SRTP media is
   anchored through the SBC. Two-way audio is established on answer.
7. **Events & billing:** Call-progress webhooks are delivered to the customer
   app; on completion a CDR is recorded for billing/analytics.

---

## 6. High Availability & Resilience

- **SBC redundancy:** Deploy SBCs in **active/active** or **active/standby**
  pairs (HA across availability zones). Use SIP `OPTIONS` keepalives and
  health checks between SBC and core.
- **Multiple ITSPs / trunks:** Configure **least-cost + failover routing** so a
  trunk or carrier outage automatically reroutes via an alternate provider.
- **Core redundancy:** Clustered SIP servers and a pool of media servers behind
  the SBC; stateless app tier where possible, replicated databases for
  config/CDR.
- **Capacity:** Size for concurrent call (CPS / simultaneous channels) limits;
  apply call-admission control at the SBC.

## 7. Security Summary

- SBC as the single, hardened ingress/egress for voice (DMZ).
- TLS for SIP and SRTP/DTLS-SRTP for media wherever supported.
- Per-trunk IP allow-lists, SIP digest auth / IP auth, and TLS mutual auth
  toward carriers where available.
- Anti-fraud (toll-fraud detection, destination/geo restrictions, velocity
  limits) and DoS protection at the edge.
- Internal voice core never directly reachable from carriers or the internet.

---

## 8. Glossary

- **CPaaS** — Communications Platform as a Service.
- **SBC** — Session Border Controller.
- **ITSP** — Internet Telephony Service Provider (SIP trunk / carrier).
- **PSTN** — Public Switched Telephone Network.
- **B2BUA** — Back-to-Back User Agent (a SIP element that terminates and
  re-originates both call legs).
- **DID** — Direct Inward Dialing number (a phone number).
- **CLI** — Calling Line Identification (caller ID).
- **CDR** — Call Detail Record.
- **SRTP / DTLS-SRTP** — Secure RTP for encrypted media.
- **WSS** — Secure WebSocket (used for SIP signalling from WebRTC clients).
