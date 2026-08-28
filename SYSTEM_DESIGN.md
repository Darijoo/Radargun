# Radargun — System Design & Architecture

> **Status**: Defined. PCB ordered (arriving ~2 weeks). Web app not started yet.
> **Next session**: Start Firebase project + Angular dashboard setup.

---

## Project Vision
A handheld baseball/softball pitch speed radar gun. The user holds the action button while the pitch is thrown, the device captures the peak Doppler speed and displays it on the TM1637 display. In Wi-Fi mode, the reading is uploaded to a Firebase backend for session tracking, player profiles, and performance trends on an Angular dashboard.

---

## Roadmap

| Phase | Description | Status |
|---|---|---|
| **Phase 1** | Hardware — PCB + case | ✅ PCB ordered, case prototyped |
| **Phase 2** | Firmware — ESP32 C++ | 🔲 Not started |
| **Phase 3** | Web Dashboard — Angular + Firebase | 🔲 Not started |
| **Phase 4** | v2 hardware — add BLE, club deployment | 🔲 Future |

---

## Device Behavior (Firmware)

### Measurement Flow
```
User holds ACTION BUTTON while pitcher throws:
  → ESP32 continuously samples HB100 ADC signal
  → Tracks the peak Doppler frequency during hold
  
User releases ACTION BUTTON:
  → Calculates speed from peak frequency:
     v = (f_doppler × λ) / 2
     λ = c / 10.525GHz = 0.02849m
  → Converts to mph (default) or km/h
  → Shows speed on TM1637 display for 3 seconds
  → If in Mode B (Wi-Fi): saves to flash buffer + uploads to Firebase
```

### Mode Switch (SW_Mode / IO10)
| Mode | Behavior |
|---|---|
| **Mode A (default/OFF)** | Offline/free — measures and displays only, no Wi-Fi upload |
| **Mode B (ON)** | Wi-Fi + cloud — readings sync to Firebase Firestore |

> **Note**: Readings captured in Mode A are NOT buffered for later upload. Offline buffering only applies to Mode B when Wi-Fi connection is temporarily lost.

### Offline Buffering (Mode B only)
- If Wi-Fi drops mid-session: readings are saved to ESP32 NVS/SPIFFS flash
- When connection restores: buffered readings automatically sync to Firebase
- Buffer capacity: ~500 readings (more than enough for any session)

### Status LED (Blue, D3)
| State | Pattern |
|---|---|
| Connecting to Wi-Fi | Slow blink (1Hz) |
| Connected + ready | Solid ON |
| Uploading to Firebase | Fast blink (5Hz) |
| Upload failed / offline | Off |
| Mode A (offline mode) | Off |

### Power LED (Red, D2)
- Always on when device is powered

### Battery Indicator
- Long-press ACTION BUTTON → display shows battery % for 2 seconds (e.g., `b 85`)
- Below 20%: battery indicator shown periodically instead of "rdy"

### Boot Sequence
```
Power ON (SW_Power slide)
  → Check Mode switch
  → Mode A: show "rdy" immediately
  → Mode B: connect to Wi-Fi, show slow blink on LED
            → on connect: solid LED, show "rdy"
            → if no connect in 10s: fall back to offline, LED off
```

---

## Data Model

### Speed Reading
```json
{
  "reading_id": "uuid",
  "session_id": "uuid",
  "player_id": "uuid",
  "timestamp": "2026-08-28T15:00:00Z",
  "speed_mph": 69.8,
  "speed_kmh": 112.4
}
```

### Session
```json
{
  "session_id": "uuid",
  "player_id": "uuid",
  "player_name": "Dario",
  "date": "2026-08-28",
  "started_at": "2026-08-28T15:00:00Z",
  "ended_at": "2026-08-28T16:00:00Z",
  "stats": {
    "max_mph": 73.8,
    "avg_mph": 70.2,
    "pitch_count": 24
  }
}
```

### Player Profile
```json
{
  "player_id": "uuid",
  "name": "Dario",
  "created_at": "...",
  "personal_best_mph": 79.0,
  "total_pitches": 312
}
```

---

## System Architecture

