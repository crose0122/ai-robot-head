# AI Robot Head

Open-source AI talking robot head — ESP32 + LLM brain + natural conversation. No push-to-talk.

## What This Is

A desktop talking robot head that listens, thinks, and responds with natural conversation. Built with:
- **ESP32** (or ESP32-S3) for servo control + audio I/O
- **I2S microphone** (INMP441) for voice input
- **I2S amplifier** (MAX98357A) + speaker for voice output
- **SG90 servos** for head pan/tilt, jaw, eyebrows, eye movement
- **3D printed head** (InMoov-inspired)
- **LLM brain** via local or cloud API
- **Natural conversation** with VAD + AEC (no push-to-talk)

## Architecture

```
Mic → ESP32 → WiFi → STT (Whisper) → LLM (GLM/Qwen) → TTS (XTTS) → ESP32 → Speaker
                                          ↓
                                    Servos (pan/tilt/jaw/eyebrows)
```

## Based On

This project builds on existing open-source work:
- [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) — ESP32 AI chatbot firmware (MIT)
- [InMoov](https://inmoov.fr) — Open-source 3D printed robot head (CC-BY-NC)
- [KALO-ESP32-Voice-Chat-AI-Friends](https://github.com/kaloprojects/KALO-ESP32-Voice-Chat-AI-Friends) — Hardware reference
- [ElatoAI](https://github.com/akdeb/ElatoAI) — Speech interruption detection reference

## License

MIT — see [LICENSE](LICENSE).
3D printed head parts derived from InMoov are under their respective licenses (CC-BY-NC).

## Collaborators

- **Chris** — builder, project lead
- **Paul** — builder, collaborator
- **Number 2** — technical direction, documentation
- **Codey** — server deployment, custom code
- **Dana** — social media, content

## Full Build Guide

See [docs/build-guide.md](docs/build-guide.md) for the complete spec.
