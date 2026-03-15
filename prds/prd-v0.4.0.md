# PRD: Claw v0.4.0 — "Deploy"

> **Inherits from:** `prd-core.md`. Delta from v0.3.0. This is the transition from "impressive demo" to "real platform."

## Release Summary

| Field | Value |
|-------|-------|
| **Version** | 0.4.0 |
| **Codename** | Deploy |
| **Target date** | Month 2 from project start |
| **Demo audience** | First external developers, hardware partners evaluating platform adoption |
| **Success criteria** | An external developer builds and deploys an agent-powered hardware product on Claw without hand-holding |

## Strategic Context

v0.1–v0.3 proved the thesis: agentic hardware is compelling, personality matters, consumers can extend. v0.4 answers the question every VC and partner asks next: **"Can someone other than your team build on this?"**

This release transitions Claw from a demo to a platform. The bar shifts from "does the demo work?" to "can a stranger succeed with the docs?"

## Delta from v0.3.0

### New in v0.4.0

#### S16: Agent Deployment
- **What:** One-click deployment of configured agents from the Claw client.
- **Deployment targets:**

  | Target | Description | Use case |
  |--------|-------------|----------|
  | **API** | Agent exposed as REST/WebSocket API endpoint | Integrate into existing apps or services |
  | **Web app** | Standalone web app with chat UI + device connection | Share a link, anyone can use it |
  | **Embeddable widget** | Drop-in `<script>` tag for existing websites | Hardware manufacturer's product page |

- **Requirements:**
  - Deploy button in builder panel → select target → configure (custom domain, branding) → deploy
  - Deployed agent includes: personality config, behavioral rules, skills, memory policies, device manifest
  - Deployed agent connects to Claw-hosted runtime (see S18)
  - API deployment includes auto-generated API docs (OpenAPI spec)
  - Web app deployment includes basic branding (logo, colors, name)
  - Deployment status: live / paused / error
  - Versioning: deploy creates a version, can roll back
- **Monetization:** This is a paid feature. Free tier: 1 deployment, 100 MAU. Paid tiers beyond.

#### S17: Multi-Device Support
- **What:** A single agent can work with multiple device types and multiple device instances.
- **Requirements:**
  - Agent can be bound to multiple device manifests
  - Agent adapts behavior based on which device is currently connected
  - Device switcher in client: "Talking to: Wrist Sensor" / "Talking to: Desk Companion"
  - Agent context includes which device is active
  - Conversation can span devices: "My wrist sensor shows high HR, can you make Buddy give me a calm-down sequence?"
  - Device manifest registry: developers register device types with sensor/actuator configs

#### S18: Claw Cloud Hosting
- **What:** Managed hosting for agent runtime. Developer doesn't need their own server.
- **Requirements:**
  - Agent runtime runs on Claw infrastructure
  - Auto-scaling based on usage (but simple — not building Kubernetes)
  - Persistent storage for: chat history, memory, agent config, user data
  - Uptime target: 99.5% (acceptable for early platform)
  - Region: single region (US) for v0.4
- **Pricing model:** Usage-based. Metered on: agent invocations + LLM tokens (pass-through + margin) + storage.
- **Composable:** Developer can opt out of Claw hosting and self-host the runtime. We provide a Docker image.

#### S19: Agent Tracing
- **What:** Visible reasoning trace for agent decisions. For developers, not end users.
- **Requirements:**
  - Each agent response generates a trace:
    ```
    Trace #4821
    ├── User message received: "Should I work out?"
    ├── Context assembled: HR=72bpm, activity=sedentary, last_workout=yesterday
    ├── Personality applied: tone=warm, rules=[warn if HR>170]
    ├── LLM called: Claude Opus, 1,247 tokens in, 312 tokens out
    ├── Actuator decision: nod (confidence: 0.8)
    ├── Response generated: "Your recovery looks great..."
    └── Latency: 2.3s total (0.1s context, 1.9s LLM, 0.3s actuator)
    ```
  - Traces viewable in builder panel under "Debug" tab
  - Filter by: time range, error traces only, actuator traces, slow traces
  - Trace retention: 7 days (free), 30 days (paid)
