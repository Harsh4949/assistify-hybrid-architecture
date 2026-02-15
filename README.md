# Assistify – Hybrid Offline & Real-Time Remote Control System

Assistify is a distributed remote device control system designed to operate both offline (via SMS) and online (via WebSocket-based dashboard).

The architecture combines Android background services, middleware relay server, and backend processing to enable secure, reliable command execution even under aggressive OEM background restrictions.

---

# 🏗 System Architecture

The ecosystem consists of:

## 🔹 1. Assistify Core Control App (Private Repository)
Main Android control application (not public due to security considerations).

Responsibilities:
- Execute remote commands
- GPS retrieval
- Battery monitoring
- SIM change alerts
- Secure command handling
- Offline command execution

---

## 🔹 2. Assistify Relay App (Android – Public)
Relays incoming SMS messages to backend server.

Repository:
https://github.com/Harsh4949/AssistifyRelayApp

Key Features:
- Static BroadcastReceiver for SMS capture
- ForegroundService for immediate delivery
- WorkManager retry mechanism
- Local transaction persistence
- ExecutorService-based background processing
- Optional Device Admin support
- FCM device registration

---

## 🔹 3. Assistify Backend (Node.js)
Middleware server handling:

- Incoming SMS relay
- Session management
- Device authentication
- WebSocket synchronization
- MongoDB storage

Repository:
https://github.com/Harsh4949/assistify-backend

---

# ⚙️ Core Technical Concepts

- Offline-first system design
- SMS-based command execution
- Foreground service reliability handling
- WorkManager retry fallback
- Local buffering & transaction persistence
- WebSocket real-time dashboard sync
- Distributed session control
- Background execution resilience (OEM kill mitigation)

---

# 🔄 Command Flow

1. Remote command triggered from dashboard
2. Command routed through backend
3. SMS or socket channel used depending on connectivity
4. Android device processes command
5. Result synchronized back to server

Fallback handling:
- If network unavailable → SMS mode
- If delivery fails → queued retry via WorkManager
- Local backup maintained in device storage

---

# 🛠 Tech Stack

Android:
- Java
- BroadcastReceiver
- ForegroundService
- WorkManager
- ExecutorService
- FCM

Backend:
- Node.js
- Express
- MongoDB
- WebSocket

Architecture:
- Offline-first distributed system
- Background service optimization
- Queue-based retry logic

---

# 👨‍💻 Role

- Concept & ecosystem architecture design
- Backend development
- Android relay system design
- Distributed communication strategy
- Reliability & background execution optimization

---

# 📌 Current Status

Actively used for internal testing and controlled deployment.
Encryption layer (AES-based secure command handling) in progress.

---

# 📬 Author

Harshvardhan Patil
