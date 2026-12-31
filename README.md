# WebSocket + Redis Pub/Sub Demo

A small Node.js chat-style demo. Messages sent from one browser tab are broadcast to every connected client, using Redis Pub/Sub so that it also works across multiple server instances.

## How it works

```
Browser ──ws──> Server A ──publish──> Redis channel "ws-messages"
                                              │
                          ┌───────subscribe───┴───────┐
                          ▼                           ▼
                      Server A                    Server B
                          │                           │
                     its clients                 its clients
```

1. The server serves `index.html` over HTTP and accepts WebSocket connections on the same port.
2. When a client sends a message, the server publishes it to Redis instead of sending it to clients directly.
3. Every server instance subscribes to that channel and forwards each message to its own connected clients, including the original sender.

Two Redis connections are used because a connection in subscribe mode cannot publish.

## Requirements

- Node.js 20 or later
- Docker with Docker Compose (or any Redis server on `localhost:6379`)

## Getting started

```bash
npm install
docker compose up -d
node server.js
```

Run `node server.js` from the project root, then open <http://localhost:9000> in two or more tabs. A message sent from one tab appears in all of them.

To stop Redis:

```bash
docker compose down
```

## Running multiple instances

Start a second server on another port, in a separate terminal:

```bash
# macOS / Linux / Git Bash
PORT=9001 node server.js
```

```powershell
# PowerShell
$env:PORT = 9001; node server.js
```

Open <http://localhost:9000> and <http://localhost:9001>. Messages sent on one appear on the other.

## Configuration

| Setting | Default | Where to change it |
| --- | --- | --- |
| HTTP/WebSocket port | `9000` | `PORT` environment variable |
| Redis host and port | `localhost:6379` | `connection.js` |
| Redis channel | `ws-messages` | `REDIS_CHANNEL` in `server.js` |

## Message format

Clients send and receive JSON text:

```json
{ "message": "Hello" }
```

The server relays messages as is, without validating them. The bundled page expects valid JSON with a `message` field.

## Project structure

| File | Purpose |
| --- | --- |
| `server.js` | HTTP and WebSocket server, Redis relay |
| `connection.js` | Redis publisher and subscriber connections |
| `index.html` | Browser client |
| `docker-compose.yml` | Local Redis container |

## Limitations

This is a local demo, not production-ready code:

- There is no authentication or message validation.
- Messages are not stored, so clients only see messages sent while they are connected.
- The client always connects to `ws://localhost`, so it only works in a browser on the same machine as the server.
- The client does not reconnect if the connection drops.
