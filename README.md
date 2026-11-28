# AccidentGuard

> **Safety & demo limitations:** AccidentGuard is an experimental student prototype, not a certified crash detector or emergency-response system. Sensor thresholds are heuristic and have not been validated on real crash datasets or devices. Road alerts, route and speed telemetry are simulated; hospital fixtures are demonstration-only and not verified. No emergency services are contacted automatically. Do not rely on this app for safety-critical use; in an emergency contact local services directly.



**Experimental Smartphone-Based Crash Detection, Telemetry HUD & Location-Aware Emergency Alert Prototype**

[![CI](https://github.com/HiiAliasgar/Accident-Guard/actions/workflows/ci.yml/badge.svg)](https://github.com/HiiAliasgar/Accident-Guard/actions/workflows/ci.yml)
[![Deploy](https://github.com/HiiAliasgar/Accident-Guard/actions/workflows/deploy.yml/badge.svg)](https://github.com/HiiAliasgar/Accident-Guard/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-cyan.svg)](./LICENSE)

AccidentGuard is a cross-platform road safety prototype built with **React, TypeScript, Vite, and Capacitor (Android)**. It processes live 3-axis accelerometer and gyroscope telemetry through a multi-stage crash-detection state machine, filters out common false positives (such as phone drops and speed bumps), and prepares a location-aware emergency alert workflow.

> **Important Safety Notice:** AccidentGuard is an experimental student/hackathon prototype—not a certified automotive safety product. It does not automatically contact emergency services, ambulances, or hospitals, and must never be relied upon in a real-world emergency.

**[Live Web Demo](https://hiialiasgar.github.io/Accident-Guard/)** · **[Privacy Policy](./PRIVACY_POLICY.md)**

---

## System Architecture

```mermaid
flowchart TB
    subgraph SENSORS["1. Sensor & Hardware Layer"]
        HW["DeviceMotionEvent API<br/>(Accelerometer + Gyroscope)"]
        SIM["Physics Simulation Engine<br/>(Collision / Rollover / Drop / Bump)"]
        GPS["Geolocation Service<br/>(Capacitor + Browser GPS)"]
        HW_SVC["Hardware Service<br/>(WakeLock, Haptics, Network)"]
    end

    subgraph ENGINE["2. Core Detection & Telemetry Engine"]
        SS["SensorService (~30-60Hz)<br/>Adaptive Sampling & Normalization"]
        CD["CrashDetector State Machine<br/>300-Sample Ring Buffer + StdDev Filter"]
        NAV["NavigationService (5Hz)<br/>Speed, Route & Road Hazard Engine"]
        LOC["LocationService<br/>Haversine Distance + ETA + SMS Payload"]
        AUD["EmergencyAudioService<br/>Web Audio API Siren & Chimes"]
    end

    subgraph UI["3. React Presentation Layer"]
        HUD["CockpitHUD & MapView<br/>(Google Maps JS / Leaflet Fallback)"]
        OSC["SensorGraph (50Hz Canvas)<br/>& GForceMeter"]
        ALT["AlertScreen<br/>(15s Countdown + I'M OK Cancel)"]
        DSP["DispatchScreen<br/>(GPS Preview, SMS Draft, Contacts)"]
        SET["SettingsScreen & EventLogList<br/>(Thresholds, Contacts, API Keys)"]
    end

    HW --> SS
    SIM --> SS
    SS -->|"Normalized SensorDataPoint (g, deg/s)"| CD
    SS --> OSC
    CD -->|"State + IncidentRecord"| ALT
    CD -->|"Audio Cues"| AUD
    CD -->|"Haptics"| HW_SVC
    CD -->|"Async GPS Fetch"| LOC
    GPS --> LOC
    LOC --> DSP
    LOC --> NAV
    NAV --> HUD
    CD --> DSP
    CD --> SET
```

---

## Crash Detection State Machine

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> IMPACT_DETECTED : ||a|| >= 3.5g<br/>(Play impact alert)
    IMPACT_DETECTED --> CONFIRMING : dt >= 0.4s OR ||w|| >= 180 deg/s<br/>(Capture peak G & rotation)
    CONFIRMING --> COUNTDOWN : Elapsed >= 3.0s AND<br/>validSamples >= 5 AND<br/>StdDev <= 0.25g AND<br/>peakGyro >= 180 deg/s
    CONFIRMING --> NORMAL : Motion continues / Sensor dropout<br/>(Log FALSE_ALARM_STILLNESS_FAILED)
    COUNTDOWN --> NORMAL : User taps "I'M OK"<br/>(Stop siren, log FALSE_ALARM_USER_CANCELLED)
    COUNTDOWN --> DISPATCHED : User taps "Prepare Alert Now"<br/>(Stop siren, fetch GPS)
    COUNTDOWN --> ALERT_TRIGGERED : Countdown reaches 0s<br/>(Stop siren, fetch GPS, classify SEVERE_COLLISION / ROLLOVER)
    ALERT_TRIGGERED --> NORMAL : User resets system
    DISPATCHED --> NORMAL : User resets system
```

---

## End-to-End Emergency Data Flow

```mermaid
sequenceDiagram
    participant IMU as SensorService (50Hz)
    participant FSM as CrashDetector
    participant AUD as EmergencyAudio
    participant GPS as LocationService
    participant UI as React App / AlertScreen

    IMU->>FSM: SensorDataPoint (||a|| = 4.8g, ||w|| = 240 deg/s)
    FSM->>AUD: playImpactAlert()
    FSM->>UI: State = IMPACT_DETECTED -> CONFIRMING
    Note over FSM: Evaluates 3.0s post-impact ring buffer<br/>(>= 5 samples, StdDev <= 0.25g)
    FSM->>AUD: startSiren()
    FSM->>UI: State = COUNTDOWN (15s)
    alt User cancels within 15s
        UI->>FSM: cancelAlarmByUser()
        FSM->>AUD: stopSiren() + playCancelChime()
        FSM->>UI: State = NORMAL (FALSE_ALARM_USER_CANCELLED)
    else Countdown expires (or Immediate Trigger)
        FSM->>AUD: stopSiren()
        FSM->>GPS: getCurrentCoordinates()
        GPS-->>FSM: { lat, lng, accuracy } or UNAVAILABLE
        FSM->>UI: State = ALERT_TRIGGERED / DISPATCHED + IncidentRecord
    end
```

---

## Key Features

- **Multi-Stage Crash Detection:** Combines accelerometer magnitude and gyroscope rotation with a post-impact observation window and motion-stability checks. These heuristics aim to reduce false triggers from phone drops, bumps, and ordinary motion; they are experimental, not validated crash classifiers.
- **Impact & Motion Telemetry:** Tracks three-axis acceleration, resultant acceleration (G-force), and rotational velocity to help visualize and inspect motion events.
- **Live Sensor Oscilloscope:** Canvas-based telemetry visualization displays X, Y, Z, and resultant acceleration signals alongside a live G-force indicator.
- **Crash Simulation & Testing:** Includes simulation scenarios for head-on collision, rollover, phone-drop rejection, and speed-bump/pothole events so the detection flow can be exercised without a real incident.
- **Emergency Countdown & Cancellation:** Presents a countdown and an explicit “I'M OK” cancellation option when a suspected incident is detected.
- **Location-Aware Alert Preparation:** Retrieves device location when available and prepares an emergency-message draft with coordinates and location status for the user to review. It does not silently send messages.
- **Navigation HUD & Road-Hazard UI:** Provides a cockpit-style display, speed readout, hazard notifications, and map integration.
- **Map Provider Options:** Supports Google Maps with an optional API key and a Leaflet/OpenStreetMap fallback.
- **Mobile Hardware Integration:** Supports device motion permissions, adaptive sampling, screen wake lock where supported, and haptic feedback through Capacitor.
- **Event & Settings Interface:** Provides event history and settings for detection parameters and alert-related preferences.


## Detection Thresholds & Rationale

| Parameter | Default | Role |
|---|---|---|
| `impactThresholdG` | `3.5g` | Entry trigger from `NORMAL` to `IMPACT_DETECTED` |
| `stillnessDurationSec` | `3.0s` | Post-impact observation window in `CONFIRMING` |
| `stillnessVarianceG` | `0.25g` | Max post-impact standard deviation to classify as stationary (requires ≥ 5 samples) |
| `gyroTumbleThresholdDegPerSec` | `180°/s` | Rotational corroboration during impact window |
| `ROLLOVER_GYRO_THRESHOLD` | `300°/s` | Distinguishes `ROLLOVER` from `SEVERE_COLLISION` |
| `countdownDurationSec` | `15s` | User abort window before `ALERT_TRIGGERED` |

---

## Repository Structure

```text
Accident-Guard/
├── .github/workflows/       # CI (unit tests, web build, Android debug APK) & GitHub Pages deploy
├── android/                 # Capacitor native Android project
├── public/                  # PWA manifest, service worker, icons, privacy policy
├── src/
│   ├── components/          # UI views (CockpitHUD, MapView, SensorGraph, AlertScreen, DispatchScreen, SettingsScreen, ...)
│   ├── services/            # Core logic (crashDetector, sensorService, locationService, navigationService, audioService, hardwareService, googleMapsService)
│   ├── types/               # Shared TypeScript interfaces & state machine types
│   ├── App.tsx              # Application shell, state orchestration & tab routing
│   ├── main.tsx             # Entry point & React ErrorBoundary
│   └── index.css            # Dark-mode automotive HUD design system
├── capacitor.config.ts      # Capacitor configuration
├── package.json             # Dependencies & scripts
├── tsconfig.json            # TypeScript strict configuration
└── vite.config.ts           # Vite bundler & chunk-splitting config
```

---

## Local Development & Testing

### Prerequisites
- Node.js 20+ and npm
- (Optional) Android Studio / JDK 21 for native Android builds

### Commands

```bash
# 1. Install dependencies
npm install

# 2. Run automated unit tests (Vitest)
npm test

# 3. Type-check and build production bundle
npm run build

# 4. Start local development server
npm run dev
```

### Testing Real Phone Sensors
Modern mobile browsers require **HTTPS** for `DeviceMotionEvent` and Geolocation APIs. Push to GitHub with GitHub Pages enabled (`.github/workflows/deploy.yml`), open the HTTPS link on your phone, and tap the **Sim (50Hz)** pill in the top bar to switch to **Hardware** sensors.

---

## Known Limitations

- Thresholds (`3.5g` impact, `180°/s` tumble, `300°/s` rollover, `0.25g` stillness StdDev) are experimental heuristics and have not been validated against NHTSA/SAE crash datasets.
- Hospital entries are demonstration fixtures and not verified trauma centers.
- No backend emergency dispatch integration exists; SMS and call intents require explicit user action.
- Background execution when the browser tab is closed or the OS sleeps is limited by web platform constraints.

## License

MIT — see [LICENSE](./LICENSE).

## Hackathon / Major-Project Presentation

### Problem
A phone-based prototype that explores whether motion signals, post-impact motion checks, a user cancellation window, and location-aware alert preparation can be combined into a road-safety workflow. This project is an engineering prototype, not a validated crash detector.

### What the demo can prove
- A sensor or simulation input can be visualized and passed into a deterministic detection state machine.
- A configurable impact threshold and post-event observation window are implemented.
- Simulated scenarios let judges inspect detection and false-positive rejection paths without unsafe testing.
- Location is permission-based; failed GPS retrieval is represented as unavailable instead of substituting fabricated coordinates.
- An alert preview, editable contact list, and user-reviewed message draft demonstrate the interaction concept.

### What the demo does not prove
No crash-detection accuracy, recall, precision, latency, battery performance, background reliability, road hazard truth, ambulance dispatch, hospital connectivity, or emergency-response outcome has been measured or established. Route speeds, road alerts, route waypoints, and hospital fixtures are simulation/demo content.

### Judge-facing demo flow (3–5 minutes)
1. Open the app and explain the safety disclaimer and demo-only route/hospital data.
2. Show the sensor graph and explain acceleration magnitude and rotation telemetry.
3. Run a benign/drop or bump scenario to demonstrate rejection (if the simulation behaves as expected).
4. Run the collision scenario and explain the staged state transitions and confirmation window.
5. Cancel the countdown to show the user override and incident log.
6. Run the demo again, let the countdown finish, and inspect the alert preview and GPS status (no emergency service is contacted).
7. Explain the validation plan: labeled sensor datasets, device testing, consent, controlled tests, and metrics before making safety claims.

### Engineering roadmap
- [ ] Collect and document a consented, labeled inertial dataset; define train/validation/test separation by participant and device.
- [ ] Benchmark false positives per driving hour, event recall, precision, detection delay, and GPS availability; report confidence intervals.
- [ ] Test across Android devices, orientations, sensor sampling rates, mounting positions, and OS background restrictions.
- [ ] Add an opt-in privacy-preserving incident export with user review, redaction, and retention controls.
- [ ] Replace demo route/hazard/hospital data with trustworthy sources and freshness indicators before presenting them as real.
- [ ] Design a secure, audited backend and opt-in contact workflow; do not connect real dispatch without authorization, verification, and safety review.
- [ ] Add accessibility, battery, offline, permission-denied, and failure-path tests.

### Suggested hackathon pitch
“AccidentGuard is a smartphone-based road-safety prototype that combines inertial telemetry, staged event confirmation, false-positive rejection experiments, and a user-reviewed location alert workflow. Rather than claim that an unvalidated model can detect every crash, we expose the decision process, provide simulation-based testing, and outline measurable validation requirements.”
