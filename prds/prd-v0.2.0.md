# PRD: Claw v0.2.0 — "Health Agent"

> **Inherits from:** `prd-core.md`. Delta from v0.1.0. This is the VC demo version.

## Release Summary

| Field | Value |
|-------|-------|
| **Version** | 0.2.0 |
| **Codename** | Health Agent |
| **Target date** | Day 5–7 from project start |
| **Demo audience** | VCs, potential hardware partners |
| **Demo duration** | 3 minutes (expanded for external audience) |
| **Success criteria** | External viewer says "I want this for my product" or "I want to invest in this" |

## Demo Script (3 minutes)

> This is the VC fundraise demo. Every feature in v0.2.0 must serve this script.

### Act 1: "Meet your health agent" (0:00–0:45)
1. Open Claw client. Show it's a web app — "works on any device with a browser."
2. M5Stack is already connected (pre-paired). Device panel shows live heart rate and accelerometer data with real-time graphs.
3. Chat: "How am I doing right now?"
4. Agent responds with interpretation of current HR, activity level, and trend: "Your resting heart rate is 68 bpm, which is in your healthy range. You've been sedentary for about 20 minutes."

### Act 2: "It knows you" (0:45–1:30)
5. Chat: "Should I go for a run right now?"
6. Agent responds with personalized advice based on: current HR, recent activity (from session history), and configured behavioral rules: "Your recovery looks good — heart rate has been stable at resting. A moderate run would be great right now. I'd suggest keeping it under zone 3 based on your pattern today."
7. Show the builder panel briefly: "Here's how the developer configured this agent's health personality — no code, just structured rules."
8. Show personality config: tone is "warm-professional," behavioral rule "warn if HR > 170 sustained for > 3 min."

### Act 3: "Build it yourself" (1:30–2:30)
9. In builder panel, add a new behavioral rule: "If user asks about nutrition, remind them to log meals in their nutrition app."
10. Chat: "What should I eat after my run?"
11. Agent responds following the new rule — gives general advice AND reminds about the nutrition app.
12. "That took 10 seconds to add. No code. No redeployment. The agent just got smarter."

### Act 4: "This is a platform" (2:30–3:00)
13. Pull up same URL on phone (mobile browser). Show chat works, sensor data visible.
14. "Same agent, same device, now in a consumer's pocket. Imagine this for your hardware product."
15. Show on phone: previous chat history is preserved. "It remembers everything."

## Delta from v0.1.0

### New in v0.2.0

#### S5: Sensor Data Visualization
- **What:** Real-time graphs for sensor data in the device panel.
- **Requirements:**
  - Line chart for heart rate (rolling 5-minute window)
  - Activity chart for accelerometer magnitude (rolling 5-minute window)
  - Temperature as a simple gauge/number (no graph needed)
  - Charts update in real-time as BLE data streams
  - Lightweight charting library (e.g., Chart.js, uPlot — whatever is fastest to integrate)
- **Not required:** Historical data beyond current session. Zoom/pan. Export.

#### S6: Heart Rate Sensor Integration
- **What:** Integrate pulse/heart rate sensor with M5Stack.
- **Options (pick fastest to integrate):**
  - M5Stack Heart Rate unit (MAX30100)
  - External pulse sensor via GPIO
  - Simulated HR data from accelerometer-based estimation (fallback for demo)
- **Requirements:**
  - HR reading in BPM at 1Hz
  - Basic quality indicator (good signal / poor signal)
  - Firmware handles sensor reading + BLE characteristic update
- **Demo note:** For VC demo, simulated HR is acceptable if real sensor is flaky. Transparent to the agent layer.

#### S7: Personality Configuration UI
- **What:** Builder panel with structured personality configuration.
- **Requirements:**
  - **Tone selector:** Dropdown or slider for communication style (clinical ↔ casual ↔ playful). Minimum 3 presets.
  - **Behavioral rules:** List of natural-language rules that the agent follows. Add/remove/edit. E.g., "Always warn if heart rate exceeds 170 bpm for more than 3 minutes."
  - **Domain context:** Text field for domain-specific knowledge the agent should have. E.g., "This device is worn on the wrist. It measures heart rate and movement."
  - **Live preview:** Changes take effect on next message (no restart/redeploy).
  - **NOT raw system prompt.** The UI assembles these structured inputs into agent context behind the scenes.
- **Storage:** Personality config persisted in local storage (v0.2) or server-side if OpenClaw gateway supports it.
- **What's deferred to v0.3:** Moods, skills, memory policies. v0.2 is tone + rules + domain context only.

