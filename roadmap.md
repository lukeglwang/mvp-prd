# Claw Platform — Product Roadmap

> Working document. Version-controlled via git. Last updated: 2026-03-15.

## Vision

Claw is the runtime and development platform for agentic hardware experiences. We give developers and hardware manufacturers the fastest path from "dumb device" to "intelligent, personality-rich agent" — without needing a world-class software team.

Built on the OpenClaw agent harness, Claw extends computer-use agent architecture to the physical world: sensors, actuators, BLE peripherals, and embedded MCUs become first-class citizens in an agentic loop.

## Strategic Context

| Dimension | Position |
|-----------|----------|
| **Stage** | Pre-seed / Seed. Zero to one. |
| **Primary metric (now)** | Demo velocity → fundraise conviction |
| **Primary metric (6mo)** | Active developers building on Claw |
| **Go-to-market** | B2D (seed growth) → B2B (scale revenue) |
| **Monetization** | Free runtime → paid deployment + paid cloud services (hosting, tracing, analytics) |
| **Core advantage** | Agent experience + systems/OS engineering. Prior SOTA coding agents, high-performance consensus engines. Deep consumer internet expertise. |

## Competitive Positioning

| Competitor | Their lane | Our differentiation |
|------------|-----------|---------------------|
| **TuyaOS** | Template-based IoT platform, rigid cloud | Agentic intelligence (not template), composable cloud, personality layer |
| **Arduino** | Hobbyist hardware abstraction | Agent-native, production-grade, built-in LLM harness |
| **Home Assistant** | Self-hosted home automation | Agent-first UX (not rule-based), developer platform, B2B deployable |
| **Particle / Balena** | Fleet management + device OS | Agentic application layer, not just device management |

## Release Philosophy

- **Closed-loop releases.** Each version is a playable, demoable artifact. No "infrastructure-only" releases pre-seed.
- **Demo-driven scoping.** Each release targets a specific demo scenario that can be shown in 90 seconds.
- **Vertical before horizontal.** Nail one device + one scenario deeply before expanding hardware/use-case breadth.
- **Ship the loop, not the feature.** Every release should demo the full build → deploy → interact → tweak cycle, even if shallow.

---

## Release Timeline

### v0.1.0 — "First Pulse"
**Target: Day 2–3 | Demo: "Talk to your hardware"**

| Area | Scope |
|------|-------|
| **Client** | Claw unified client (web, built on OpenClaw gateway). Chat + device panel. |
| **Device** | M5Stack ESP32 connected via BLE. Read basic sensor data (accelerometer, temperature). |
| **Agent** | Claude Opus-backed agent receives sensor context, answers questions about device state. |
| **Loop** | User connects device → agent sees sensor data → user asks "what's the temperature?" → agent answers from live data. |

**What this proves:** The core thesis works. An LLM agent can ingest hardware signals and reason about them in real-time through a conversational interface.

**Deliberately excluded:** Personality config, persistence, actuator control, any cloud infra, mobile.

---

### v0.2.0 — "Health Agent"
**Target: Day 5–7 | Demo: "Your wearable has a brain"**

| Area | Scope |
|------|-------|
| **Client** | Claw client with sensor data visualization (live graphs), structured personality config panel (not raw prompts), chat history persistence. |
| **Device** | M5Stack ESP32 as wearable proxy: heart-rate sensor, accelerometer for activity detection. |
| **Agent** | Health-aware agent with configurable personality. Answers: "Based on your heart rate trends, I'd suggest lighter workouts today." Remembers prior conversations. |
| **Personality** | Structured config: tone (clinical ↔ casual), verbosity, behavioral rules (e.g., "always warn if HR > 180"). Stored as agent config, not raw system prompt. |
| **Storage** | Chat history + agent context persisted server-side. |
| **Mobile** | Claw client loads in mobile browser. Responsive layout for chat + minimal sensor viz. No native app. |

**What this proves:** Devs can configure an agent personality and domain behavior without writing system prompts. Hardware data + persistent context = genuinely useful agent.

**Deliberately excluded:** Actuator control, multi-device, export/deploy, monitoring, user extensibility.

---

### v0.3.0 — "Companion"
**Target: Week 2–3 | Demo: "Your desk buddy has a soul"**

