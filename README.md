# Offline Voice Recognition 🎙️

> ESP32-S3 based offline voice-controlled system with wake word detection and LED control.

## Overview

An offline voice-controlled system developed using the **ESP32-S3**, enabling real-time voice interaction without any internet dependency. The system listens for a wake word (**"Hi ESP"**) and processes spoken commands such as *"turn on the red LED"* to instantly control multiple LEDs connected via a breadboard.

All speech recognition is performed **locally on the device**, ensuring low latency, improved privacy, and reliable performance in offline environments. This project provided hands-on experience in embedded AI, microcontroller programming, and hardware-software integration.

## Features

- 🎤 **Wake Word Detection** — Activates on "Hi ESP" without continuous processing
- 🗣️ **Command Recognition** — Understands natural language LED control commands
- 💡 **Multi-LED Control** — Controls multiple LEDs independently via spoken commands
- 📡 **Fully Offline** — No Wi-Fi or cloud required — all inference runs on-device
- ⚡ **Low Latency** — Immediate response after wake word detection
- 🔒 **Privacy-First** — No audio data ever leaves the device

## Supported Commands

| Voice Command | Action |
|---|---|
| "Hi ESP" | Wake word — activates listening |
| "Turn on the red LED" | Red LED on |
| "Turn off the red LED" | Red LED off |
| "Turn on the green LED" | Green LED on |
| "Turn on all LEDs" | All LEDs on |
| "Turn off all LEDs" | All LEDs off |

## System Architecture

```
Microphone Input
    ↓
Audio Capture (I2S)
    ↓
Pre-processing (FFT / MFCC Features)
    ↓
Wake Word Detection (Edge Impulse / TFLite Micro)
    ↓
Command Recognition Model
    ↓
Command Parser
    ↓
GPIO Control → LED Array
```

## Tech Stack

| Category | Tools |
|---|---|
| Microcontroller | ESP32-S3 |
| Language | C++ / MicroPython |
| Speech Engine | Edge Impulse / TFLite Micro |
| Audio Input | I2S MEMS Microphone |
| Output | GPIO-controlled LEDs |
| Framework | ESP-IDF / Arduino |

## Project Structure

```
Offline-Voice-Recognition/
├── src/
│   ├── main.cpp             # Main application
│   ├── wake_word.cpp        # Wake word detection
│   ├── command_parser.cpp   # Command classification
│   └── led_control.cpp      # GPIO LED driver
├── models/
│   └── voice_model.tflite   # TFLite Micro model
├── include/
│   └── config.h             # Pin definitions + settings
├── platformio.ini
└── README.md
```

## Getting Started

### Hardware Required

- ESP32-S3 Dev Board
- MEMS Microphone (INMP441 or similar)
- 3–5× LEDs + 220Ω resistors
- Breadboard + jumper wires
- USB cable for flashing

### Setup

1. Install PlatformIO or Arduino IDE with ESP32 support
2. Flash the firmware:
```bash
pio run --target upload
```
3. Open serial monitor to see wake word and command detections
4. Say **"Hi ESP"** and then your command

## Results

- ✅ Wake word detection with ~95% accuracy in quiet environments
- ✅ Command recognition works reliably for all trained phrases
- ✅ Full offline operation — zero network dependency
- ✅ Response latency under 500ms from command end to LED action

## Skills Demonstrated

`ESP32` · `Embedded AI` · `Voice Recognition` · `TFLite Micro` · `C++` · `IoT` · `Edge Inference` · `Hardware-Software Integration`
