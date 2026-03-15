# Claw Platform — Core PRD

> This document defines the enduring product vision, principles, and architecture that all version-specific PRDs inherit from. Version-specific PRDs contain only deltas. Edit this document when foundational assumptions change; git history provides the record.

## 1. Problem Statement

Hardware manufacturers — from startups to mid-market — systematically underinvest in software because:

1. **Talent gap.** Embedded teams are hardware-first. Building consumer-grade intelligent software requires a different skill set they don't have and can't easily hire for.
2. **Template ceiling.** Existing platforms (Tuya, Arduino Cloud) offer template-based intelligence: if-this-then-that rules, fixed dashboards, canned automations. This was acceptable in 2020. In 2026, users expect to *talk* to their devices, ask open-ended questions, and get contextual, adaptive responses.
3. **Monolithic lock-in.** Platforms like TuyaOS bundle device SDK + cloud + app in a rigid stack. Manufacturers who outgrow one component can't swap it without leaving the whole ecosystem.
4. **No personality.** Today's smart devices are purely utilitarian. There's no mechanism to give a device character, warmth, or brand-aligned behavior — things that drive consumer attachment and retention.

## 2. Solution

Claw is a **runtime and development platform for agentic hardware experiences.**

- **For developers/manufacturers:** Build agents that understand hardware signals, control actuators, and hold natural conversations — with configurable personality and domain behavior — using a prosumer-grade unified client. No ML team required.
- **For consumers (long-term):** Extend and personalize the agent on hardware they own, within manufacturer-defined safety boundaries.
- **For the ecosystem:** Composable cloud services (hosting, tracing, analytics) that customers adopt incrementally, not as a monolithic buy-in.

## 3. Product Principles

### P1: Demo-driven development
Every internal milestone must produce a 90-second demoable artifact. If it can't be demoed, it doesn't ship as a milestone.

### P2: One client, two modes
A single Claw client serves both builders and consumers. Builder tools live in panels and views that coexist with the consumer chat experience. The same person can switch between building and using without changing apps. Architecturally, builder and consumer components remain modular for future separation.

### P3: Agent-first, not rule-first
Every interaction with hardware goes through the agent loop. No falling back to if-this-then-that as primary logic. The agent is the application.

### P4: Composable over monolithic
Every cloud service we offer (hosting, tracing, analytics, auth) must be independently adoptable and independently replaceable. Customers can use our hosting with their own analytics, or vice versa.

### P5: Hardware as context, not constraint
The device abstraction layer presents hardware capabilities as structured context to the agent — sensor readings, actuator capabilities, device metadata. The agent reasons about hardware; it doesn't hardcode hardware-specific logic.

### P6: Personality is a feature, not a gimmick
Structured personality configuration (moods, behavioral rules, communication style, memory policies) is a first-class product surface, not an afterthought system prompt.

### P7: Safe extensibility
When consumers extend agents on hardware they own, manufacturer-defined boundaries (safety limits, prohibited actions, required behaviors) are enforced at the runtime level, not by trusting the consumer's prompt.

## 4. Users and Personas

### Primary: Hardware Developer ("Dev Dana")
- Works at a 20-50 person hardware company or is an indie maker
- Strong embedded/firmware skills, limited software/AI experience
- Wants to add intelligent software to their hardware product without hiring an ML team
- Success = ships an agent-powered product in weeks, not months

### Secondary: Hardware Manufacturer PM ("PM Pat")
- Product manager at a hardware company evaluating platforms
- Cares about: time-to-market, unit economics, vendor lock-in risk, support
- Success = confident Claw won't become a bottleneck or lock-in trap

### Tertiary (Long-term): End Consumer ("Consumer Chris")
- Bought hardware powered by Claw
- Wants to personalize, extend, and interact with their device agent
- Not technical — expects app-store-level simplicity
- Success = "my device feels like it knows me and I can teach it new things"

### Quaternary: Venture Investor ("VC Vic")
- Evaluating Claw for seed/Series A investment
- Wants to see: technical moat, market size, team velocity, demo that creates conviction
- Success = "this team moves fast and this product has a real wedge"

## 5. System Architecture

### 5.1 Claw Client (Unified)
- **Foundation:** Built on OpenClaw gateway server. Web-based (desktop + mobile browser).
- **Chat view:** Primary interaction surface. User ↔ agent conversation. Sensor data context shown inline or in side panel.
- **Builder panel:** Agent personality configuration, device binding, skill definition, behavioral rules. Accessed via mode toggle or sidebar. Not a separate app.
- **Device panel:** Live sensor data visualization, device connection status, actuator controls (for testing). Graphs, real-time data streams.
- **Mobile:** Responsive web. No native app in early versions. Chat-first layout on small screens with minimal sensor viz.

### 5.2 Claw Agent Runtime
- **Agent harness:** Built on OpenClaw. Manages agent lifecycle, tool execution, conversation history.
- **Personality engine:** Translates structured personality config (moods, rules, tone, memory policies) into agent behavior. Abstracts away raw system prompts from the user.
- **Device abstraction layer (DAL):** Normalizes hardware capabilities into a structured schema. Sensors → typed data streams. Actuators → typed action schemas. Device capabilities → manifest.
- **Runs on:** Developer's machine (dev mode), Claw cloud (production), or customer's own infrastructure (composable mode).

### 5.3 LLM Layer
- **Provider:** Claude Opus (demo/default). Provider-agnostic architecture for future multi-provider support.
- **Inference location:** Cloud (primary), phone/laptop (local mode for dev/demo where latency matters less than privacy), on-device (future, only for preprocessing: wake-word, basic sensor classification).
- **Context assembly:** Runtime assembles LLM context from: conversation history + live sensor data + device manifest + personality config + user-defined skills/rules + manufacturer safety constraints.

