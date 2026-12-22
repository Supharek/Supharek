# Amadeus — Local-First Multi-Platform AI Assistant

**Personal software architecture project · Python (FastAPI), SQLite, WebSocket, Android Companion**

Amadeus is a local-first AI assistant designed to keep user memory and state on the local machine (`SQLite`) while supporting real-time interaction across desktop and Android devices over WebSocket.

## My Role & Development Scope

- **System Concept, Architecture Direction & Testing:** Defined the local-first design, approval/checkpoint workflow, and multi-device requirements; used AI-assisted coding to build the FastAPI backend, web UI, and Android USB companion, while personally testing and validating behavior across PC and mobile.
- **Debugging Delayed Notifications:** Identified and resolved a completion-update delay where background tasks finished before the UI received status updates, improving WebSocket event ordering across desktop and Android clients.

## Hardware Integration Vision *(Planned / Future Work)*

> Note: The hardware control bridge below is a **planned next phase** and is not yet implemented on physical hardware.

My longer-term goal for Amadeus is to connect voice/AI commands to physical embedded hardware—such as controlling relays, lights, and home sensors via ESP32 and MQTT/Blynk IoT—bridging my embedded hardware background with local AI software.

*(Private databases, API keys, and local model weights are intentionally excluded from this repository.)*

[← Back to Profile](https://github.com/Supharek)
