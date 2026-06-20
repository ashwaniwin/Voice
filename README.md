# Voice Services Integration: CPaaS Application and SBC

## Overview

This document illustrates a reference network architecture for voice services between a
CPaaS application and a Session Border Controller (SBC). It also explains how
inbound and outbound calls flow through the platform.

In this model:

- The **Application (CPaaS)** manages call control, business logic, routing rules,
  recordings, and event handling.
- The **SBC** secures and anchors SIP signaling and RTP media, performs
  interoperability functions, and provides controlled connectivity to external
  carriers or enterprise telephony environments.

## Network Architecture

```mermaid
flowchart LR
    A[End Users / Agents<br/>Softphone, Mobile App, Desk Phone]
    B[Carrier / PSTN / SIP Trunk Provider]
    C[Enterprise PBX or UC Platform]
    D[SBC<br/>Security, NAT traversal, SIP normalization,<br/>TLS/SRTP termination, media anchoring]
    E[CPaaS Application<br/>Call control, routing, IVR, APIs, webhooks]
    F[Application Services<br/>CRM, Recording, AI, Analytics]

    B -->|SIP signaling + RTP media| D
    C -->|SIP signaling + RTP media| D
    A -->|SIP/WebRTC signaling + media| E
    E -->|Secure SIP trunk / SIP peering| D
    E -->|APIs, webhooks, events| F
    D -->|Validated SIP signaling + anchored media| E
```

## Logical Roles

### CPaaS Application

- Orchestrates call setup and teardown
- Applies routing logic and dial plans
- Invokes IVR, queues, recordings, and automation
- Exchanges events with downstream business systems

### SBC

- Protects the voice edge from malformed or unauthorized traffic
- Hides internal network topology
- Normalizes SIP headers and codecs between networks
- Anchors media for policy enforcement, NAT traversal, and quality control
- Enforces encryption and admission control where required

## Signaling and Media Paths

Two parallel paths usually exist during a call:

1. **SIP signaling path**
   - Used for call setup, ringing, answer, hold, transfer, and disconnect
   - Typically flows between carrier/PBX, SBC, and CPaaS

2. **RTP/SRTP media path**
   - Carries the actual voice stream
   - Often anchored on the SBC before being relayed to the CPaaS media layer

## Inbound Call Flow

An inbound call is a call coming **from the external network toward the application**.

```mermaid
sequenceDiagram
    participant Caller as Caller / PSTN User
    participant Carrier as Carrier / SIP Provider
    participant SBC as SBC
    participant CPaaS as CPaaS Application
    participant App as Business Logic / IVR / Agent Routing

    Caller->>Carrier: Dial DID / service number
    Carrier->>SBC: SIP INVITE
    SBC->>SBC: Security checks, normalization, policy validation
    SBC->>CPaaS: Forward normalized INVITE
    CPaaS->>App: Trigger routing logic / webhook / IVR
    App-->>CPaaS: Return routing decision
    CPaaS-->>SBC: 100 Trying / 180 Ringing / 200 OK
    SBC-->>Carrier: Relay call progress and answer
    Carrier-->>Caller: Ringback / call connected
    Caller<->>CPaaS: Voice media via SBC
```

### Inbound Call Explanation

1. A customer dials a published number.
2. The carrier or SIP provider sends the call to the SBC.
3. The SBC authenticates the source, applies SIP normalization, and enforces voice
   security and routing policy.
4. The SBC forwards the INVITE to the CPaaS application over the agreed SIP trunk
   or peering interface.
5. The CPaaS platform executes application logic, such as:
   - IVR prompts
   - Number translation
   - Queue selection
   - Agent or endpoint routing
6. Once the target destination answers, the CPaaS sends the appropriate SIP
   response back through the SBC.
7. Media is established, typically with the SBC anchoring the RTP/SRTP stream.

## Outbound Call Flow

An outbound call is a call initiated **by the application toward an external user or network**.

```mermaid
sequenceDiagram
    participant App as Business Logic / Dialer / User Action
    participant CPaaS as CPaaS Application
    participant SBC as SBC
    participant Carrier as Carrier / SIP Provider
    participant Callee as Callee / PSTN User

    App->>CPaaS: Request outbound call
    CPaaS->>CPaaS: Apply dial plan, caller ID, policy, recording rules
    CPaaS->>SBC: SIP INVITE
    SBC->>SBC: Topology hiding, codec policy, security validation
    SBC->>Carrier: Forward INVITE
    Carrier->>Callee: Alert destination
    Callee-->>Carrier: Answer
    Carrier-->>SBC: 200 OK
    SBC-->>CPaaS: Relay answer
    CPaaS-->>App: Call connected event
    Callee<->>CPaaS: Voice media via SBC
```

### Outbound Call Explanation

1. A user action, workflow, or dialer process instructs the CPaaS application to
   place a call.
2. The application determines the destination number, caller ID, recording policy,
   and any compliance rules.
3. The CPaaS sends a SIP INVITE to the SBC.
4. The SBC enforces security and interoperability policies, then forwards the call
   to the carrier, SIP trunk, or enterprise telephony domain.
5. The destination rings and eventually answers.
6. Answer signaling is relayed back from the carrier to the SBC and then to the
   CPaaS application.
7. Voice media is established and maintained through the SBC-managed media path.

## Summary

- The **CPaaS application** provides service logic and orchestration.
- The **SBC** provides secure, controlled, interoperable connectivity to external
  voice networks.
- **Inbound calls** enter from carrier/PBX to SBC, then reach the CPaaS for routing.
- **Outbound calls** originate from the CPaaS, pass through the SBC, and terminate
  on the carrier/PBX side.

This architecture separates business logic from network edge control, which improves
security, interoperability, and operational manageability for voice services.
