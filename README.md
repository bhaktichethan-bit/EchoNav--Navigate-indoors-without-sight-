# EchoNav
### AI-powered indoor navigation for the visually impaired

> Navigate indoors without sight. No GPS. No beacons. No barriers.

Built at **Mega Hackathon 2026**.

---

## The Problem

Visually impaired individuals face significant challenges navigating unfamiliar indoor spaces like hospitals, malls, universities, and airports. GPS doesn't work indoors, and most existing solutions require expensive infrastructure like Bluetooth beacons or QR codes that buildings don't have.

**285 million people** worldwide are visually impaired. EchoNav gives them independence.

---

## What is EchoNav?

EchoNav is an AI-powered smartphone application that combines computer vision, SLAM mapping, and a voice assistant to guide visually impaired users through any indoor environment — using only their phone camera.

---

## How it Works

```
Camera Input
     ↓
Object Detection  (YOLOv8 — doors, chairs, stairs, people)
     ↓
SLAM Mapping      (builds & tracks indoor map in real time)
     ↓
Navigation Engine (A* pathfinding)
     ↓
AI Assistant      (LLM reasoning + context)
     ↓
Voice Guidance    (hands-free spoken instructions)
```

### Two modes

**Exploration mode** — new building, no map exists
- AI and object detection guide the user safely
- SLAM builds and saves the indoor map as they walk
- Map stored locally for future use

**Navigation mode** — returning to a known building
- Saved map loaded instantly
- Camera matches landmarks to determine position
- Step-by-step voice instructions to destination

---

## Features

- **Voice interaction** — "Where am I?", "Take me to Room 203", "Find the exit"
- **Real-time obstacle alerts** — "Chair ahead, move slightly left"
- **SLAM auto-mapping** — no infrastructure required, buildings mapped automatically
- **Floor plan upload** — upload a PDF/image map to skip exploration phase
- **OCR sign reading** — camera reads room numbers and department signs aloud
- **Works offline** — detection, mapping, and navigation all run on-device

---

## Tech Stack

| Layer | Technology |
|---|---|
| Object Detection | YOLOv8, OpenCV |
| Indoor Mapping | SLAM, ARCore, ARKit |
| AI Assistant | Gemini API / Local LLM (Phi-3) |
| Voice Interface | Speech-to-Text, Text-to-Speech |
| Development | Python, Android SDK, iOS SDK |

---

## Project Structure

```
echonav/
├── index.html          # Landing page / website
├── README.md
├── /app
│   ├── /detection      # YOLOv8 object detection module
│   ├── /slam           # SLAM mapping and localization
│   ├── /navigation     # Pathfinding and route engine
│   ├── /ai             # LLM assistant and prompt logic
│   └── /voice          # Speech-to-text and TTS
└── /assets             # Images, diagrams, demo files
```

---

## Team

| Name | Role |
|---|---|
| Chinmay S | AI + System Architecture |
| Bhakti Chethan | SLAM + Indoor Mapping |
| Siddharth H A | Object Detection + Computer Vision |
| Ayush Prashanth | App Integration + Voice UI |

---

## Motivation

> "Most indoor navigation solutions require buildings to install special hardware. We wanted to build something that works everywhere, for everyone, with nothing but a smartphone."

EchoNav is infrastructure-free by design. Any building becomes navigable the moment one user walks through it with the app.

---

## Future Improvements

- Smart glasses integration
- Collaborative crowd-sourced mapping
- Real-time crowd density detection
- Haptic feedback wearable support
- Integration with building information systems

---

*Built with purpose at Mega Hackathon 2026.*
