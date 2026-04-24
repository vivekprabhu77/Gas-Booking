# Smart LPG AI Trolley - MVP System

A production-grade real-time LPG monitoring system with AI-based usage prediction, featuring a premium web dashboard and administrative simulation.

## Features
- **Real-time Monitoring**: WebSocket integration for live weight updates.
- **AI Prediction**: Automatically calculates remaining gas and predicted days left based on usage patterns.
- **Premium UI**: 3D-animated gas cylinder, high-fidelity cards, and responsive layout.
- **Dual Pipeline**: Supports both physical ESP32 devices (via MQTT) and admin manual simulation (via REST API).
- **Glassmorphism Design**: Minimalist white/gray/black theme with subtle green accents.

## Tech Stack
- **Frontend**: React.js, Tailwind CSS, Recharts, Framer Motion, Socket.io-client.
- **Backend**: Node.js, Express, MongoDB (Mongoose), MQTT.js, Socket.io.
- **Hardware**: ESP32 (Arduino C++) with MQTT protocol.

## Setup Instructions

### 1. Prerequisites
- Node.js (v16+)
- MongoDB (Running locally or MongoDB Atlas)
- MQTT Broker (Default: HiveMQ public broker)

### 2. Backend Setup
1. Navigate to `/backend`
2. Install dependencies: `npm install`
3. Start: `node server.js`

### 3. Frontend Setup
1. Navigate to `/frontend`
2. Install dependencies: `npm install`
3. Start: `npm run dev`

### 4. ESP32 Setup
1. Open `/esp32/lpg_device.ino`
2. Update WiFi credentials.
3. Upload.
