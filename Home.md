# Welcome to Uncharted Lands Server Wiki

This wiki contains documentation for the **Uncharted Lands** real-time multiplayer game server.

---

## 📚 Documentation Pages

### Server Development

- **[[Server Architecture]]** - Server design, components, and infrastructure
- **[[WebSocket API]]** - Complete API reference for client-server communication
- **[[Game Loop]]** - Server-side game tick system _(coming soon)_
- **[[State Management]]** - Managing game state and synchronization _(coming soon)_

### Game Systems

- **[[Multiplayer System]]** - Player synchronization and networking _(coming soon)_
- **[[Resource Processing]]** - Server-side resource calculations _(coming soon)_
- **[[Combat System]]** - Server-authoritative combat mechanics _(coming soon)_
- **[[Anti-Cheat]]** - Server-side validation and security _(coming soon)_

### Deployment

- **[[Server Deployment]]** - Production deployment guide _(coming soon)_
- **[[Scaling Strategy]]** - Horizontal scaling and load balancing _(coming soon)_
- **[[Monitoring]]** - Server health and performance monitoring _(coming soon)_

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- npm or pnpm
- Access to shared PostgreSQL database

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/KungRaseri/uncharted-lands.git
cd uncharted-lands/server

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your configuration

# Start development server
npm run dev
```

### Testing Connection

```bash
# Server runs on port 3001 by default
# Test WebSocket connection
node test-client.js
```

---

## 🎮 Server Overview

The Uncharted Lands server is a **real-time multiplayer game server** that handles:

- **WebSocket Communication** - Bidirectional real-time updates via Socket.IO
- **Game Loop** - 60Hz tick system for smooth gameplay
- **State Management** - Server-authoritative game state
- **Player Synchronization** - Real-time position and action sync
- **Resource Processing** - Settlement resource generation and updates

### Technology Stack

- **Runtime**: Node.js 22.x + TypeScript
- **WebSockets**: Socket.IO
- **Architecture**: Event-driven with game loop
- **State Storage**: In-memory with Redis caching (optional)
- **Database**: Shared PostgreSQL + Prisma (with client)

---

## 🔗 Key Concepts

### Event-Driven Architecture

The server uses Socket.IO events for all client-server communication:

- Client emits action events
- Server validates and processes
- Server broadcasts state updates to all clients

### Server-Authoritative Design

All game logic is executed server-side:

- Client sends input/intent
- Server validates and calculates result
- Server is source of truth for game state
- Prevents cheating and ensures consistency

### Game Loop

The server runs a continuous game loop:

```
┌─────────────────────────────┐
│  Wait for next tick (16ms)  │
│            ↓                │
│  Process player actions     │
│            ↓                │
│  Update game state          │
│            ↓                │
│  Calculate resources        │
│            ↓                │
│  Broadcast updates          │
│            ↓                │
│  Handle disconnections      │
└─────────────────────────────┘
```

---

## 🗺️ Project Structure

```
server/
├── src/
│   ├── index.ts           # Server entry point & Socket.IO setup
│   ├── game/              # Game logic
│   │   ├── loop.ts        # Game loop implementation
│   │   ├── state.ts       # State management
│   │   └── actions.ts     # Player actions
│   └── utils/             # Shared utilities
├── docs/                  # This wiki
├── package.json
└── tsconfig.json
```

---

## 🔌 Integration with Client

The server integrates with the SvelteKit client:

### Shared Database

- Both use same Prisma schema from `client/prisma/`
- Migrations managed by client project
- Server has read/write access to same database

### WebSocket Connection

Client connects via Socket.IO:

```typescript
// Client-side
import { io } from 'socket.io-client';
const socket = io('http://localhost:3001');

socket.on('connect', () => {
  console.log('Connected to game server');
});
```

See [[WebSocket API]] for complete API reference.

---

## 🤝 Contributing

When adding to this wiki:

1. **Use descriptive page names** with proper capitalization
2. **Link related pages** using `[[Page Name]]` syntax
3. **Include code examples** with proper language tags
4. **Focus on server-specific functionality** and multiplayer systems
5. **Document API changes** in the WebSocket API page

### Wiki Conventions

- Page names use Title Case (e.g., "Server Architecture")
- Use `[[Link Text]]` for internal wiki links
- Code blocks should specify language: ` ```typescript `
- Keep pages focused - one topic per page

---

## 📞 Links

- **GitHub Repository**: https://github.com/KungRaseri/uncharted-lands-server
- **Client Wiki**: https://github.com/KungRaseri/uncharted-lands/wiki
- **Issue Tracker**: https://github.com/KungRaseri/uncharted-lands-server/issues

---

_Last updated: November 2025_
