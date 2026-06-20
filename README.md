# Voice Services Integration: CPaaS Application and SBC

This document illustrates a reference network architecture for voice services integration between an application hosted on a Communications Platform as a Service (CPaaS) environment and an enterprise Session Border Controller (SBC). It also explains how inbound and outbound calls flow through the solution.

## 1. Reference Network Architecture

```mermaid
flowchart LR
    caller[External Caller / Callee\nPSTN or Mobile Network]
    carrier[Telecom Carrier / SIP Trunk Provider]
    sbc[Enterprise SBC\nSecurity, NAT, Topology Hiding,\nRouting, SIP Interworking]
    cpaas[CPaaS Voice Platform\nSIP Core, Media Services,\nCall Control APIs]
    app[Business Application\nDialer, IVR, Agent App,\nWorkflow Engine]
    webhook[Application Webhooks / Event Handling]

    caller <-->|SIP/RTP| carrier
    carrier <-->|SIP Trunk + RTP| sbc
    sbc <-->|SIP Interconnect + RTP| cpaas
    cpaas <-->|REST API / SDK| app
    cpaas --> webhook
    webhook --> app
```

## 2. Component Roles

### Business Application
- Initiates outbound calls using CPaaS APIs or SDKs.
- Receives events such as ringing, answered, failed, completed, and DTMF input.
- Applies business logic for IVR, routing, recording, automation, or agent workflows.

### CPaaS Voice Platform
- Provides the programmable voice layer.
- Controls call setup, teardown, call bridging, IVR, media playback, recording, and event notifications.
- Interconnects with the SBC over SIP for enterprise voice integration.

### Enterprise SBC
- Secures the SIP edge between the CPaaS environment and the enterprise or carrier network.
- Handles SIP normalization, codec policy, encryption, admission control, NAT traversal, and routing decisions.
- Protects internal voice infrastructure by hiding topology and enforcing policy.

### Carrier / SIP Trunk Provider
- Connects the enterprise voice environment to the PSTN or mobile networks.
- Delivers DID-based inbound calls and terminates outbound calls to public networks.

## 3. Signaling and Media Overview

- **Call signaling** typically uses **SIP** between the carrier, SBC, and CPaaS.
- **Media** typically uses **RTP/SRTP** for voice packets.
- **Application control** typically uses **HTTPS APIs, SDKs, or webhooks** between the business application and the CPaaS platform.

## 4. Outbound Call Flow

An outbound call starts inside the application and is delivered to the called party through the CPaaS platform, SBC, and carrier network.

### Outbound sequence
1. A user or workflow in the **business application** triggers an outbound call request.
2. The **application** sends a call initiation request to the **CPaaS platform** using an API or SDK.
3. The **CPaaS platform** creates the call leg and sends a **SIP INVITE** toward the **SBC**.
4. The **SBC** validates policy, applies any SIP normalization or security rules, and forwards the call to the **carrier / SIP trunk**.
5. The **carrier** routes the call to the destination on the **PSTN or mobile network**.
6. When the destination answers, signaling responses propagate back through the same path:
   - Destination / carrier
   - SBC
   - CPaaS platform
   - Application event callback
7. Media flows between the connected endpoints through the approved RTP path, usually crossing the **CPaaS platform**, **SBC**, and **carrier**.
8. During the call, the **application** can continue to control the session through the CPaaS platform for actions such as hold, transfer, record, or IVR prompts.

### Outbound path summary

**Application -> CPaaS -> SBC -> Carrier -> Called Party**

## 5. Inbound Call Flow

An inbound call starts from an external caller and is routed through the carrier and SBC before reaching the CPaaS application logic.

### Inbound sequence
1. An external customer dials a published **DID / service number**.
2. The **carrier / SIP trunk provider** receives the call and routes it to the enterprise **SBC**.
3. The **SBC** authenticates and validates the session, enforces security policies, and routes the call toward the **CPaaS platform**.
4. The **CPaaS platform** receives the SIP INVITE and invokes the configured application logic using:
   - a webhook,
   - a voice application URL,
   - or an SDK-driven event handler.
5. The **business application** decides how to handle the call, for example:
   - play a greeting,
   - collect DTMF,
   - route to an IVR menu,
   - connect to an agent,
   - or bridge to another destination.
6. The **CPaaS platform** applies that logic and establishes the required media path.
7. If the call is bridged to an internal or external endpoint, the CPaaS platform continues routing signaling and media through the **SBC** and **carrier** as required.
8. When the call ends, completion events are sent back to the **application** for logging, reporting, or workflow updates.

### Inbound path summary

**Calling Party -> Carrier -> SBC -> CPaaS -> Application Logic**

## 6. Why the SBC Is Important in This Integration

The SBC is a critical boundary element in this design because it:

- protects the enterprise voice edge,
- controls which SIP peers can connect,
- enforces codec and media policies,
- supports SIP normalization between platforms,
- enables routing for inbound and outbound call legs,
- and provides a controlled demarcation point between the CPaaS environment and the external voice network.

## 7. Simple End-to-End View

```text
Outbound:
Application -> CPaaS -> SBC -> Carrier -> PSTN User

Inbound:
PSTN User -> Carrier -> SBC -> CPaaS -> Application
```
