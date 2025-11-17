# Server Architecture

This document describes the architecture of the Uncharted Lands game server.

---

## Overview

The server is responsible for:

- Real-time game state management
- WebSocket communication with clients
- Settlement resource processing
- Player synchronization
- Game tick/loop execution

---

## Technology Stack

- **Runtime**: Node.js 22.x
- **Language**: TypeScript
- **WebSockets**: Socket.IO
- **Build**: Direct TypeScript execution via ts-node

---

## Directory Structure

```
server/
├── src/
│   ├── index.ts          # Server entry point
│   └── game/             # Game logic
├── docs/                 # Documentation
├── package.json
└── tsconfig.json
```

---

## Core Components

### WebSocket Server

Handles real-time bidirectional communication:

- Player connections
- Game state updates
- Event broadcasting
- Room management

### Game Loop

Server-side tick system:

- Resource generation
- Settlement updates
- World state changes
- Auto-save triggers

### State Management

Centralized game state:

- Player positions
- Settlement data
- Resource counts
- World modifications

---

## Communication Protocol

### Client → Server

```typescript
// Connect to server
socket.connect();

// Join game
socket.emit('join', { playerId, worldId });

// Player actions
socket.emit('action', { type, data });
```

### Server → Client

```typescript
// Game state updates
socket.emit('state-update', gameState);

// Resource updates
socket.emit('resource-update', { resources });

// Broadcasts to all players
io.emit('world-event', { event });
```

---

## Deployment

### Development

```bash
npm run dev
```

Runs with hot-reload via ts-node.

### Production

```bash
npm run build
npm start
```

Compiles TypeScript to JavaScript and runs the compiled code.

---

## Environment Configuration

```env
# Server port
PORT=5000

# Environment
NODE_ENV=production

# Database (if used by server)
DATABASE_URL=postgresql://...
```

---

## Scaling Considerations

### Horizontal Scaling

- Use Socket.IO Redis adapter for multi-instance support
- Share game state via Redis
- Load balance with sticky sessions

### Vertical Scaling

- Optimize game loop performance
- Use worker threads for intensive calculations
- Cache frequently accessed data

---

## Monitoring

### Metrics to Track

- Active connections
- Game tick performance
- Memory usage
- WebSocket errors

### Logging

- Connection events
- Game state changes
- Error tracking
- Performance metrics

---

## Best Practices

1. **Keep game logic deterministic**
2. **Validate all client input**
3. **Handle disconnections gracefully**
4. **Implement reconnection logic**
5. **Rate limit client actions**
6. **Log important events**
7. **Monitor server health**

---

## See Also

- [[WebSocket API]] - API reference for client-server communication
- [[Game Loop]] - Understanding the game tick system _(coming soon)_
- [[State Management]] - How server manages game state _(coming soon)_
- [Socket.IO Documentation](https://socket.io/docs) - Official Socket.IO docs

---

[← Back to Home](Home)
