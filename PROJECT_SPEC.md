# PROJECT SPEC: Distributed Real-Time Drawing Board with Mini-RAFT Consensus
**Team of 4 | 3-week assignment | Node.js + Docker**

## Goal
Build a fault-tolerant collaborative whiteboard where 3 replica nodes keep a shared “stroke log” consistent using a simplified RAFT protocol. A Gateway handles WebSocket clients. The system must survive any replica restart/hot-reload with zero downtime and consistent canvas state.

## Tech Stack (mandatory)
- Backend: Node.js (Express/Fastify for HTTP RPC + ws or Socket.IO for WebSockets)
- Frontend: Vanilla JS + HTML5 Canvas (no frameworks)
- Containerisation: Docker + docker-compose (bind mounts for hot-reload)
- Hot-reload: nodemon inside each replica container
- Communication: HTTP for RAFT RPCs (/request-vote, /append-entries, /heartbeat, /sync-log), WebSocket for client strokes & broadcasts

## Folder Structure (required)
/project-root
├── docker-compose.yml
├── frontend/          # index.html + script.js (canvas)
├── gateway/           # index.js (WebSocket server + leader routing)
├── replica1/          # index.js + replica logic (bind-mounted)
├── replica2/
├── replica3/
└── README.md

## Core Components & Responsibilities

### 1. Gateway Service (port 3000)
- Accepts WebSocket connections from browsers
- Forwards new strokes to current leader
- Broadcasts committed strokes to ALL clients
- Detects leader changes and re-routes without disconnecting clients

### 2. Replica Nodes (ports 3001, 3002, 3003)
Each replica implements full Mini-RAFT:
- States: Follower, Candidate, Leader
- Persistent append-only log (in-memory array is fine for this assignment)
- Term management
- Election timeout: random 500–800 ms
- Heartbeat: every 150 ms
- RPC endpoints (POST):
  - `/request-vote`     → {term, candidateId, lastLogIndex, lastLogTerm}
  - `/append-entries`   → {term, leaderId, prevLogIndex, prevLogTerm, entries[], leaderCommit}
  - `/heartbeat`        → same as AppendEntries with empty entries
  - `/sync-log`         → {fromIndex} → returns all committed entries from that index

### 3. Mini-RAFT Rules (exactly as specified)
- Majority = 2 out of 3
- On stroke: Leader appends → AppendEntries to followers → wait for majority → commit → notify Gateway
- Restarted node starts with empty log → uses /sync-log catch-up
- Higher term always wins
- Committed entries never overwritten

### 4. Docker Requirements
- 1 gateway + 3 replica services
- Each replica: volume bind-mount `./replicaX:/app`
- Command: `nodemon index.js`
- Use `CHOKIDAR_USEPOLLING=true` so changes inside container are detected
- Shared network + depends_on for healthy startup
- Environment: `REPLICA_ID=1`, `NODE_ENV=development`

## Milestones (follow exactly)

**Week 1 – Design**
- Draw architecture diagram (Gateway ↔ Replicas + Clients)
- Define exact JSON schemas for all RPCs
- docker-compose.yml draft

**Week 2 – Core**
- Leader election working
- Basic log replication + commit
- WebSocket canvas drawing (single replica first)

**Week 3 – Reliability**
- Hot-reload (edit file → replica restarts → new election → zero client disconnect)
- Catch-up via /sync-log
- Failover demo (kill leader → system stays alive)
- Multi-client real-time sync under chaos

## Bonus (optional but impressive)
- Leader/term dashboard
- 4th replica
- Undo/redo via log compensation

## Deliverables Reminder
- Full repo
- 2-3 page architecture doc
- 8-10 min demo video showing drawing + kill leader + hot-reload + consistency

Implement this exactly as described. Use clean, commented code. Prioritise zero-downtime and correctness over performance.