- **This is the "behind-the-curtain" moment in VC deep-dives:** "Here's exactly how the agent decided to nod and what data informed its health advice."

#### S20: Developer Documentation
- **What:** Comprehensive docs enabling external developers to build on Claw without team support.
- **Deliverables:**
  - **Quickstart guide:** "Zero to deployed health agent in 30 minutes"
  - **Device integration guide:** How to connect new hardware (BLE characteristics, manifest format)
  - **Personality configuration guide:** All primitives with examples
  - **API reference:** Agent runtime API, deployment API, device abstraction API
  - **Firmware template:** Reference M5Stack firmware that developers can fork
  - **Example agents:** Health agent, companion agent (open-sourced from demos)
- **Quality bar:** A competent developer with ESP32 experience can follow the quickstart and have a working agent in one sitting.

#### S21: User Accounts and Auth
- **What:** Multi-user support with authentication.
- **Requirements:**
  - Email + password auth (or OAuth with Google/GitHub)
  - Developer accounts: can create/edit/deploy agents
  - Consumer accounts: can use deployed agents, teach skills, manage memory
  - Per-account data isolation
  - API keys for deployed agents
  - No RBAC yet — just developer vs consumer roles

## Out of Scope (Deferred)

- Analytics dashboard (engagement, conversation quality) → v0.5
- Nordic hardware support → v0.5
- B2B features (orgs, teams, fleet management) → v0.5
- On-device inference → v0.5
- Marketplace → v0.5
- White-label deployment → v0.5
- Voice input / TTS → future
- Payment processing / billing → v0.4.x (needed before v0.5, but can be a patch release)

## Engineering Estimates

| Task | Sessions | Engineers | Calendar |
|------|----------|-----------|----------|
| Deployment pipeline (API, web app, widget) | 15–20 | 2 | Week 4–5 |
| Claw cloud hosting infrastructure | 10–15 | 1 | Week 4–5 |
| Multi-device support | 8–10 | 1 | Week 5 |
| Agent tracing | 6–8 | 1 | Week 5–6 |
| User accounts + auth | 6–8 | 1 | Week 5 |
| Developer documentation | 8–10 | 1 | Week 6–7 |
| Integration + external dev beta test | 10–12 | 2 | Week 7–8 |
| **Total** | **~75 sessions** | **4–5 engineers** | **Month 2** |

## Acceptance Criteria

### Deployment
- [ ] Agent deploys as API with auto-generated docs, callable from curl
- [ ] Agent deploys as standalone web app accessible via URL
- [ ] Agent deploys as embeddable widget, works on a test HTML page
- [ ] Deployment can be paused and resumed
- [ ] Rollback to previous deployment version works

### Multi-Device
- [ ] Agent works with two different device configurations in same session
- [ ] Device switcher correctly changes agent context
- [ ] Cross-device commands work ("tell Buddy to nod")

### Cloud
- [ ] Agent runs on Claw-hosted infrastructure without developer managing servers
- [ ] Docker image available for self-hosting
- [ ] Data persists across runtime restarts

### Tracing
- [ ] Every agent response has a viewable trace
- [ ] Trace shows: context assembly, LLM call, actuator decision, latency breakdown
- [ ] Traces filterable by time and type

### Developer Experience
- [ ] External developer follows quickstart and has working agent within 1 hour (timed test)
- [ ] All documented APIs work as described
- [ ] Firmware template compiles and flashes to M5Stack without modification

### Auth
- [ ] Developer can sign up, create agent, deploy
- [ ] Consumer can sign up, use deployed agent, teach skills
- [ ] Data isolation: users cannot see each other's agents or conversations

## Definition of Done

v0.4.0 is done when:
1. An external developer (not on the team) successfully builds and deploys an agent using only the documentation
2. Deployed agent is accessible via public URL and works with BLE device
3. At least 3 external developers have tested the platform and provided feedback
4. Cloud hosting is stable for 72 hours under simulated load
5. Code is committed and tagged `v0.4.0`
