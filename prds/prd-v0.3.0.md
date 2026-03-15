# PRD: Claw v0.3.0 — "Companion"

> **Inherits from:** `prd-core.md`. Delta from v0.2.0. This is the fundraise-closer and first user-extensibility demo.

## Release Summary

| Field | Value |
|-------|-------|
| **Version** | 0.3.0 |
| **Codename** | Companion |
| **Target date** | Week 2–3 from project start |
| **Demo audience** | VCs (deep dive / partner meeting), early B2D developers, hardware partners |
| **Demo duration** | 5 minutes (two scenarios) |
| **Success criteria** | VC partner conviction for term sheet. First external developer asks for access. |

## Demo Script (5 minutes)

### Scenario A: Health Agent — Evolved (2 min)
> Continues from v0.2 but shows depth

1. Open Claw client. Agent is the same health agent from v0.2 — but now it remembers the user across sessions.
2. Chat: "Hey, how's my week been?"
3. Agent responds with multi-day summary: "You've been averaging 72 bpm resting this week, up slightly from last week. You had two high-intensity sessions. I'd suggest an active recovery day."
4. This demonstrates **memory** — the agent has retained context across multiple sessions.
5. Show memory configuration in builder: "remember user health trends," "forget raw data after 7 days."

### Scenario B: Tabletop Companion (3 min)
> The emotional moment that closes the fundraise

1. Switch to a different device: M5Stack + servo motors, sitting on a 3D-printed base on the table. "Meet Buddy."
2. Buddy's screen shows a simple face. Chat: "Good morning, Buddy!"
3. Buddy responds via chat AND physically nods (servo). Agent personality is "cheerful, expressive."
4. Chat: "I'm feeling a bit tired today."
5. Buddy responds empathetically, tilts head slightly (servo), says "Maybe start with something easy today? I'm here if you need me."
6. **Consumer extensibility demo:** "Now watch — imagine a user who bought this device wants to teach it something new."
7. Switch to consumer mode (same client, simplified view). Type: "Learn this: when I say 'dance time,' wiggle back and forth."
8. Type: "Dance time!" Buddy wiggles servos. "A consumer just taught their hardware a new trick — no code, no app update."
9. Switch back to builder mode. Show the skill was registered: `{ name: "dance-time", trigger: "dance time", action: "wiggle" }`. "Manufacturers can see what users teach their devices, and set boundaries on what's allowed."

## Delta from v0.2.0

### New in v0.3.0

#### S11: Actuator Control
- **What:** Agent can trigger physical actions on devices with actuators (servos, LEDs, displays, speakers).
- **Requirements:**
  - Actuator action schema:
    ```json
    {
      "action": "move_servo",
      "target": "servo1",
      "params": { "angle": 45, "speed": 60 }
    }
    ```
  - Agent decides when to trigger actuator actions as part of its response (tool use pattern)
  - Actions execute on device within 200ms of agent decision
  - Device manifest declares available actuators and their constraints
  - Manufacturer constraints enforced at runtime (e.g., max servo speed)
  - Agent can chain multiple actuator actions (nod = servo up then down)
- **Predefined action macros:**
  - `nod` — servo moves up/down
  - `shake_head` — servo moves left/right
  - `tilt` — servo tilts to angle
  - `wiggle` — servo oscillates rapidly
  - `display_emotion` — show emoji/face on M5Stack screen
- **Safety:**
  - Actuator commands validated against device manifest constraints before execution
  - Rate limiting: max 10 actuator commands per 5 seconds
  - Emergency stop: physical button on M5Stack kills actuator power

