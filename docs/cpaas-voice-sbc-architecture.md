# CPaaS Voice Services – Network Architecture & Call Flows

## 1. Purpose & Scope

This document responds to the Voice requirement submitted by the Technical Manager (TM):

> *"Platform shall support SIP trunking, DID provisioning, PSTN termination/origination, codec support (G.711, G.729 etc.), and number normalization."*

It delivers the two requested artefacts:

1. A **network architecture** illustrating the integration for voice services between the **CPaaS application** and the **Session Border Controller (SBC)**.
2. An explanation of the **inbound** and **outbound** call flows.

The architecture is carrier-agnostic and applies whether the SBC is self-hosted (e.g. Oracle/Ribbon/AudioCodes/Metaswitch) or consumed as a managed service. SIP is used for signalling and RTP/SRTP for media.

---

## 2. Requirement Traceability

| # | TM Requirement | Where it is addressed | Owning component |
|---|----------------|------------------------|------------------|
| R1 | **SIP trunking** | §3 (SBC ↔ Carrier trunk), §5.1, §5.2 | SBC + Carrier SIP trunk |
| R2 | **DID provisioning** | §6.1 | Number Mgmt Service + Carrier API |
| R3 | **PSTN termination / origination** | §5.1 (origination/inbound), §5.2 (termination/outbound) | SBC + Carrier |
| R4 | **Codec support (G.711, G.729, …)** | §6.2 | SBC (transcoding) + Media Server |
| R5 | **Number normalization (E.164)** | §6.3 | Normalization layer (App + SBC dial plan) |

---

## 3. Network Architecture

The platform is layered into four zones, separated by trust boundaries:

- **PSTN / Carrier zone** – the public telephone network reached over one or more **SIP trunks**.
- **Edge / DMZ zone** – the **SBC**, the only voice element exposed to the carrier. It is the security and demarcation point.
- **Application zone (CPaaS core)** – the SIP application server / call control, media server, and supporting microservices.
- **Management & data zone** – provisioning, number management, CDR/billing, and observability.

```mermaid
flowchart LR
    subgraph PSTN["PSTN / Carrier Zone"]
        CAR["Carrier / ITSP\nSIP Trunk(s)"]
        PUB["PSTN End Users\n(mobile / landline)"]
        PUB <--> CAR
    end

    subgraph EDGE["Edge / DMZ Zone (Public-facing)"]
        FW1["Perimeter Firewall"]
        SBC["Session Border Controller (SBC)\n- SIP signalling demarcation\n- Topology hiding / NAT traversal\n- TLS/SRTP, SIP ALG\n- Dial-plan / normalization\n- Transcoding (G.711<->G.729)\n- Registration & rate limiting"]
        FW1 --- SBC
    end

    subgraph APP["Application Zone (CPaaS Core)"]
        SIPAS["SIP Application Server\n/ Call Control (B2BUA)"]
        MS["Media Server\n(IVR, recording, conferencing,\nDTMF, media transcoding)"]
        API["CPaaS API / Voice API\n(REST, webhooks, call control)"]
        SIPAS <--> MS
        API <--> SIPAS
    end

    subgraph MGMT["Management & Data Zone"]
        NUM["Number Management\n(DID inventory, E.164 store)"]
        PROV["Provisioning Service\n(carrier ordering APIs)"]
        CDR["CDR / Rating / Billing"]
        OBS["Monitoring / Logging\n(SIP traces, QoS, alarms)"]
    end

    CAR <-->|"SIP / SIP-TLS\nRTP / SRTP"| FW1
    SBC <-->|"SIP (trusted)\nRTP/SRTP"| SIPAS
    SBC <-->|"RTP / SRTP media"| MS

    API <--> NUM
    PROV <--> NUM
    PROV -->|"DID order / release"| CAR
    SIPAS --> CDR
    SBC --> CDR
    SBC --> OBS
    SIPAS --> OBS
    API --> CUST["Customer Application\n(webhooks / SDK)"]
```

### 3.1 Why the SBC sits between CPaaS and the PSTN

The SBC is the **single, controlled demarcation point** between the untrusted carrier network and the trusted CPaaS core. It provides:

| Function | Benefit |
|----------|---------|
| **Topology hiding (B2BUA)** | Internal IPs, ports, and the CPaaS softswitch are never exposed to the carrier. |
| **Security** | SIP-aware firewalling, TLS for signalling, SRTP for media, DoS/DDoS and registration-flood protection, fraud controls. |
| **Interworking / normalization** | Reconciles SIP dialects, header manipulation, and **E.164 normalization** between carrier and core. |
| **Transcoding** | Bridges codec mismatches (e.g. carrier offers **G.729**, app expects **G.711**). |
| **NAT / far-end traversal** | Anchors media and fixes SDP for NAT traversal. |
| **Call admission control (CAC)** | Enforces concurrent-session and CPS limits per trunk to protect the platform. |
| **Routing / least-cost routing** | Selects the correct trunk/carrier for **termination** and routes **origination** to the right app server. |

---

## 4. Key Components (Reference)