### 5.4 Hardware Layer
- **BLE communication:** Primary device ↔ client/runtime protocol for early versions.
- **Supported hardware (v0.1–v0.3):** M5Stack ESP32 family.
- **Future:** Nordic nRF series, WiFi-direct, Thread/Matter, USB-serial (dev mode).
- **On-device firmware:** Lightweight sensor data collection + BLE advertising + actuator control. Agent logic does NOT run on-device in early versions.

### 5.5 Cloud Services (v0.4+, composable)
- **Hosting:** Agent runtime as a managed service.
- **Tracing:** Agent decision logs, tool execution traces.
- **Analytics:** User engagement, conversation quality, device health.
- **Auth:** User/device authentication, manufacturer permission boundaries.
- **Each service independently adoptable and replaceable.**

## 6. Monetization Model

| Tier | What | Price Signal |
|------|------|-------------|
| **Free** | Claw client, agent runtime, device abstraction layer, local dev mode | $0 — this is the growth engine |
| **Deploy** | One-click deployment as API / web app / embeddable widget. Claw-hosted runtime. | Per-deployment or per-MAU. This is primary monetization. |
| **Cloud services** | Tracing, analytics, hosting, auth — individually priced | Usage-based per service. Modular adoption. |
| **Enterprise** | White-label, fleet management, SLAs, dedicated support | Contract-based |

**What we explicitly don't charge for:** Runtime/middleware installs per device. This is a growth-killing move for a platform play.

## 7. Personality System (Design Direction)

> Detailed design is out of scope for this document. This section captures architectural intent.

Personality is configured through structured primitives, not raw prompts:

| Primitive | Example | Effect |
|-----------|---------|--------|
| **Tone** | `{ style: "warm-professional", humor: 0.3 }` | Controls language register and affect |
| **Behavioral rules** | `"Always recommend rest if heart rate > 170 for > 5 min"` | Hard constraints on agent behavior |
| **Skills** | `{ name: "morning-greeting", trigger: "wake-word", action: "wave + say good morning" }` | Teachable behaviors combining speech + actuation |
| **Moods** | `{ baseline: "calm", triggers: { high_activity: "energetic", late_night: "quiet" } }` | Context-dependent personality shifts |
| **Memory policies** | `{ remember: ["user preferences", "health trends"], forget_after: "30d", never_store: ["raw health data"] }` | What the agent retains and for how long |

These primitives are translated by the personality engine into LLM context at runtime. The user never sees or writes a system prompt.

## 8. Device Abstraction Layer (Design Direction)

The DAL presents hardware to the agent as structured context:

```
DeviceManifest {
  device_id: "m5stack-core2-001"
  type: "wearable" | "tabletop" | "embedded"
  sensors: [
    { id: "hr", type: "heart_rate", unit: "bpm", sample_rate: "1Hz" },
    { id: "accel", type: "accelerometer", unit: "m/s²", axes: 3, sample_rate: "50Hz" },
    { id: "temp", type: "temperature", unit: "°C", sample_rate: "0.1Hz" }
  ]
  actuators: [
    { id: "servo1", type: "servo", range: [0, 180], unit: "degrees" },
    { id: "display", type: "screen", resolution: "320x240" }
  ]
  constraints: {
    manufacturer: {
      max_servo_speed: 90,        // degrees per second
      prohibited_actions: [],
      required_behaviors: ["warn_on_high_hr"]
    }
  }
}
```

The agent receives this manifest as context and can reference sensor data and issue actuator commands using the structured schema. The DAL handles translation to device-specific BLE characteristics and firmware commands.

## 9. Success Criteria (Pre-Seed)

| Criteria | Measurable Target |
|----------|------------------|
| **Demo conviction** | 3+ VC meetings booked directly from seeing the demo |
| **Technical velocity** | v0.1 in 3 days, v0.2 in 7 days, v0.3 in 21 days |
| **Developer interest** | 10+ developers on waitlist from demo exposure |
| **Fundraise** | Term sheet within 60 days of first demo |
| **Team throughput** | 20-25 Claude Code sessions/day across team, >80% resulting in merged code |

## 10. Risks and Mitigations

| Risk | Severity | Mitigation |
|------|----------|-----------|
| **BLE latency makes agent feel slow** | High | Optimistic UI (show "thinking…"), stream responses, cache frequent sensor queries |
| **LLM costs at scale** | Medium | Usage-based pricing passes cost to deployers; future on-device models for common queries |
| **OpenClaw dependency** | Medium | Abstract OpenClaw behind our own interfaces from day 1; swap-able if needed |
| **Scope creep pre-fundraise** | High | Strict version gating. Each release has a 90-second demo script. If a feature isn't in the script, it doesn't ship. |
| **Hardware reliability in demos** | High | Always have 2 backup devices. Pre-test every demo scenario. Graceful degradation to simulated device mode. |
| **Personality = just a system prompt wrapper** | Medium | Invest in structured primitives that compose, not string templates. Show differentiated behavior in demos. |

## 11. Non-Goals (Things We Explicitly Won't Build Pre-v1.0)

- Native mobile apps (web responsive is sufficient)
- Our own LLM / foundation model
- Full RTOS replacement (we work WITH MCU SDKs, not replace them)
- Home automation hub features (we're a dev platform, not a consumer hub)
- Hardware sales or manufacturing
- Marketplace with payments (community sharing yes, commerce no)
