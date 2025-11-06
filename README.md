# Uncharted Lands - Server Documentation

Welcome to the Uncharted Lands server documentation. This knowledge base covers the real-time game server architecture and API.

## 📚 Documentation Structure

### Development
Server architecture and API reference:
- [Architecture Overview](development/architecture.md) - Server design, components, and infrastructure
- [WebSocket API Reference](development/api.md) - Complete API documentation for client integration

### Game Mechanics
Server-side game systems:
- *Coming soon* - Game loop and tick system
- *Coming soon* - Multiplayer state synchronization
- *Coming soon* - Server-side validation and anti-cheat

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or pnpm

### Setup
```bash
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
# The server runs on port 3001 by default
# Connect via WebSocket: ws://localhost:3001

# Or use the provided test client
npm run test:client
```

## 🎮 Server Overview

The Uncharted Lands server is a real-time game server built with:
- **Runtime**: Node.js + TypeScript
- **WebSockets**: Socket.IO
- **Architecture**: Event-driven with game loop
- **State Management**: In-memory with Redis caching (optional)

### Key Features
- Real-time multiplayer synchronization
- 60Hz game loop for smooth gameplay
- Event-based communication
- Server-authoritative game state
- Scalable architecture

## 🔗 Integration Points

### Client Connection
The client connects via Socket.IO:
```typescript
import { io } from 'socket.io-client';
const socket = io('http://localhost:3001');
```

### Database
The server shares the Prisma database with the client:
- Database schema: `../client/prisma/schema.prisma`
- Migrations: Managed by client project
- Models: Synced automatically

## 📖 Related Documentation

- [Client Documentation](../../client/docs/README.md) - Frontend and database documentation
- [Project Root](../../README.md) - Main project README

## 🤝 Contributing

When adding documentation:
1. Place it in the appropriate topic folder
2. Use clear, descriptive filenames
3. Include API examples and code snippets
4. Update this README with links to new docs
5. Focus on server architecture and multiplayer systems
