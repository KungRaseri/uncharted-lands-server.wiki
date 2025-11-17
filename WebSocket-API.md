# WebSocket API

This document describes the WebSocket API for client-server communication.

---

## Connection

### Establish Connection

```typescript
import { io } from 'socket.io-client';

const socket = io('http://localhost:5000');

socket.on('connect', () => {
  console.log('Connected to server');
});
```

### Authentication

```typescript
socket.emit('authenticate', {
  token: 'jwt-token',
  playerId: 'player-id',
});

socket.on('authenticated', (data) => {
  // Connection authenticated
});
```

---

## Game Events

### Join Game

Join a game world:

```typescript
// Client → Server
socket.emit('join-world', {
  worldId: 'world-id',
  playerId: 'player-id',
});

// Server → Client
socket.on('world-joined', (data) => {
  console.log('Joined world:', data.worldId);
});
```

### Leave Game

```typescript
socket.emit('leave-world', {
  worldId: 'world-id',
});
```

---

## Game State

### Request State

```typescript
socket.emit('get-state', {
  worldId: 'world-id',
});

socket.on('state', (gameState) => {
  // Full game state object
});
```

### State Updates

Server broadcasts state changes:

```typescript
socket.on('state-update', (update) => {
  // Partial state update
  // { type: 'resource-change', data: {...} }
});
```

---

## Settlement Actions

### Build Structure

```typescript
socket.emit('build-structure', {
  settlementId: 'settlement-id',
  structureType: 'house',
  plotId: 'plot-id',
});

socket.on('structure-built', (result) => {
  if (result.success) {
    // Structure built successfully
  }
});
```

### Collect Resources

```typescript
socket.emit('collect-resources', {
  settlementId: 'settlement-id',
});

socket.on('resources-collected', (resources) => {
  // Updated resource counts
});
```

---

## World Interactions

### Move Player

```typescript
socket.emit('move', {
  position: { x: 10, y: 20 },
  regionId: 'region-id',
});
```

### Explore Tile

```typescript
socket.emit('explore-tile', {
  tileId: 'tile-id',
});

socket.on('tile-explored', (tileData) => {
  // Tile information revealed
});
```

---

## Real-time Updates

### Resource Generation

Server broadcasts periodic resource updates:

```typescript
socket.on('resource-tick', (data) => {
  // { settlementId, resources, timestamp }
});
```

### Player Events

```typescript
// Player joined
socket.on('player-joined', (player) => {
  console.log(`${player.name} joined`);
});

// Player left
socket.on('player-left', (playerId) => {
  console.log(`Player ${playerId} left`);
});
```

---

## Error Handling

### Error Events

```typescript
socket.on('error', (error) => {
  console.error('Server error:', error.message);
  // { code, message, details }
});
```

### Common Error Codes

- `AUTH_FAILED` - Authentication failed
- `INVALID_ACTION` - Invalid game action
- `RESOURCE_INSUFFICIENT` - Not enough resources
- `WORLD_NOT_FOUND` - World doesn't exist
- `RATE_LIMIT` - Too many requests

---

## Best Practices

### Client Implementation

1. **Handle disconnections**:

```typescript
socket.on('disconnect', () => {
  // Show reconnecting UI
});

socket.on('reconnect', () => {
  // Re-authenticate and sync state
});
```

2. **Emit with acknowledgment**:

```typescript
socket.emit('action', data, (response) => {
  if (response.success) {
    // Action confirmed
  }
});
```

3. **Validate data before sending**:

```typescript
// ✅ Good
if (isValidAction(action)) {
  socket.emit('action', action);
}

// ❌ Bad
socket.emit('action', unvalidatedData);
```

4. **Handle timeout**:

```typescript
socket.timeout(5000).emit('action', data, (err, response) => {
  if (err) {
    // Request timed out
  }
});
```

---

## Event Reference

### Client → Server

| Event               | Data                             | Description             |
| ------------------- | -------------------------------- | ----------------------- |
| `authenticate`      | `{ token, playerId }`            | Authenticate connection |
| `join-world`        | `{ worldId, playerId }`          | Join game world         |
| `leave-world`       | `{ worldId }`                    | Leave game world        |
| `get-state`         | `{ worldId }`                    | Request game state      |
| `build-structure`   | `{ settlementId, type, plotId }` | Build structure         |
| `collect-resources` | `{ settlementId }`               | Collect resources       |
| `move`              | `{ position, regionId }`         | Move player             |

### Server → Client

| Event                 | Data                          | Description       |
| --------------------- | ----------------------------- | ----------------- |
| `authenticated`       | `{ success }`                 | Auth result       |
| `world-joined`        | `{ worldId }`                 | Joined world      |
| `state`               | `{ gameState }`               | Full game state   |
| `state-update`        | `{ update }`                  | Partial update    |
| `structure-built`     | `{ success, structure }`      | Build result      |
| `resources-collected` | `{ resources }`               | Updated resources |
| `resource-tick`       | `{ settlementId, resources }` | Periodic update   |
| `player-joined`       | `{ player }`                  | Player joined     |
| `player-left`         | `{ playerId }`                | Player left       |
| `error`               | `{ code, message }`           | Error occurred    |

---

## See Also

- [[Server Architecture]] - Understanding the server design
- [[Game Loop]] - How the server processes game ticks _(coming soon)_
- [[State Management]] - Game state synchronization _(coming soon)_
- [Socket.IO Client API](https://socket.io/docs/v4/client-api/) - Official client API docs
- [Socket.IO Server API](https://socket.io/docs/v4/server-api/) - Official server API docs

---

[← Back to Home](Home)