| Component | Role |
|-----------|------|
| **SIP Trunk (Carrier/ITSP)** | Logical connection to the PSTN for origination (inbound) and termination (outbound). Authenticated by IP/ACL or SIP digest. |
| **SBC** | Edge security, demarcation, normalization, transcoding, routing, CAC. |
| **SIP Application Server (B2BUA)** | Core call control; bridges legs, applies business logic, integrates with the CPaaS API. |
| **Media Server** | RTP/SRTP media handling: IVR, prompts, recording, conferencing, DTMF, and optional transcoding. |
| **CPaaS Voice API** | Customer-facing REST/programmable interface and webhooks for call control. |
| **Number Management / Provisioning** | DID inventory and lifecycle, carrier ordering APIs, E.164 store, number-to-application routing. |
| **CDR / Billing & Monitoring** | Usage records, rating, QoS metrics, SIP tracing, and alarms. |

---

## 5. Call Flows

> Conventions: signalling is **SIP** (INVITE/100/180/200/ACK/BYE); media is **RTP/SRTP**. The SBC acts as a **B2BUA**, so there are always two correlated SIP legs — the **carrier leg** and the **core leg**.

### 5.1 Inbound Call Flow (PSTN → CPaaS) — *Origination*

A PSTN caller dials a **DID** owned by the platform. The carrier delivers the call to the SBC, which normalizes and forwards it to the CPaaS core, which then applies application logic (e.g. route to a customer endpoint, IVR, or webhook).

```mermaid
sequenceDiagram
    autonumber
    participant PSTN as PSTN Caller
    participant CAR as Carrier (SIP Trunk)
    participant SBC as SBC (Edge)
    participant AS as SIP App Server (B2BUA)
    participant MS as Media Server
    participant API as CPaaS API / Customer App

    PSTN->>CAR: Dial DID (E.164)
    CAR->>SBC: INVITE (To: DID, SDP: G.711/G.729)
    Note over SBC: 1) Validate source (IP/ACL)\n2) CAC check\n3) Normalize numbers to E.164\n4) Topology hiding
    SBC->>AS: INVITE (normalized, trusted leg)
    AS->>API: Lookup DID -> app/route; notify webhook
    API-->>AS: Routing instruction (endpoint / IVR)
    AS->>MS: Allocate media (if IVR/recording)
    AS-->>SBC: 100 Trying / 180 Ringing
    SBC-->>CAR: 180 Ringing
    CAR-->>PSTN: Ringback
    AS-->>SBC: 200 OK (negotiated codec)
    SBC-->>CAR: 200 OK (transcode SDP if needed)
    CAR-->>PSTN: 200 OK
    PSTN->>CAR: ACK
    CAR->>SBC: ACK
    SBC->>AS: ACK
    Note over PSTN,MS: RTP/SRTP media established\n(SBC anchors & transcodes if codec mismatch)
    PSTN-->>MS: RTP media (via SBC)
    MS-->>PSTN: RTP media (via SBC)
    Note over AS,API: On hangup -> BYE both legs -> CDR written
```

**Inbound steps in words:**

1. PSTN caller dials a platform-owned **DID**; the carrier routes the call over the **SIP trunk** to the SBC.
2. The SBC **authenticates** the carrier (IP ACL / trunk identity), applies **call admission control**, **normalizes** the called/calling numbers to **E.164**, and hides internal topology.
3. The SBC forwards the **INVITE** to the SIP Application Server on the trusted leg.
4. The App Server **looks up the DID** in Number Management, fires the **webhook / API** event, and gets routing instructions (ring a SIP/WebRTC endpoint, play an IVR, record, etc.).
5. Ringing/answer signalling propagates back; codecs are negotiated. If the carrier and the answering endpoint disagree (e.g. **G.729** vs **G.711**), the **SBC/Media Server transcodes**.
6. **RTP/SRTP media** is anchored through the SBC. On hangup, **BYE** tears down both legs and a **CDR** is recorded.

### 5.2 Outbound Call Flow (CPaaS → PSTN) — *Termination*

A customer application requests an outbound call via the CPaaS API. The core builds the call and hands it to the SBC, which selects the carrier trunk (least-cost/route) and terminates the call to the PSTN.

```mermaid
sequenceDiagram
    autonumber
    participant API as CPaaS API / Customer App
    participant AS as SIP App Server (B2BUA)
    participant MS as Media Server
    participant SBC as SBC (Edge)
    participant CAR as Carrier (SIP Trunk)
    participant PSTN as PSTN Callee

    API->>AS: Create call (from, to=E.164, options)
    Note over AS: Validate caller ID (owned DID)\nNormalize 'to' number to E.164
    AS->>MS: Allocate media (if app-driven media)
    AS->>SBC: INVITE (To: E.164, From: owned DID, SDP)
    Note over SBC: 1) CAC + fraud checks\n2) Least-cost / trunk routing\n3) Dial-plan normalization\n4) Codec policy (offer G.711/G.729)
    SBC->>CAR: INVITE (carrier-formatted)
    CAR->>PSTN: Setup call
    CAR-->>SBC: 100 Trying / 180 Ringing
    SBC-->>AS: 180 Ringing
    AS-->>API: Call progress events (webhook)
    PSTN-->>CAR: Answer
    CAR-->>SBC: 200 OK (negotiated codec)
    SBC-->>AS: 200 OK (transcode SDP if needed)
    AS->>SBC: ACK
    SBC->>CAR: ACK
    Note over AS,PSTN: RTP/SRTP media established\n(SBC anchors & transcodes if codec mismatch)
    MS-->>PSTN: RTP media (via SBC)
    PSTN-->>MS: RTP media (via SBC)
    Note over AS,API: On hangup -> BYE both legs -> CDR + rating
```