#### S12: Personality System (Full)
- **What:** Complete structured personality system beyond v0.2's tone + rules.
- **New primitives:**
  - **Moods:** Context-dependent personality shifts. Configured as triggers + behaviors.
    ```json
    {
      "moods": {
        "baseline": "cheerful",
        "triggers": {
          "user_seems_tired": { "mood": "gentle", "expression": "concerned_face" },
          "high_activity": { "mood": "energetic", "expression": "excited_face" },
          "late_night": { "mood": "calm", "expression": "sleepy_face" }
        }
      }
    }
    ```
  - **Skills:** Named, triggerable behaviors combining speech + actuation.
    ```json
    {
      "skills": [
        {
          "name": "morning-greeting",
          "trigger": "good morning",
          "actions": ["nod", "display_emotion:happy"],
          "response_style": "enthusiastic greeting referencing yesterday's activity"
        }
      ]
    }
    ```
  - **Memory policies:** What the agent remembers, forgets, and never stores.
    ```json
    {
      "memory": {
        "remember": ["user preferences", "activity trends", "conversation themes"],
        "summarize_after": "24h",
        "forget_after": "30d",
        "never_store": ["exact health readings after summarization"]
      }
    }
    ```
- **UI requirements:**
  - Mood configuration panel with trigger/behavior pairs
  - Skill builder: name + trigger phrase + actions (dropdown from device actuators) + response guidance
  - Memory policy config: what to remember, retention periods
  - All changes take effect on next message (no restart)

#### S13: Cross-Session Memory
- **What:** Agent retains context across sessions and days, not just within a conversation.
- **Requirements:**
  - Conversation summaries generated automatically at end of session (or after N messages)
  - Summaries stored server-side, loaded into agent context on new session
  - Agent can reference prior sessions: "Last Tuesday you mentioned…"
  - Memory is per-user-per-device (different devices maintain separate memory)
  - Memory management UI: user can view stored memories, delete specific ones
  - Memory policies (from S12) enforced: auto-summarize, auto-forget, never-store rules applied
- **Implementation approach:**
  - End-of-session: LLM summarizes conversation → stores summary with timestamp
  - Start-of-session: last 5 summaries loaded into context
  - Weekly: summaries condensed into higher-level summary (prevents context bloat)

#### S14: Consumer Extensibility
- **What:** End users (not just builders) can teach the agent new behaviors from the same client in a simplified view.
- **Requirements:**
  - Consumer mode: simplified view of Claw client — primarily chat, no builder panels
  - Natural language skill teaching: "Learn this: when I say X, do Y"
  - Agent parses intent and registers as a skill (using LLM)
  - New skill appears in builder panel for manufacturer visibility
  - **Manufacturer boundaries:**
    - Manufacturers define `allowed_extensions` in device manifest
    - Categories: `movement` (can user teach new movements?), `responses` (can user customize responses?), `triggers` (can user add new trigger phrases?)
    - Example constraint: `{ "allowed_extensions": ["responses", "triggers"], "blocked_extensions": ["movement"], "max_user_skills": 10 }`
  - Skills taught by consumers marked as `user_defined: true` in skill registry
- **Guardrails:**
  - User-defined skills cannot override manufacturer behavioral rules
  - User-defined skills validated by LLM before registration ("is this safe and appropriate?")
  - Max skill count per user (configurable by manufacturer, default 10)

#### S15: Device Abstraction Layer v1
- **What:** Formal abstraction layer making it device-agnostic (even though v0.3 still only supports M5Stack).
- **Requirements:**
  - Device manifest schema (as defined in prd-core.md §8) implemented and enforced
  - Sensor registry: typed sensors with metadata (unit, range, sample rate)
  - Actuator registry: typed actuators with constraints (range, speed, allowed actions)
  - Capability discovery: agent receives manifest and adapts behavior to available hardware
  - Abstraction tested by simulating a "different" device with different sensor/actuator set
- **Why now:** Needed for VC deep-dive — "show me this works with different hardware." Even if both devices are M5Stack, different sensor/actuator configs prove the abstraction works.

### Enhanced in v0.3.0

#### S6-Enhanced: Multi-Sensor Support
- **Additional sensors for companion device:**
  - Proximity sensor (is someone nearby?)
  - Ambient light (is it dark?)
  - Microphone level (is someone talking? — NOT speech recognition, just volume level)
- **These feed into mood triggers:** proximity → engagement level, light → time-of-day mood, mic → social context.