```
┌──────────────────────────────────────┐
│           RADARGUN DEVICE            │
│  HB100 → LM358 → ESP32 ADC          │
│  [Hold button] → peak speed capture  │
│  [Release] → display + upload        │
│  Offline buffer: ESP32 flash/NVS     │
└────────────────┬─────────────────────┘
                 │ HTTPS (Firebase REST)
                 ▼
┌──────────────────────────────────────┐
│            FIREBASE                  │
│  Firestore — readings, sessions,     │
│              player profiles         │
│  Firebase Auth — multi-user login    │
│  Firebase Hosting — serves Angular   │
└────────────────┬─────────────────────┘
                 │ Angular Firebase SDK
                 ▼
┌──────────────────────────────────────┐
│         WEB DASHBOARD (Angular)      │
│  Real-time readings via Firestore    │
│  Session management                  │
│  Player profiles + trend charts      │
│  Settings (units, player mgmt)       │
└──────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Device firmware | **C++ / PlatformIO** | Arduino framework, ESP32-S3 target |
| Database + backend | **Firebase Firestore** | No server needed — ESP32 POSTs directly via REST API |
| Frontend | **Angular** | User already has experience |
| Auth | **Firebase Auth** | Public multi-user — users sign up/login |
| Hosting | **Firebase Hosting** | Free tier, `firebase deploy` |

---

## Web Dashboard Pages

### Page 1 — Home / Active Session
- Start new session → select player
- Live pitch feed: each reading appears in real time (Firestore listener)
- Big speed number display (last reading)
- Session stats: current max, average, pitch count
- End session button

### Page 2 — Session History
- List of past sessions grouped by date and player
- Click session → full pitch-by-pitch breakdown
- Export to CSV

### Page 3 — Player Profiles
- Create/manage players
- Per-player: personal best, average per session, total pitches
- Speed trend chart over time (line chart, e.g. Chart.js or ng2-charts)

### Page 4 — Settings
- Default units (mph / km/h) — **default: mph**
- Device Wi-Fi config instructions
- Manage players (add/delete)

---

## Firmware Project Structure (PlatformIO)
```
firmware/
├── platformio.ini          ← ESP32-S3, Arduino framework
├── src/
│   ├── main.cpp            ← boot, mode check, main loop
│   ├── radar.cpp/.h        ← HB100 ADC sampling, FFT/peak detection
│   ├── display.cpp/.h      ← TM1637 driver wrapper
│   ├── wifi_manager.cpp/.h ← Wi-Fi connect, reconnect logic
│   ├── firebase.cpp/.h     ← Firestore REST API calls
│   ├── buffer.cpp/.h       ← Offline flash buffer (NVS)
│   └── battery.cpp/.h      ← ADC battery voltage reading
└── include/
    └── config.h            ← Wi-Fi SSID/pass, Firebase URL, player ID
```

---

## Frontend Project Structure (Angular)
```
frontend/
├── src/app/
│   ├── core/
│   │   ├── firebase.service.ts     ← Firestore CRUD operations
│   │   ├── auth.service.ts         ← Firebase Auth
│   │   └── session.service.ts      ← Session start/stop/get
│   ├── pages/
│   │   ├── home/                   ← Live session page
│   │   ├── history/                ← Session history
│   │   ├── players/                ← Player profiles
│   │   └── settings/               ← Settings
│   └── shared/
│       ├── speed-display/          ← Big speed number component
│       ├── pitch-list/             ← List of readings
│       └── trend-chart/            ← Speed over time chart
└── firebase.json                   ← Hosting config
```

---

## v2 Plans (Future — Club Deployment)
- Add **BLE** to device for direct phone connection without Wi-Fi needed at field
- Build **Ionic app** (Angular-based — same knowledge, works on iOS + Android)
- Multiple devices per club, each linked to a club account
- Coach view: see all players' sessions, compare stats

---

## Open Decisions (Resolved)
| Decision | Choice |
|---|---|
| Units | mph default, adjustable per user in settings |
| Authentication | Public multi-user (Firebase Auth) |
| Session start | Manual from dashboard, linked to selected player |
| Offline buffering | Yes — Mode B buffers to flash, auto-syncs on reconnect |
| Connectivity v1 | Wi-Fi (phone hotspot works at field) |
| Connectivity v2 | Add BLE + Ionic mobile app |
