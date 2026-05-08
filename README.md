# 🎮 Multiplayer Quiz Game — Kahoot Style (Distributed Systems)

A real-time multiplayer quiz game inspired by Kahoot, built using **Node.js**, **Socket.io**, and **Distributed Systems** concepts. Players can join a game room, answer questions simultaneously, and compete on a live leaderboard — all in real time!

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Distributed Systems Concepts](#distributed-systems-concepts)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Play](#how-to-play)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## 📖 About the Project

This project is a **real-time multiplayer quiz game** designed to demonstrate the application of **Distributed Systems** principles in a fun and interactive way. Inspired by the popular platform Kahoot, this game allows multiple players to:

- Join a shared game room using a room code
- Answer timed quiz questions simultaneously
- See live scores and rankings on a leaderboard

The game uses **WebSockets** via **Socket.io** to enable bidirectional, low-latency communication between the server and all connected clients, simulating a distributed environment where multiple nodes (players) interact with a central coordinator (server).

---

## ✨ Features

- 🔴 **Real-time multiplayer** — Multiple players can join and play simultaneously
- 🏠 **Room-based sessions** — Players join via a unique room code
- ⏱️ **Timed questions** — Each question has a countdown timer
- 🏆 **Live leaderboard** — Scores update in real time after every question
- 📡 **WebSocket communication** — Instant, event-driven messaging between server and clients
- 🎨 **Kahoot-inspired UI** — Clean, colorful, and responsive interface
- 🖥️ **Host controls** — The host can start the game and navigate between questions

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Node.js, Express.js |
| **Real-time Communication** | Socket.io (WebSockets) |
| **Frontend** | HTML, CSS, JavaScript |
| **Architecture** | Client-Server (Distributed) |
| **Package Manager** | npm |

---

## 🌐 Distributed Systems Concepts

This project demonstrates several key Distributed Systems concepts:

- **Event-driven architecture** — The server emits and listens to events from multiple clients concurrently
- **Synchronization** — All players receive questions and timers at the same time, ensuring a consistent game state
- **Concurrency** — Multiple clients send answers simultaneously; the server handles them concurrently
- **Broadcast communication** — The server broadcasts game state (questions, scores, leaderboard) to all connected clients in a room
- **Stateful sessions** — The server maintains the state of each game room independently
- **Fault isolation** — Each game room is isolated, so one session's issues don't affect others

---

## 📁 Project Structure

```
Multiplayer-Quiz-Game/
│
├── public/                  # Frontend files served to the client
│   ├── index.html           # Main entry point (landing/join page)
│   ├── game.html            # Game screen for players
│   ├── host.html            # Host control panel
│   ├── style.css            # Styling for the UI
│   └── client.js            # Client-side Socket.io logic
│
├── server.js                # Main server — Express + Socket.io logic
├── package.json             # Project metadata and dependencies
├── package-lock.json        # Locked dependency versions
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v14 or above)
- npm (comes with Node.js)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YuvrajMuley/Multiplayer-Quiz-Game-Kahoot-style-by-using-Distributed-Systems.git
   ```

2. **Navigate to the project folder**
   ```bash
   cd Multiplayer-Quiz-Game-Kahoot-style-by-using-Distributed-Systems
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start the server**
   ```bash
   node server.js
   ```

5. **Open the game in your browser**
   ```
   http://localhost:3000
   ```

---

## 🎮 How to Play

1. **Host** opens the app and creates a new game room
2. A **room code** is generated and shared with players
3. **Players** enter the room code and their name to join
4. Host **starts the game** — questions appear on all screens simultaneously
5. Players select their answer before the **timer runs out**
6. After each question, the **leaderboard** updates with current scores
7. At the end, the **winner** is announced 🎉

---

## 🔮 Future Improvements

- 🔐 User authentication and persistent profiles
- 🗄️ Database integration (MongoDB) to store questions and scores
- 📱 Mobile responsive improvements
- 🌍 Deploy to cloud (Render / Railway / Vercel)
- 🤖 AI-generated questions using an LLM API
- 📊 Post-game analytics and performance breakdown
- 🔊 Sound effects and animations for answers

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Yuvraj Muley**
- GitHub: [@YuvrajMuley](https://github.com/YuvrajMuley)

---

> Built with ❤️ as a Distributed Systems project