#### S9-Enhanced: Mobile — Consumer Mode
- **Mobile is the primary consumer surface.**
- Chat-first layout, no builder panels on mobile
- Sensor data available via expandable card (not separate panel)
- Skill teaching works on mobile: "Learn this: when I say hi, wave at me"

## Out of Scope (Deferred)

- Agent deployment/export → v0.4
- Multi-device simultaneous → v0.4
- User accounts / auth → v0.4
- Cloud hosting → v0.4
- Tracing / analytics → v0.4
- Nordic hardware support → v0.5
- On-device inference → v0.5
- Voice input (text-only for now) → future
- Speech-to-text / TTS → future (but architecturally planned for)

## Hardware Requirements (v0.3 Specific)

### Health Agent Device (from v0.2)
- M5Stack Core2 with heart rate sensor
- No changes from v0.2

### Companion Device (NEW)
- M5Stack Core2 (screen for face display)
- 2x SG90 servo motors (pan/tilt for head movement)
- 3D-printed base/chassis (simple mount)
- Optional: proximity sensor (ultrasonic or IR), ambient light sensor
- Power: USB-C (no battery needed for tabletop demo)

### Firmware Delta
- Servo control via BLE command characteristic
- Action macro execution on-device (receive "nod" command, execute pre-programmed servo sequence)
- Face/emoji display on M5Stack screen (triggered via BLE command)
- New sensor characteristics for proximity, light, mic level

## Engineering Estimates

| Task | Sessions | Engineers | Calendar |
|------|----------|-----------|----------|
| Servo firmware + BLE actuator commands | 5–6 | 1 | Day 8–9 |
| 3D print chassis + hardware assembly | — | 1 | Day 8 (parallel) |
| Actuator control in agent runtime | 4–5 | 1 | Day 9–10 |
| Personality system (moods, skills, memory) | 6–8 | 1 | Day 8–11 |
| Cross-session memory (storage + summarization) | 4–5 | 1 | Day 9–11 |
| Consumer extensibility (skill teaching) | 5–6 | 1 | Day 10–12 |
| Device abstraction layer v1 | 4–5 | 1 | Day 10–12 |
| Companion face display on M5Stack | 2–3 | 1 | Day 11 |
| Integration, demo polish, rehearsal | 5–6 | 2 | Day 13–15 |
| **Total** | **~42 sessions** | **4–5 engineers** | **Week 2–3** |

## Acceptance Criteria

### Companion Demo
- [ ] Companion device nods when greeted
- [ ] Companion responds empathetically to emotional cues with appropriate physical expression
- [ ] Face display on M5Stack changes with mood
- [ ] User can teach a new skill via natural language
- [ ] Taught skill executes correctly on next trigger
- [ ] Manufacturer constraint blocks a prohibited extension type

### Memory
- [ ] Agent references conversation from a previous session accurately
- [ ] Memory summary is generated at end of session
- [ ] Memory policies are enforced (auto-forget works)
- [ ] User can view and delete stored memories

### Personality
- [ ] Mood changes based on context triggers (time of day, user sentiment)
- [ ] Skills execute with correct action + response combo
- [ ] All personality changes take effect without restart

### Health Agent (Regression)
- [ ] All v0.2 health agent functionality still works
- [ ] Cross-session memory adds value to health advice ("your HR has been trending up this week")

### Demo Quality
- [ ] Full 5-minute demo script runs 3x without errors
- [ ] Companion's physical movements feel natural, not jarring
- [ ] Consumer skill teaching feels magical, not clunky
- [ ] Demo can be run on both desktop and mobile

## Definition of Done

v0.3.0 is done when:
1. Both demo scenarios (health + companion) run 3x successfully
2. A non-team-member can teach the companion a new skill on first try
3. Cross-session memory demonstrably improves agent responses
4. Device abstraction layer works with two different device configurations
5. VC partner meeting rehearsal completed with team playing skeptical investors
6. Code is committed and tagged `v0.3.0`