| Area | Scope |
|------|-------|
| **Client** | Agent personality studio (moods, skills, memory/context rules, behavioral rules) in builder panel. Consumer view: clean chat + device status. |
| **Device** | M5Stack ESP32 + servo motors (tabletop companion). Agent controls physical movement. |
| **Agent** | Personality-rich companion. Expresses mood via motor movements (nods, looks around, reacts). Remembers user across sessions. Extensible skills. |
| **Actuators** | Agent can decide to trigger motor actions as part of responses. Structured action schema: `{ action: "nod", intensity: 0.7 }`. |
| **User extensibility** | Consumer can add simple skills/behaviors to their device agent from the same client ("teach it to wave when I say good morning"). |
| **Device abstraction** | First version of hardware abstraction layer: sensor registry, actuator registry, capability manifest per device. |

**What this proves:** The personality layer works. Physical expression makes agents feel alive. Users (not just devs) can extend agent behavior. This is the fundraise-closer demo.

**Deliberately excluded:** Multi-device, export/deploy, cloud hosting, analytics, Nordic support.

---

### v0.4.0 — "Deploy"
**Target: Month 2 | Demo: "From prototype to production in one click"**

| Area | Scope |
|------|-------|
| **Deployment** | Deploy agent as: (1) API endpoint, (2) embeddable web widget, (3) standalone web app. One-click from builder. |
| **Multi-device** | Support multiple device types per agent. Device capability manifest drives what the agent can access. |
| **Tracing** | Agent reasoning trace visible in builder. Decision log: "User asked X → I checked sensor Y → I responded Z." |
| **Cloud hosting** | Claw-hosted agent runtime. Developer doesn't need their own infra. Pay-per-use. |
| **Developer docs** | API reference, quickstart guide, device integration guide. |

**What this proves:** This is a platform, not a demo. Developers can build and ship products on Claw.

**Deliberately excluded:** Full analytics dashboard, Nordic support, marketplace, fleet management.

---

### v0.5.0 — "Platform"
**Target: Month 3–4 | Demo: "The operating system for smart hardware"**

| Area | Scope |
|------|-------|
| **Analytics** | User engagement analytics, conversation analytics, device health metrics. Dashboard in builder. |
| **Composable cloud** | Modular services: hosting, tracing, analytics, auth. Customers pick what they use. Bring-your-own for the rest. |
| **Nordic support** | nRF5340 / nRF52840 device abstraction. BLE + Thread/Matter. |
| **B2B features** | Org accounts, role-based access, device fleet overview, white-label deployment. |
| **On-device inference** | Lightweight on-device models for voice wake-word, basic sensor classification. Reduce cloud dependency for latency-sensitive interactions. |
| **Marketplace foundation** | Community-shared skills, personality templates, device profiles. |

---

## Architecture Overview (Stable Across Versions)

```
┌─────────────────────────────────────────────────┐
│                  Claw Client                     │
│  (Web app on OpenClaw gateway — desktop/mobile)  │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Chat UI  │  │ Builder  │  │ Device Panel  │  │
│  │          │  │ Panel    │  │ (sensors/viz) │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│              Claw Agent Runtime                  │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Agent    │  │Personality│  │ Device        │  │
│  │ Harness  │  │ Engine   │  │ Abstraction   │  │
│  │(OpenClaw)│  │          │  │ Layer         │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
└──────────────────┬──────────────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
┌──────────────┐   ┌──────────────┐
│  LLM Provider│   │   Hardware   │
│  (Claude etc)│   │   (BLE/USB)  │
│              │   │  ┌─────────┐ │
│              │   │  │ M5Stack │ │
│              │   │  │ Nordic  │ │
│              │   │  └─────────┘ │
└──────────────┘   └──────────────┘
```

## Key Metrics Per Release

| Version | North Star Metric | Target |
|---------|------------------|--------|
| v0.1.0 | "Does it work?" — internal team demo | Binary pass/fail |
| v0.2.0 | VC demo conviction — "I want to fund this" | 3+ VC meetings booked off demo |
| v0.3.0 | Fundraise close + first external dev interest | Term sheet + 10 waitlist signups |
| v0.4.0 | External devs shipping on Claw | 5+ deployed agents by non-team devs |
| v0.5.0 | Revenue + retention | First paying customers, 60%+ MAU retention |

## Open Questions (Tracked)

- [ ] Product name: "Claw" is working name. Final brand TBD.
- [ ] On-device inference timeline: when do we invest in edge models beyond voice/vision preprocessing?
- [ ] Matter/Thread support: do we need this for B2B, or is BLE sufficient through v0.5?
- [ ] Pricing model details: per-deployment, per-MAU, per-API-call, or tiered?
- [ ] Hardware manufacturer restrictions API: how do OEMs limit what consumers can extend?