**Outbound steps in words:**

1. The customer app calls the **CPaaS Voice API** (or uses the SDK) to place a call to a PSTN number.
2. The App Server **validates the caller ID** (must be an owned/verified DID), **normalizes** the destination to **E.164**, and allocates media if needed.
3. The App Server sends an **INVITE** to the SBC.
4. The SBC performs **CAC + fraud screening**, applies the **dial plan**, selects the carrier trunk via **least-cost routing**, sets the **codec policy** (offer G.711/G.729 per carrier capability), and sends the **INVITE** to the carrier.
5. The carrier **terminates** the call to the PSTN; ringing/answer flow back. Media is anchored through the SBC, with **transcoding** applied on codec mismatch.
6. On hangup, **BYE** tears down both legs; a **CDR** is generated and **rated/billed**.

---

## 6. How Each Requirement Is Met

### 6.1 DID Provisioning (R2)

- **Number Management** maintains the DID inventory and the **DID → application/route** mapping.
- The **Provisioning Service** orders/releases numbers via **carrier APIs**, then activates inbound routing on the SBC dial plan and the App Server.
- Lifecycle: *order → assign to customer → map to app/webhook → activate inbound route → (later) release back to carrier*.
- Inbound routing decisions in §5.1 rely on this DID-to-application binding.

### 6.2 Codec Support & Transcoding (R4)

- Supported codecs include **G.711 (A-law/µ-law)** for HD-quality on-net and **G.729** for bandwidth-constrained carrier trunks; the catalogue can be extended (e.g. G.722, Opus for WebRTC legs).
- **Codec negotiation** happens in the SDP offer/answer. When the two legs disagree (common: carrier **G.729** ↔ app **G.711** or WebRTC **Opus**), the **SBC / Media Server transcodes**, so neither side needs to change.
- A **codec policy** per trunk controls the offered/allowed codecs and preference order.

### 6.3 Number Normalization (R5)

- All numbers are normalized to **E.164** (`+<country><national number>`) at two enforcement points:
  - **Application layer** – customer-supplied numbers are normalized before call setup (libphonenumber-style parsing, default-country handling).
  - **SBC dial plan** – header/number manipulation reconciles carrier-specific formats (leading `0`, national prefixes, `+` vs no `+`, trunk-specific CLI rules) on both inbound and outbound.
- This guarantees consistent routing, billing, and CLI presentation regardless of how the carrier or customer formats the number.

### 6.4 SIP Trunking, Termination & Origination (R1, R3)

- **SIP trunks** connect the SBC to one or more carriers/ITSPs, authenticated by **IP ACL** or **SIP digest**, optionally over **SIP-TLS**.
- **Origination (inbound)** = PSTN → carrier → SBC → core (see §5.1).
- **Termination (outbound)** = core → SBC → carrier → PSTN (see §5.2).
- Multiple trunks enable **redundancy** and **least-cost routing**; **CAC** caps concurrent sessions and CPS per trunk.

---

## 7. Security, Resilience & Observability (Supporting Notes)

- **Security:** SIP-TLS + SRTP, topology hiding, SBC-based DoS/registration-flood protection, fraud detection (velocity, destination allow/deny lists), and caller-ID validation on outbound.
- **Resilience:** redundant SBCs (HA pair / active-active), multiple carrier trunks with failover, and CAC to protect the core under load.
- **Observability:** per-call **SIP traces**, RTP **QoS metrics** (MOS, jitter, packet loss), CDRs for every leg, and alarms exported to the monitoring stack.

---

## 8. Glossary

| Term | Meaning |
|------|---------|
| **CPaaS** | Communications Platform as a Service. |
| **SBC** | Session Border Controller – edge demarcation/security element for voice. |
| **SIP trunk** | SIP-based logical connection to a carrier for PSTN access. |
| **DID** | Direct Inward Dialing number (a PSTN-reachable phone number). |
| **PSTN** | Public Switched Telephone Network. |
| **Origination** | Inbound calls into the platform from the PSTN. |
| **Termination** | Outbound calls from the platform to the PSTN. |
| **B2BUA** | Back-to-Back User Agent – terminates and re-originates SIP, creating two correlated legs. |
| **E.164** | International phone number format (`+<country><number>`). |
| **RTP / SRTP** | (Secure) Real-time Transport Protocol for media. |
| **CAC** | Call Admission Control. |
| **CDR** | Call Detail Record. |
