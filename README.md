# Mecu — AI Museum Guide Robot

**Mecu** is a mecanum-wheel robot that guides visitors through a museum. It recognizes exhibits through its camera and tells their story out loud, using a **local LLM** — no cloud required.

> Team project developed for the **25h@USV** hackathon (team PatriNet). This repository contains my latest version of the code.  
> Original team repository: [Denis-Lionte/25h-PatriNet](https://github.com/Denis-Lionte/25h-PatriNet)

## How it works
```
Camera on the robot ──► PC server recognizes the exhibit (CLIP embeddings)
                         └─► local LLM (Ollama) writes the story from the museum record
                               └─► robot web page reads it aloud + subtitles + visit log
```

## Features
- **Omnidirectional driving** — 4 mecanum wheels, controlled by a PS2 gamepad or from a phone over Wi-Fi.
- **Exhibit recognition** against a database of ~2,000+ artworks (Romanian museums via Wikidata, The Met, Art Institute of Chicago, plus your own exhibits).
- **Grounded storytelling** — for known exhibits the story is generated only from the museum record (no hallucinations).
- **Voice interaction** — speech recognition and natural text-to-speech, Romanian and English.
- **Extras** — guided tours, quizzes, visitor statistics, obstacle display in AR, QR codes.

## Repository structure
| Folder | Description |
|---|---|
| `Masina_Mecanum/` | Arduino UNO firmware (motor control, PS2, serial commands from ESP32) |
| `ESP32_Wifi_Control/` | ESP32 web server — phone/laptop control page |
| `Ghid_Muzeu/` | PC server in Python: recognition, LLM, voice, web UI |
| `Test_Motoare/` | Simple motor test sketch |

## Tech stack
Arduino (C++) · ESP32 · Python · PyTorch / OpenCLIP · Ollama (Gemma) · faster-whisper · Piper TTS · JavaScript

## Getting started
1. Flash `Masina_Mecanum` to the Arduino UNO and `ESP32_Wifi_Control` to the ESP32 (set your Wi-Fi in the `.ino` file).
2. On the PC, run the scripts in `Ghid_Muzeu/` in order (`1_instalare.bat`, `2_construieste_baza.bat`, `3_porneste_ghid.bat`).
3. Open the robot's page and enter the guide server address.

Full setup guide (Romanian): [Ghid_Muzeu/CITESTE.txt](Ghid_Muzeu/CITESTE.txt)
