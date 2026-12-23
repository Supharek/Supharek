# Amadeus — Cross-Platform AI Assistant (PC & Android)

**Personal software architecture project · Gemini API, Python (FastAPI), SQLite, WebSocket, Android (Capacitor APK)**

Amadeus is a personal AI assistant running across Windows PC and Android. It connects to **Gemini API** (with optional local Ollama fallback) for AI responses while storing user memory and application state on the local machine (`SQLite` on PC / `Dexie` on Android) and synchronizing updates over WebSocket.

## My Role & Development Scope

- **System Concept, Architecture Direction & Testing:** Defined the cross-platform requirements, approval/checkpoint workflow, and PC-to-Android bridge; used AI-assisted coding to build the FastAPI backend, web UI, and Android APK, while personally testing and validating behavior across both desktop and mobile devices.
- **Debugging Delayed Notifications:** Identified and resolved a completion-update delay where background tasks finished before the UI reported completion, fixing WebSocket event ordering and re-testing across PC and Android.

## Hardware Integration Vision *(Planned / Future Work)*

> Note: The hardware control bridge below is a **planned next phase** and is not yet implemented on physical hardware.

My longer-term goal for Amadeus is to connect voice/AI commands to physical embedded hardware—such as controlling relays, lights, and home sensors via ESP32 and MQTT/Blynk IoT—bridging my embedded hardware background with AI applications.

*(Private databases, API keys, and local model weights are intentionally excluded from this repository.)*

[← Back to Profile](https://github.com/Supharek)
