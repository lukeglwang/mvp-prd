# PRD: Claw v0.1.0 — "First Pulse"

> **Inherits from:** `prd-core.md`. This document contains only version-specific scope, requirements, and acceptance criteria.

## Release Summary

| Field | Value |
|-------|-------|
| **Version** | 0.1.0 |
| **Codename** | First Pulse |
| **Target date** | Day 2–3 from project start |
| **Demo audience** | Internal team |
| **Demo duration** | 90 seconds |
| **Success criteria** | Live hardware data flows into agent context, agent answers questions about device state in natural language |

## Demo Script (90 seconds)

> This is the exact script someone should be able to perform with v0.1.0. If a feature isn't needed for this script, it's out of scope.

1. **[0:00]** Open Claw client in browser. Show clean chat interface.
2. **[0:10]** Click "Connect Device." M5Stack ESP32 appears in BLE scan. Pair.
3. **[0:20]** Device panel shows live sensor data: temperature, accelerometer, button state.
4. **[0:30]** Type in chat: "What's the current temperature?"
5. **[0:35]** Agent responds with live temperature reading from sensor + contextual note (e.g., "23.4°C — comfortable room temperature").
6. **[0:45]** Shake the M5Stack. Type: "Did you notice anything?"
7. **[0:50]** Agent responds referencing accelerometer spike: "Looks like the device was moved — I saw a sharp acceleration spike."
8. **[1:00]** Type: "Summarize device status."
9. **[1:10]** Agent gives structured summary of all sensor readings.
10. **[1:20]** End. Agent is aware of hardware state in real-time.

## Scope

### In Scope

#### S1: BLE Device Connection
- **What:** Claw client can discover, pair, and maintain connection with M5Stack ESP32 via Web Bluetooth API.
- **Requirements:**
  - BLE scan UI showing available devices
  - One-tap pairing
  - Connection status indicator (connected/disconnected/reconnecting)
  - Auto-reconnect on drop (3 retries, then surface error)
- **Technical notes:** Web Bluetooth API works in Chrome/Edge. Firefox requires flag. Safari unsupported. This is acceptable for internal demo.

#### S2: Sensor Data Ingestion
- **What:** Read sensor data from M5Stack over BLE and make it available to the agent.
- **Sensors (v0.1):**
  - Temperature (built-in or external DHT sensor)
  - Accelerometer (built-in IMU)
  - Button state (M5Stack physical buttons)
- **Requirements:**
  - Sensor data streams at reasonable rates (temp: 1Hz, accel: 10Hz, button: event-driven)
  - Data available as structured JSON in agent context
  - Raw data logged in device panel (scrolling list or minimal viz)
- **Data format to agent:**
  ```json
  {
    "device": "m5stack-core2",
    "timestamp": "2026-03-17T10:23:45Z",
    "sensors": {
      "temperature": { "value": 23.4, "unit": "°C" },
      "accelerometer": { "x": 0.02, "y": -0.01, "z": 9.81, "unit": "m/s²" },
      "buttons": { "A": false, "B": false, "C": false }
    }
  }
  ```

#### S3: Agent with Hardware Context
- **What:** Claude Opus-backed agent receives sensor data as context and can answer questions about device state.
- **Requirements:**
  - Agent receives latest sensor snapshot with each user message
  - Agent receives recent sensor history (last 30 seconds, downsampled) for trend questions
  - Agent system context includes device manifest (what sensors exist, their types/units)
  - Responses reference actual sensor values, not hallucinated data
  - Streaming responses (token-by-token display)
- **Agent behavior:**
  - Knows it's connected to a physical device
  - Can interpret sensor values in human-meaningful terms
  - Can detect notable events (acceleration spikes, temperature changes, button presses)
  - Does NOT control any actuators in this version

#### S4: Claw Client (Minimal)
- **What:** Web client with chat + device panel, built on OpenClaw gateway.
- **Requirements:**
  - Chat panel (left): standard chat UI with streaming responses
  - Device panel (right): connection status, live sensor readings (text/numbers, not graphs yet)
  - Connect/disconnect button
  - Works in Chrome on desktop
  - No auth, no persistence, no configuration — just works on localhost or deployed URL

### Out of Scope
- Personality configuration
- Chat history persistence (conversations lost on refresh)
- Actuator/motor control
- Mobile layout optimization
- Multi-device support
- Any cloud infrastructure
- Sensor data visualization (graphs)
- User accounts / auth
- Agent configuration UI
- Skill/behavior definition

## M5Stack Firmware Requirements

- **Platform:** M5Stack Core2 or M5Stack Basic (ESP32)
- **Firmware scope:**
  - Initialize BLE peripheral with custom service UUID
  - Expose sensor data as BLE characteristics (temperature, accel, buttons)
  - Update sensor characteristics at specified rates
  - Respond to BLE read requests and send notifications on data change
- **Development:** Arduino IDE or PlatformIO. Firmware is a thin data-forwarding layer, no agent logic.
- **BLE Service Design:**
  ```
  Service: CLAW_DEVICE_SERVICE (custom UUID)
  ├── Characteristic: SENSOR_DATA (notify, read)
  │   └── JSON-encoded sensor snapshot
  ├── Characteristic: DEVICE_INFO (read)
  │   └── Device manifest (name, type, sensor list)
  └── Characteristic: COMMAND (write)
      └── Reserved for future actuator commands
  ```

## Engineering Estimates

| Task | Sessions (Claude Code) | Engineers | Calendar |
|------|----------------------|-----------|----------|
| M5Stack BLE firmware | 3–4 sessions | 1 engineer | Day 1 |
| BLE client integration (Web Bluetooth) | 3–4 sessions | 1 engineer | Day 1 |
| Agent harness + hardware context assembly | 4–5 sessions | 1 engineer | Day 1–2 |
| Claw client UI (chat + device panel) | 3–4 sessions | 1 engineer | Day 1–2 |
| Integration + demo prep | 3–4 sessions | 2 engineers | Day 2–3 |
| **Total** | **~18 sessions** | **4 engineers** | **2–3 days** |

## Acceptance Criteria

- [ ] M5Stack pairs with Claw client via BLE in Chrome
- [ ] Temperature reading displays in device panel and is accurate (±1°C vs reference thermometer)
- [ ] Accelerometer data updates in real-time in device panel
- [ ] Agent correctly reports current temperature when asked
- [ ] Agent detects and comments on device movement (accelerometer spike)
- [ ] Agent provides structured device status summary
- [ ] Full demo script can be performed start-to-finish without errors
- [ ] Latency from user message to first agent response token: <3 seconds (excluding LLM latency)

## Technical Risks (v0.1 Specific)

| Risk | Likelihood | Mitigation |
|------|-----------|-----------|
| Web Bluetooth API unreliable | Medium | Test on specific Chrome version early. Have BLE serial fallback (USB) for demo. |
| M5Stack sensor noise | Low | Apply basic smoothing on firmware side. Agent context includes "approximate" qualifier. |
| BLE data rate insufficient for accelerometer | Low | Downsample to 10Hz. Sufficient for "shake detection," not precise motion tracking. |
| OpenClaw gateway integration friction | Medium | Spike on day 1 morning. If blocked, stand up minimal Express server as fallback. |

## Definition of Done

v0.1.0 is done when:
1. The demo script runs successfully 3 times in a row without intervention
2. A team member who didn't build it can run the demo from written instructions
3. Code is committed and tagged `v0.1.0`
