# 📡 Sound Controller Device Wiki

## 📝 Overview

This device acts as a sound controller that connects via **Wi-Fi** and receives commands to play audio. It receives instructions from a backend server via **WebSocket (TCP)** and also receive other sound command from other devices using **UDP**.

### ✅ Input
- **Wi-Fi**

### 🔊 Output
- **Sound**

---

## 🎯 Main Responsibilities

The device serves as a controller with the following primary tasks:

1. **Receive commands from the backend via WebSocket (over TCP)**
2. **Receive commands from peer devices via UDP**
3. **Play audio files based on received commands**

---

## 📦 Command Format

The controller expects commands in the following JSON format:

```json
{
  "action": "play",
  "file": "https://backend.dev/sound.mp3"
}