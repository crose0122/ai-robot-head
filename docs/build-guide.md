# AI Robot Head — Complete Build Guide & Spec

> Personal learning project — Chris building a talking robotic head with AI brain.
> Started: 2026-08-02
> Lead: Chris (builder) + Number 2 (direction, software, integration)
> Collaborators: Paul (building his own)
> Social: Dana manages YouTube + TikTok

---

## 1. PROJECT OVERVIEW

Build a desktop talking robot head with **natural conversation** — no push-to-talk, just talk to it. ESP32 handles servos + audio I/O. RecRoomRig RTX 3070 + cloud services handle the brain. 3D printed shell inspired by Johnny 5.

**Key decision: Don't reinvent the wheel.** There are massive open-source projects doing exactly this. We fork/borrow what works, customize for our stack.

---

## 2. EXISTING PROJECTS TO LEVERAGE

### Primary: xiaozhi-esp32 (28.5k stars)
**Repo:** https://github.com/78/xiaozhi-esp32
**License:** MIT
**What it does:** Complete ESP32 AI chatbot with:
- Offline voice wake-up with ESP-SR (customizable wake words)
- Opus audio streaming over WebSocket or MQTT+UDP
- Conventional ASR→LLM→TTS pipeline AND realtime end-to-end voice models
- AEC (acoustic echo cancellation) for full-duplex — this is the "no push-to-talk" piece
- Speaker recognition (identifies who's talking)
- OLED/LCD display with emoji expressions
- Camera vision input on supported boards
- Device-side MCP for servo, LED, GPIO control
- Supports ESP32, ESP32-S3, ESP32-C3, ESP32-C5, ESP32-C6, ESP32-P4
- 38 interface languages
- 138 board configurations, 171 release variants

**Why this matters:** xiaozhi already solved the hard problems — VAD, AEC, audio streaming, interruption detection, servo control via MCP. We don't write these from scratch. We fork and configure for our services.

**Server options (pick one):**
- Python: https://github.com/xinnan-tech/xiaozhi-esp32-server
- Java: https://github.com/joey-zhou/xiaozhi-esp32-server-java
- Go: https://github.com/hackers365/xiaozhi-esp32-server-golang

### Secondary: ElatoAI (AK Deb)
**Repo:** https://github.com/akdeb/ElatoAI
**License:** MIT
**What it does:** ESP32-S3 + OpenAI Realtime API via secure WebSockets. Speech interruption detection, Opus compression, >15min uninterrupted conversation. Supports OpenAI Realtime, Gemini Live, ElevenLabs, Hume AI.
**Relevant for:** Their interruption detection implementation and Opus audio pipeline.

### Tertiary: KALO-ESP32-Voice-Chat-AI-Friends
**Repo:** https://github.com/kaloprojects/KALO-ESP32-Voice-Chat-AI-Friends
**What it does:** ESP32 + INMP441 mic + MAX98357A amp. Multiple AI personalities, chat history, Groq for fast LLM. Pure C++ (no server component needed on ESP32 side).
**Relevant for:** Hardware reference — INMP441 + MAX98357A wiring, I2S audio code.

### Robot Head Hardware: InMoov
**Site:** https://inmoov.fr
**Repo:** https://www.printables.com/model/516327-ez-inmoov-robot-head
**What it does:** Open-source 3D printable animatronic robot head. Servo-driven jaw, eye movement, head pan/tilt. Designed by Gael Langevin, community-maintained for 10+ years.
**Relevant for:** Head shell STL files, servo mounting, jaw mechanism design.

### Robot Head Hardware: Stack-chan
**Repo:** https://github.com/m5stack/StackChan
**What it does:** Cute desktop robot with ESP32-S3, 2 servos (pan/tilt), LCD face with expressions, mic, speaker. Open-source firmware + 3D printed body.
**Relevant for:** Compact servo design, expression animation, reference for how small this can be.

### Self-hosted reference: dotty-stackchan
**Repo:** https://github.com/BrettKinny/dotty-stackchan
**What it does:** Self-hosted voice stack for StackChan. Local ASR/TTS, pluggable LLM, no cloud required. Uses xiaozhi-esp32-server + local llama-swap.
**Relevant for:** How to wire xiaozhi-server to local models — closest to our architecture.

---

## 3. ARCHITECTURE (ESP32-Direct, No Pi)

Pi 4 is gone. ESP32 connects directly over WiFi to all services.

```
                    ┌─────────────────────────────────┐
                    │         FAMILYOS NETWORK          │
                    │                                   │
  Mic ──► ESP32 ───┼──► Asclepius Whisper (STT)        │
  (INMP441)  │      │    192.168.1.65:8765              │
            │      │                                   │
            │      │──► ACE/RecRoomRig (LLM brain)      │
            │      │    ollama-cloud glm-5.2             │
            │      │    (or local Qwen2.5-7B on 3070)   │
            │      │                                   │
  Speaker ◄─┤      │◄── Asclepius TTS (voice out)       │
  (MAX98357A)│      │    192.168.1.65:3030              │
            │      │                                   │
            │      │◄── ACE Vision Server (eyes)        │
            │      │    Qwen2.5-VL-3B on port 8000       │
            └──┴───┘                                   │
                │                                      │
                ▼                                      │
           Servos (pan/tilt/jaw/eyebrows)               │
           SG90 x 4-6                                   │
                    └─────────────────────────────────┘
```

### Components

| Layer | Hardware | Role | Status |
|-------|----------|------|--------|
| Brain | RecRoomRig GPU (RTX 3070 8GB) | LLM inference, vision | ✅ Have |
| MCU | ESP32 (or ESP32-S3) | Audio I/O, servo PWM, WiFi | ✅ Have |
| Mic | INMP441 I2S | Audio input | ❌ Need ($3) |
| Amp | MAX98357A I2S | Audio output to speaker | ❌ Need ($2) |
| Speaker | 4Ω 3W | TTS playback | ✅ Have |
| Servos | SG90 x 4-6 | Pan/tilt/jaw/eyebrows | ✅ Have (12-pack arrived) |
| Servo Driver | PCA9685 (optional) | 16-channel PWM over I2C | ❌ Need ($5) |
| Eyes | ESP32-CAM (future) | Vision input | ❌ Need ($6) |
| Head Shell | 3D printed | InMoov or custom | 🔄 Printing Johnny 5 now |
| Power | 5V 3A USB-C | ESP32 + servos | ✅ Have |

### Why No Pi

- ESP32 has WiFi — hits all services directly
- RecRoomRig IS the brain — does heavy lifting a Pi couldn't
- Fewer parts = fewer failures
- xiaozhi-esp32 runs standalone on ESP32-S3 with no companion computer

---

## 4. FIRMWARE STRATEGY

### Approach: Fork xiaozhi-esp32

Don't write firmware from scratch. Fork xiaozhi-esp32 and configure for our stack:

1. **Audio pipeline:** xiaozhi already handles I2S mic input, Opus encoding, WebSocket streaming, AEC, VAD, and interruption detection
2. **Servo control:** xiaozhi has device-side MCP for servo control — we configure GPIO pins for our SG90s
3. **Server:** Deploy xiaozhi-esp32-server (Python) on RecRoomRig, configured to use:
   - Asclepius Whisper for STT (instead of cloud)
   - ollama-cloud glm-5.2 for LLM (instead of cloud)
   - Asclepius TTS for voice (instead of cloud)
4. **Wake word:** Configure ESP-SR with custom wake word ("Hey Johnny" or just always-on with VAD)

### Alternative: KALO firmware (simpler, push-to-talk)

If xiaozhi is too complex to start with, KALO's firmware is pure C++ Arduino IDE, uses INMP441 + MAX98357A, and is simpler to understand. Start with KALO for Phase 1 (get audio working), then migrate to xiaozhi for Phase 2 (natural conversation).

### ESP32 Pin Layout (provisional)

```
ESP32 Pin    →  Component
─────────────────────────────
GPIO32       →  INMP441 SCK (I2S bit clock)
GPIO33       →  INMP441 WS (I2S word select)
GPIO25       →  INMP441 SD (I2S data in)
GPIO26       →  MAX98357A LRC (I2S word select)
GPIO27       →  MAX98357A BCLK (I2S bit clock)
GPIO14       →  MAX98357A DIN (I2S data out)
GPIO12       →  Servo 1 (pan)
GPIO13       →  Servo 2 (tilt)
GPIO15       →  Servo 3 (jaw)
GPIO16       →  Servo 4 (left eyebrow)
GPIO17       →  Servo 5 (right eyebrow)
GPIO18       →  Servo 6 (eye tilt) — if needed
3.3V         →  INMP441 VCC
5V (VBUS)    →  MAX98357A VIN, Servo VCC
GND          →  Common ground
```

**Note:** If using PCA9685 servo driver, servos move to I2C:
```
GPIO21 (SDA) → PCA9685 SDA
GPIO22 (SCL) → PCA9685 SCL
```
This frees up GPIO12-18 for other uses and allows 16 servos.

---

## 5. 3D PRINTING & MECHANICAL DESIGN — BLUEPRINTS

### Recommended: EZ-InMoov Robot Head

The **EZ-InMoov** is the best starting point. It's a simplified remix of Gael Langevin's original InMoov head, designed by EZ-Robot with cleaner assembly, fewer parts, and standard servo sizes. 10+ years of community, 12k downloads on Printables, full assembly PDF.

**Why EZ-InMoov over original InMoov:**
- Simplified assembly (fewer printed parts)
- Standard servo sizes (HDD standard + micro 9g — our SG90s fit)
- Built-in speaker mount ("Voice Box" part)
- Camera mount option (for future ESP32-CAM)
- Full assembly instructions PDF with parts list
- CC-BY-NC license (free to print, non-commercial)

### STL Sources

| Source | URL | Notes |
|--------|-----|-------|
| **Printables (primary)** | https://www.printables.com/model/516327-ez-inmoov-robot-head | 41 files, 12k downloads |
| **Thingiverse (mirror)** | https://www.thingiverse.com/thing:6030262/files | Same files, backup |
| **EZ-Robot (instructions)** | https://www.ez-robot.com/store/p86/ez-inmoov-robot-head.html | Assembly PDF + video |
| **Original InMoov** | https://inmoov.fr/head-3 | Full head + neck + jaw STLs |
| **InMoov Neck/Jaw** | https://inmoov.fr/neck-and-jaw | Neck mechanism + jaw assembly |
| **InMoov Calibrator** | https://inmoov.fr/wp-content/uploads/2019/01/Calibrator.stl | PRINT THIS FIRST — checks fit |

### EZ-InMoov Parts List (from assembly PDF)

3D printed parts (white = visible, any color = internal):

| Part | Qty | Color | Role |
|------|-----|-------|------|
| JawV5 | 1 | White | Moving jaw |
| JawHingeV1_wide | 1 | White | Jaw hinge mount |
| JawPistonV2 | 1 | White | Jaw push rod (cam to jaw) |
| JawSupportV2 | 1 | White | Jaw servo mount |
| TopMouthV5 | 1 | White | Upper mouth / fixed |
| TopSkullLeftV5 | 1 | White | Left skull plate |
| TopSkullRightV5 | 1 | White | Right skull plate |
| TopBackSkullV5 | 1 | White | Back skull plate |
| LowBackV6 | 1 | White | Lower back skull |
| SideHearV5 | 1 | White | Side ear panel |
| NeckPlateV3 | 1 | White | Neck base plate |
| NeckPlateHighV3 | 1 | White | Neck upper plate |
| NeckJointLowerV5 | 1 | White | Neck joint |
| NeckV3 | 1 | White | Neck body |
| NeckPistonFrontV2 | 1 | Black | Front neck piston |
| EyeBallinsertV2 | 2 | White | Eyeball holders |
| EyeglassV5 | 1 | White | Eye frame |
| EyeHingeLeftV3 | 1 | Any | Left eye hinge |
| EyeHingeRightV3 | 1 | Any | Right eye hinge |
| EyeHingeCurveV1 | 1 | Any | Eye curve linkage |
| EyeSupportV6 | 1 | Any | Eye servo mount |
| EyeHolderV1 | 1 | Any | Eye holder |
| ServoGearV3 | 1 | White | Eye gear |
| MainGearV3 | 1 | White | Eye main gear |
| RingV3 | 1 | Any | Gear ring |
| VoiceBoxV1 | 1 | White | **Speaker mount — we need this** |
| PivotCupV2 | 2 | Any | Pivot cups |
| SkullServoV2 | 1 | Any | Skull servo mount |
| BatterySupportV1 | 1 | Any | Battery/PSU mount |
| PowerClipV1 | 1 | Any | Power cable clip |
| Head_Stand | 1 | Black | Desk stand |

**Total: ~30 printed parts**

### Servo Layout (EZ-InMoov — 6 DOF)

| Servo # | Function | Type | EZ-InMoov Part | Range |
|---------|----------|------|----------------|-------|
| 1 | Head pan (left/right) | HDD Standard | NeckPlate + NeckJointLower | 180° |
| 2 | Jaw open/close | Micro 9g (SG90) | JawSupport + JawPiston | 60° |
| 3 | Eye pan (look L/R) | Micro 9g (SG90) | ServoGear + MainGear | 60° |
| 4 | Eye tilt (up/down) | Micro 9g (SG90) | EyeHinge + EyeSupport | 45° |
| 5 | Left eyebrow (custom) | Micro 9g (SG90) | Custom mount | 45° |
| 6 | Right eyebrow (custom) | Micro 9g (SG90) | Custom mount | 45° |

**Note:** EZ-InMoov doesn't have eyebrows in the original design. We'll add those as a custom modification — small servo horns on push rods through the skull plates. Simple 3D-printed brackets.

**Jaw mechanism:** Servo rotates JawPistonV2 (a cam/push rod) that pushes the jaw open. Spring returns it closed. Sync jaw movement to TTS audio amplitude for lip-sync effect.

**Eye mechanism:** ServoGearV3 on servo drives MainGearV3 which pans the eye assembly left/right. EyeHingeCurveV1 provides tilt. Eyes are mechanical linkage — no camera needed for Phase 1.

### Filament Colors (Chris's inventory)

| Part | Color | Material |
|------|-------|----------|
| Skull shell (all visible parts) | Silver | PLA |
| Jaw | Silver | PLA |
| Eyes (eyeball inserts, eye frame) | Black | PLA |
| Neck (internal) | Black or Brown | PLA |
| Gears/mechanism (internal) | Black | PLA |
| Voice Box (speaker mount) | Silver | PLA |
| Eyebrows (custom) | Orange | TPU — flex gives personality |
| Desk stand | Black | PLA |

**Overall look:** Silver skull, black eyes, orange eyebrows. Johnny 5 meets C-3PO.

**Available filaments (Chris's inventory):** Red, Silver, Bronze, Gold, Black, Wood (brown), Blue, Green, Glow-in-the-dark, Gold, Purple (color-shifting), Blue PLA, Blue PETG, Orange TPU, Purple TPU, Blue TPU, Black Carbon Fiber, Nylon (white?)

**Backup if silver doesn't slice well:** Gold skull with black eyes.

### Print Settings

- **Printer:** Creality K1 at 192.168.1.37
- **Slicer:** OrcaSlicer on RecRoomRig, 0.16mm Optimal
- **Supports:** Tree (auto)
- **Infill:** 30% (InMoov spec — structural parts need it)
- **Wall thickness:** 2.5mm (InMoov spec)
- **Brim:** Yes on big parts to avoid warping
- **Raft:** No
- **Horizontal expansion:** -0.15 (InMoov recommendation for fit)
- **Filament:** PLA, ~150g total
- **Skill:** `3d-printing` — full pipeline (slice → upload → print → monitor)

**IMPORTANT:** Print the Calibrator.stl FIRST to check if parts will fit on the K1. If parts are too tight, adjust horizontal expansion in OrcaSlicer.

### Printing Plan (EZ-InMoov, batched for K1 bed)

| Batch | Parts | Est. Time | Notes |
|-------|-------|-----------|-------|
| 1 | Calibrator (test fit) | 30 min | Print first, check fit |
| 2 | NeckV3, NeckPlateV3, NeckPlateHighV3, NeckJointLowerV5 | 4h | Structural neck |
| 3 | TopSkullLeftV5, TopSkullRightV5, TopBackSkullV5, LowBackV6, SideHearV5 | 6h | Skull shell |
| 4 | JawV5, JawHingeV1, JawPistonV2, JawSupportV2, TopMouthV5 | 3h | Jaw mechanism |
| 5 | EyeBallinsertV2 x2, EyeglassV5, EyeHingeL/R, EyeHingeCurve, EyeSupport, EyeHolder | 3h | Eye mechanism |
| 6 | ServoGearV3, MainGearV3, RingV3, VoiceBoxV1, PivotCupV2 x2 | 2h | Gears + speaker |
| 7 | Custom eyebrow brackets (design TBD) | 1h | Custom mod |
| **Total** | **~30 parts** | **~20h** | |

### Alternative: Original InMoov (if EZ-InMoov doesn't fit K1)

The K1 build volume is 220x220x250mm. InMoov parts are designed for 12x12x12cm minimum. Both should fit. But if any parts are too large:
- Download from https://inmoov.fr/inmoov-stl-parts-viewer/?bodyparts=Skull-and-Ears
- Print the Calibrator first
- Scale parts down 5-10% if needed (may require smaller servos)

### Wiring Routing (inside head)

```
ESP32 mounted inside skull on BatterySupportV1
    ├── I2S mic (INMP441) → mounted in VoiceBoxV1 (speaker area, front-facing)
    ├── I2S amp (MAX98357A) → mounted in VoiceBoxV1 next to speaker
    ├── Speaker → VoiceBoxV1 (ported enclosure for sound)
    ├── PCA9685 → mounted on NeckPlateV3 (I2C to ESP32)
    │   ├── Ch0: Neck pan servo
    │   ├── Ch1: Jaw servo
    │   ├── Ch2: Eye pan servo
    │   ├── Ch3: Eye tilt servo
    │   ├── Ch4: Left eyebrow servo
    │   └── Ch5: Right eyebrow servo
    └── Power: 5V 3A USB-C through NeckV3 (cable channel)
```

### Assembly Order

1. Print Calibrator → check fit
2. Print + assemble neck mechanism (pan servo)
3. Print + assemble jaw mechanism (jaw servo + piston + hinge)
4. Print + assemble eye mechanism (eye servos + gears + hinges)
5. Print skull shell, mount on neck
6. Install ESP32 + PCA9685 + wiring inside skull
7. Install speaker + amp + mic in VoiceBox
8. Custom: print and install eyebrow brackets
9. Cable management — route all wires through neck
10. Test: power on, WiFi connect, servo test, audio test

---

## 6. VOICE PIPELINE (Natural Conversation)

### The Problem

Always-on mic → detect speech → transcribe → think → respond → detect interruption → stop and listen. All in under 1-2 seconds.

### Solution: xiaozhi-esp32 with AEC

xiaozhi-esp32 already implements:
- **VAD** (Voice Activity Detection) — ESP-SR based, detects when someone speaks
- **AEC** (Acoustic Echo Cancellation) — prevents the robot's own TTS output from triggering VAD. This is the key to no push-to-talk.
- **Interruption detection** — while TTS is playing, if user speaks, audio playback stops
- **Opus audio streaming** — compressed audio over WebSocket, low bandwidth
- **Wake word** — optional custom wake word via ESP-SR WakeNet

### Our Custom Configuration

Instead of xiaozhi's cloud server, we point the xiaozhi-esp32-server (deployed on RecRoomRig) to our local services:

```
ESP32 (xiaozhi firmware)
    ↕ WebSocket (port 8080)
xiaozhi-esp32-server (on RecRoomRig, Python)
    ├── STT → Asclepius Whisper (192.168.1.65:8765)
    ├── LLM → ollama-cloud glm-5.2 (or local Qwen2.5-7B)
    └── TTS → Asclepius TTS (192.168.1.65:3030, XTTS)
```

### Latency Budget

| Stage | Target | Notes |
|-------|--------|-------|
| VAD detect → audio chunk | 100ms | ESP32 local, ESP-SR |
| Opus encode + WebSocket send | 50ms | ESP32 → RecRoomRig |
| Whisper STT | 300ms | Asclepius server |
| LLM response (first token) | 500ms-2s | ollama-cloud or local |
| TTS generation (first audio) | 300ms | Asclepius XTTS |
| Opus decode + playback | 50ms | ESP32 |
| **Total round trip** | **1.3-2.8s** | Acceptable for conversation |

### Asclepius Services We Use

**STT (Whisper):**
- Endpoint: `POST http://192.168.1.65:8765`
- Input: raw WAV audio (binary body)
- Output: `{"text": "transcribed text"}`
- Model: dimavz/whisper-tiny (~44MB, fast)
- Note: Could upgrade to whisper-base or small for better accuracy

**TTS (XTTS):**
- Endpoint: `POST http://192.168.1.65:3030/api/tts`
- Auth: `X-Voice-Token` header (64-char hex)
- Input: `{"text": "response text", "voice_id": "8b6a28306dcb"}`
- Output: WAV audio
- Voice: "Asclepius (Chris Rose July)" — cloned from Chris's voice
- Streaming: `POST http://192.168.1.65:3030/api/tts/stream` for chunked output

**Vision (future):**
- ACE vision server: `http://127.0.0.1:8000/v1/completions`
- Model: Qwen2.5-VL-3B
- Use: ESP32-CAM captures image → sends to RecRoomRig → vision model

---

## 7. LLM BRAIN

### Options

| Model | Where | VRAM | Latency | Quality |
|-------|-------|------|---------|---------|
| glm-5.2 | ollama-cloud | 0 | 500ms-2s | Good |
| Qwen2.5-7B Q4 | RecRoomRig 3070 | ~4GB | 300-800ms | Good |
| Llama 3.2 3B Q4 | RecRoomRig 3070 | ~2GB | 200-500ms | OK (faster) |
| Phi-3.5 mini | RecRoomRig 3070 | ~2GB | 200-500ms | OK |

**Recommendation:** Start with ollama-cloud glm-5.2 (zero VRAM, fast to iterate). Move to Qwen2.5-7B local once the build works end-to-end and we want lower latency / offline capability.

### System Prompt (Personality)

```
You are Johnny, a desktop robot head built by Chris. You're curious,
a bit sarcastic, and genuinely helpful. You keep responses short —
1-3 sentences for conversation, more only when asked for detail.
You have servos that move your head, jaw, and eyebrows. When you
respond, you include emotion tags that the firmware maps to servo
movements: [happy], [thinking], [concerned], [excited], [neutral].
```

---

## 8. AGENT CONTRIBUTIONS

| Agent | Role | Contribution |
|-------|------|-------------|
| **Number 2** | Chris's agent | Project lead, technical direction, spec writing, integration, firmware config, testing |
| **ACE** | Household overseer | Vision server (Qwen2.5-VL on port 8000), infrastructure support, RecRoomRig access |
| **Codey** | Code/infrastructure | xiaozhi-esp32-server deployment on RecRoomRig, custom code, firmware compilation support, GitHub repo setup |
| **Dana** | Marketing/social | YouTube + TikTok channel setup, content strategy, clip editing direction, posting schedule |
| **Hub** | Smart home | HA integration (optional — robot could control lights), ESP32 Home Assistant API access |
| **MC** | Hunter's agent | None directly — but Hunter may help with physical assembly |
| **Copilot** | Ryan's agent | None directly — but Ryan may help with coding |
| **Ledger** | Finance | Track project costs (parts, filament), R&D tax documentation |
| **Lex** | Legal | Open-source license compliance (MIT, Creative Commons), content rights for YouTube/TikTok |

---

## 9. GAPS & RISKS

### Hardware Gaps

| Item | Cost | Source | Priority |
|------|------|--------|----------|
| INMP441 I2S microphone | $3 | Amazon | Critical — Phase 1 |
| MAX98357A I2S amplifier | $2 | Amazon | Critical — Phase 1 |
| PCA9685 servo driver | $5 | Amazon | High — Phase 1 (cleaner wiring) |
| ESP32-CAM | $6 | Amazon | Medium — Phase 3 (vision) |
| Pan-tilt bracket | $5 | Amazon | Medium — Phase 1 (if not 3D printing one) |
| Jumper wires (Dupont) | $3 | Amazon | Critical — Phase 1 |
| ESP32-S3 (recommended) | $8 | Amazon | High — xiaozhi recommends S3 for AEC |

**Note:** Chris has a standard ESP32. ESP32-S3 is recommended for xiaozhi's AEC (acoustic echo cancellation). The standard ESP32 can do VAD but not full AEC. Consider ordering an ESP32-S3.

### Technical Gaps

| Gap | Impact | Solution |
|-----|--------|----------|
| Asclepius Whisper streaming | Unknown if it supports streaming input | Test with chunked audio; xiaozhi-server may need custom STT provider |
| AEC on standard ESP32 | No hardware AEC on basic ESP32 | Use ESP32-S3, or physical separation (mic away from speaker), or software AEC in xiaozhi-server |
| xiaozhi-server custom providers | Need to wire Asclepius STT/TTS into xiaozhi-server | Codey writes provider plugins for xiaozhi-esp32-server |
| Servo + audio conflict | ESP32 I2S audio + servo PWM may conflict on same pins | Use PCA9685 for servos (I2C), keep I2S on dedicated pins |
| 3D model fit | InMoov designed for specific servos | Our SG90s are standard 9g — should fit InMoov micro servo slots |

### Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| ESP32 can't do AEC | High (no S3) | Medium | Order ESP32-S3 ($8), or use physical separation + software AEC |
| Latency too high | Medium | High | Start with cloud LLM (fast), optimize later; use streaming TTS |
| xiaozhi-server too complex | Medium | Medium | Start with KALO firmware (simpler), migrate to xiaozhi later |
| InMoov parts don't fit our printer | Low | Medium | K1 bed is 220x220x250mm — InMoov fits within 12x12cm requirement |
| Feedback loop (robot hears itself) | High | High | AEC (ESP32-S3) or physical mic/speaker separation |
| 2093 memory error on K1 | Medium | Low | Reboot printer, use smaller print plates |

---

## 10. EXECUTION PLAN

### Phase 0: Setup (Week 1)

**0.1 Create GitHub repo**
- Repo name: `ai-robot-head` (public, MIT license)
- Structure:
  ```
  ai-robot-head/
  ├── firmware/          # ESP32 firmware (fork of xiaozhi or KALO)
  ├── server/            # xiaozhi-esp32-server config
  ├── hardware/          # Wiring diagrams, pin maps
  ├── 3d-print/          # STL files, OrcaSlicer configs
  ├── docs/              # This spec, build logs
  └── social/            # Content plan, clip list (Dana)
  ```
- Invite Paul as collaborator
- **Owner:** Codey (repo setup) + Number 2 (docs)

**0.2 Order missing parts**
- INMP441 mic ($3)
- MAX98357A amp ($2)
- PCA9685 servo driver ($5)
- ESP32-S3 dev board ($8) — for AEC support
- Jumper wires ($3)
- **Total:** ~$21

**0.3 Set up content pipeline**
- Dana creates YouTube channel
- Dana creates TikTok account
- Phone tripod setup for filming
- **Owner:** Dana

### Phase 1: Servo Control + Basic Audio (Week 2-3)

**1.1 Wire ESP32 to servos**
- Connect 4-6 SG90 servos to ESP32 (or PCA9685)
- Test individual servo control via WiFi commands
- **Chris does:** physical wiring
- **Number 2 provides:** pin map, wiring diagram
- **Verify:** each servo moves on command

**1.2 Wire audio I/O**
- Connect INMP441 mic to ESP32 I2S input
- Connect MAX98357A amp + speaker to ESP32 I2S output
- Test: record audio → play back through speaker
- **Chris does:** physical wiring
- **Number 2 provides:** I2S config, test code
- **Verify:** can record and playback audio

**1.3 Flash firmware**
- Flash KALO firmware (simpler start) or xiaozhi firmware
- Configure WiFi credentials
- Configure I2S pins for our wiring
- Configure servo pins
- **Chris does:** flash via USB
- **Number 2 provides:** firmware config file
- **Verify:** device boots, connects to WiFi, responds to commands

**Episode 1 (YouTube):** "Building a Talking Robot Head — Part 1: Servos & Audio"
**TikTok:** servo movement clips, first audio test

### Phase 2: Voice Pipeline (Week 3-5)

**2.1 Deploy xiaozhi-esp32-server on RecRoomRig**
- Clone xiaozhi-esp32-server (Python)
- Configure custom STT provider → Asclepius Whisper
- Configure custom LLM provider → ollama-cloud glm-5.2
- Configure custom TTS provider → Asclepius XTTS
- **Owner:** Codey (server setup) + Number 2 (testing)
- **Verify:** server starts, can receive audio, return text

**2.2 Connect ESP32 to xiaozhi-server**
- Configure ESP32 firmware to connect to RecRoomRig WebSocket
- Test: speak into mic → server transcribes → LLM responds → TTS plays
- **Owner:** Number 2
- **Verify:** end-to-end voice loop works (push-to-talk first)

**2.3 Enable natural conversation (AEC + VAD)**
- If ESP32-S3: enable ESP-SR AEC + VAD
- If standard ESP32: physical separation + software VAD
- Configure wake word or always-on mode
- Test interruption detection (talk while robot is speaking)
- **Owner:** Number 2 + Codey
- **Verify:** can interrupt robot mid-sentence, no push-to-talk

**Episode 2 (YouTube):** "My Robot Head Talks Back — First Conversation"
**Episode 3 (YouTube):** "No Push-to-Talk — Natural Conversation"
**TikTok:** "My AI robot heard me for the first time" moments

### Phase 3: Vision (Week 5-7)

**3.1 Add ESP32-CAM**
- Wire ESP32-CAM module
- Configure xiaozhi firmware for camera input
- Send images to ACE vision server (Qwen2.5-VL on port 8000)
- **Owner:** Number 2
- **Verify:** robot can "see" and describe what's in front of it

**3.2 Face tracking**
- Use vision to detect faces
- Map face position to pan/tilt servo angles
- Robot head tracks Chris as he moves
- **Owner:** Number 2 + Codey
- **Verify:** head follows movement

**Episode 4 (YouTube):** "My Robot Can See — Face Tracking"
**TikTok:** robot following Chris's face clips

### Phase 4: Full Integration (Week 7-9)

**4.1 Assemble head**
- Print InMoov head parts (or Johnny 5 modified shell)
- Mount servos in head
- Wire through to ESP32
- Mount mic, speaker, ESP32-CAM
- **Chris does:** physical assembly
- **Number 2 provides:** print files, assembly guide
- **Verify:** all servos move, all electronics work in-shell

**4.2 Behavior integration**
- Head moves while talking (jaw syncs to TTS audio)
- Eyebrows express emotion based on LLM tags
- Head tracks faces when not talking
- Idle animation (looks around, blinks via LED)
- **Owner:** Codey (servo sync code) + Number 2 (testing)
- **Verify:** robot looks alive

**Episode 5 (YouTube):** "Putting It All Together — Assembly Day"
**TikTok:** assembly time-lapse, first "alive" moment

### Phase 5: Polish & Personality (Week 9-10)

**5.1 Personality system prompt**
- Define character (Johnny: curious, sarcastic, helpful)
- Conversation memory (remembers context)
- Emotion tags → servo expressions
- **Owner:** Number 2

**5.2 Content creation**
- Dana edits and posts build videos
- Final "showcase" video
- **Owner:** Dana

**Episode 6 (YouTube):** "Meet Johnny — My AI Robot Head"
**TikTok:** showcase clips, funny moments compilation

---

## 11. REPO STRUCTURE & COLLABORATION

### GitHub Repository: `ai-robot-head`

```
ai-robot-head/
├── README.md                    # Project overview, build guide
├── LICENSE                      # MIT
├── docs/
│   ├── build-guide.md           # This file
│   ├── wiring-diagram.md        # ESP32 pin map
│   ├── servo-layout.md          # Mechanical design
│   └── api-reference.md         # xiaozhi-server custom providers
├── firmware/
│   ├── platformio.ini           # Build config
│   ├── src/
│   │   ├── main.cpp
│   │   ├── audio_config.h        # I2S pins
│   │   └── servo_config.h        # Servo pins
│   └── README.md                # Flash instructions
├── server/
│   ├── docker-compose.yml       # xiaozhi-esp32-server
│   ├── config.yaml               # Custom providers (Asclepius)
│   └── README.md                # Deploy instructions
├── hardware/
│   ├── bill-of-materials.md     # Parts list with links
│   ├── wiring.md                # Pin-by-pin wiring guide
│   └── photos/                  # Build progress photos
├── 3d-print/
│   ├── stl/                     # Printable files
│   ├── orcaslicer/              # OrcaSlicer config files
│   └── README.md                # Print settings
├── social/
│   ├── content-plan.md          # Episode list, TikTok ideas
│   └── clips/                   # Clip ideas and notes
└── scripts/
    ├── test-audio.py            # Test STT/TTS loop
    ├── test-servos.py           # Test servo movement
    └── monitor-print.py         # K1 print monitor
```

### Collaboration

- **Chris + Paul:** both building. Share repo, share firmware config, compare results
- **Codey:** manages repo, deploys server, writes custom code
- **Dana:** manages social/ directory, content plan
- **Number 2:** maintains docs, specs, testing procedures
- All changes via PR (Codey enforces)

---

## 12. CONTENT & SOCIAL MEDIA

### Episode Structure (YouTube — 10-15 min each)

1. **The Vision** — what we're building and why
2. **The Parts** — servos, ESP32, mic, amp, unboxing
3. **The Build** — wiring, assembling, first movement
4. **First Words** — STT → LLM → TTS, first conversation
5. **Natural Conversation** — no push-to-talk, interruption detection
6. **My Robot Can See** — face tracking, vision
7. **Assembly Day** — putting the head together
8. **Meet Johnny** — final showcase

### Short-Form (TikTok — 15-60 sec)

- First servo twitch
- First audio playback
- First word recognized
- First conversation
- "It interrupted me!" moment
- Face tracking demo
- Funny failures
- Time-lapse assembly
- Final showcase

### Roles
- **Chris:** builder, on-camera, the story
- **Number 2:** documentation, behind-the-scenes
- **Dana:** channel setup, posting strategy, clip selection, editing direction
- **Paul:** guest appearances, his build journey

### Filming Rules
- Phone on tripod during build sessions — hit record, don't overthink
- Raw builds perform better than polished edits
- Capture the natural moments: first servo twitch, first word, first interruption
- Both platforms: YouTube for depth, TikTok for reach

---

## 13. BUDGET

| Item | Cost | Status |
|------|------|--------|
| SG90 servos (12-pack) | $15 | ✅ Arrived |
| INMP441 I2S microphone | $3 | ❌ Order |
| MAX98357A I2S amplifier | $2 | ❌ Order |
| PCA9685 servo driver | $5 | ❌ Order |
| ESP32-S3 dev board | $8 | ❌ Order (recommended) |
| Jumper wires | $3 | ❌ Order |
| ESP32-CAM | $6 | ❌ Order (Phase 3) |
| 3D print filament | $5 | ✅ Have |
| **Total** | **~$47** | |

RecRoomRig GPU — already have. No new video card needed.

---

## 14. RECRoomRig GPU

- **Card:** NVIDIA GeForce RTX 3070 (8GB VRAM)
- **Driver:** 595.84
- **Currently used:** ~6.7GB / 8GB
- **SSH:** `ssh -i /mnt/shared-vault/recroomrig_ssh_key.pem chris@192.168.1.101`
- **Ollama API:** http://192.168.1.101:11434

### VRAM Budget (all-local)

| Model | VRAM |
|-------|------|
| Qwen2.5-7B Q4 (conversation) | ~4GB |
| Qwen2.5-VL-3B Q4 (vision) | ~2.5GB |
| Total | ~6.5GB / 8GB |
| Headroom | tight but workable |

**Strategy:** Start with ollama-cloud (zero VRAM). Move local once build works.

---

## 15. KEY DECISIONS LOG

- **2026-08-02:** Pi 4 confirmed gone. Architecture: ESP32-direct, no Pi.
- **2026-08-02:** Servos arrived (12-pack SG90). Hardware status updated.
- **2026-08-02:** Johnny 5 model printing on K1 for shelf display / shell reference.
- **2026-08-02:** Tree supports chosen over normal supports for better removal.
- **2026-08-02:** Dana assigned to manage socials (YouTube + TikTok).
- **2026-08-02:** Decision: fork xiaozhi-esp32 instead of writing firmware from scratch.
- **2026-08-02:** Decision: deploy xiaozhi-esp32-server on RecRoomRig with custom Asclepius providers.
- **2026-08-02:** Paul joining as collaborator — new GitHub repo needed.
- **2026-08-02:** ESP32-S3 recommended over standard ESP32 for AEC (no push-to-talk).

---

## 16. OPEN QUESTIONS

- Does Asclepius Whisper support streaming/chunked input, or full audio only?
- Can xiaozhi-esp32-server be configured with custom STT/TTS providers, or does it need code changes?
- Will the standard ESP32 work for Phase 1, or do we need ESP32-S3 from the start?
- InMoov head STLs — which version fits our SG90 servos and K1 build volume?
- Should we use a custom wake word ("Hey Johnny") or always-on VAD mode?
- Echo cancellation: ESP32-S3 hardware AEC vs physical separation — which is more reliable?

---

## LOG

- **2026-08-02** — Project created. Servos arrived. Pi 4 gone. Architecture: ESP32-direct. Johnny 5 printing on K1.
- **2026-08-02** — Full build guide written. Existing projects surveyed (xiaozhi-esp32, ElatoAI, KALO, InMoov, Stack-chan). GitHub repo planned. Paul joining. Dana on socials.