#### S8: Chat History Persistence
- **What:** Conversations survive page refresh and are available across sessions.
- **Requirements:**
  - Chat history stored server-side (OpenClaw gateway or simple DB)
  - History loads on client open
  - Agent receives recent history (last 20 messages) as context with each query
  - Clear history button available
  - History is per-device (different device = different conversation thread)
- **Not required:** Search, export, multi-conversation management.

#### S9: Mobile Responsive Layout
- **What:** Claw client works in mobile browsers with a usable (not perfect) experience.
- **Requirements:**
  - Chat is the primary view on mobile (full-width)
  - Device panel accessible via tab/toggle (not visible simultaneously with chat on small screens)
  - Builder panel accessible via hamburger menu or bottom tab
  - Sensor graphs render correctly on mobile viewport
  - Touch-friendly controls (no hover-dependent interactions)
- **Tested on:** Chrome on Android, Safari on iOS. Must be functional, doesn't need to be pixel-perfect.

#### S10: Agent Context Assembly (Enhanced)
- **What:** Agent receives richer context than v0.1.
- **Context bundle per message:**
  ```json
  {
    "device_manifest": { /* sensor types, capabilities */ },
    "live_sensors": { /* latest sensor snapshot */ },
    "sensor_history": {
      "heart_rate": { "last_5min": [/* downsampled array */], "trend": "stable" },
      "activity": { "last_5min": [/* accel magnitude array */], "level": "sedentary" }
    },
    "personality": {
      "tone": "warm-professional",
      "rules": ["warn if HR > 170 for > 3 min"],
      "domain_context": "Wrist-worn health wearable."
    },
    "conversation_history": [/* last 20 messages */]
  }
  ```
- **Agent behavior expectations:**
  - References specific sensor values in responses
  - Follows behavioral rules consistently
  - Adapts language to configured tone
  - Uses conversation history for continuity ("you mentioned earlier…")
  - Does NOT hallucinate sensor data — if data is unavailable, says so

## Out of Scope (Deferred)

- Actuator/motor control → v0.3
- User accounts / multi-user → v0.4
- Agent deployment/export → v0.4
- Moods, skills, memory policies → v0.3
- On-device inference → v0.5
- Consumer extensibility → v0.3
- Tracing / decision logs → v0.4

## Engineering Estimates

| Task | Sessions | Engineers | Calendar |
|------|----------|-----------|----------|
| Heart rate sensor firmware + BLE | 3–4 | 1 | Day 4 |
| Sensor visualization (charts) | 3–4 | 1 | Day 4 |
| Personality config UI | 4–5 | 1 | Day 4–5 |
| Chat history persistence | 3–4 | 1 | Day 4–5 |
| Enhanced agent context assembly | 3–4 | 1 | Day 4–5 |
| Mobile responsive layout | 2–3 | 1 | Day 5 |
| Integration + VC demo polish | 4–5 | 2 | Day 6–7 |
| **Total** | **~25 sessions** | **4–5 engineers** | **Day 4–7** |

## Acceptance Criteria

### Functional
- [ ] Heart rate displays in device panel with real-time graph
- [ ] Accelerometer activity level displays with real-time graph
- [ ] Agent accurately interprets HR data and gives health-relevant responses
- [ ] Personality tone changes are reflected in agent's next response
- [ ] Adding a behavioral rule changes agent behavior within 1 message
- [ ] Chat history survives browser refresh
- [ ] Chat history loads on new browser session
- [ ] Full demo script runs 3x without errors

### Mobile
- [ ] Chat is fully functional on mobile Chrome and Safari
- [ ] Sensor data is viewable on mobile (toggled view)
- [ ] Chat history is visible and scrollable on mobile

### Demo Quality
- [ ] Agent responses feel natural, not robotic
- [ ] Sensor data updates feel real-time (no visible lag > 1s in UI)
- [ ] Builder panel personality config is intuitive enough that a non-engineer can add a rule
- [ ] Transition between desktop and mobile demo takes < 10 seconds

## Definition of Done

v0.2.0 is done when:
1. Full VC demo script runs successfully 3 times in a row
2. A non-engineer on the team can run the demo from written instructions
3. Mobile experience is "good enough" — no broken layouts, no missing data
4. A team member playing "skeptical VC" can ask 5 off-script health questions and get reasonable agent responses
5. Code is committed and tagged `v0.2.0`
