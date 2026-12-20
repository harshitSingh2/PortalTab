<img width="800" height="450" alt="Video Project 14 (1)" src="https://github.com/user-attachments/assets/093390b7-b98d-4fec-b97d-c5f485c9019a" />



# PortalTab (2-Window Edition): Script Wars 2026

Cross-window physics sandbox built in pure vanilla HTML, CSS, and JavaScript using `BroadcastChannel`, `requestAnimationFrame`, and screen-space coordinate mapping.

## Features
- **Peer discovery & heartbeat:** Broadcasts window bounds periodically and on resize/move over `portaltab-sync`; peers that stop heartbeating are pruned after 1500 ms so active portal edges revert to solid walls.
- **Physics & slingshot launch:** Delta-time `requestAnimationFrame` loop with wall bounce, drag-and-flick launching, and a **Reset / Spawn Ball** control.
- **Portal handoff:** Detects overlapping horizontal edges (plus vertical and 3+ window topologies), glows active edges, and transfers the ball while preserving velocity and vertical alignment.
- **Clean teardown:** Sends a `peer:bye` message and closes the channel on `pagehide` / `beforeunload`.

## Run Locally
Open `index.html` in two browser windows placed side-by-side (zero frameworks or external physics libraries).

### 1. Handoff payload & vertical alignment across staggered windows
On transfer, the sender broadcasts `{ type: 'ball:handoff', transferId, fromId, toId, edge, ball, screenY, timestamp }` where `screenY` is the ball's desktop Y coordinate (`bounds.y + ball.y`). When the receiving window handles `ball:handoff`, it converts `screenY` back into its own viewport space (`localY = screenY - myBounds.y`) and clamps inside its height, lining up the ball even if Window B sits lower than Window A.

### 2. Preventing duplicate handoffs & ball spawns
As soon as `checkPortalHandoff()` sees the ball cross an active edge, it clears the local ball (`state.ball = null`), adds a `cooldown` / `handoffLock` timestamp to block re-entry on that edge, and attaches a unique `transferId` (`crypto.randomUUID()`). Receivers ignore any `transferId` already recorded in `seenTransfers`, so a single crossing never spawns duplicates.

## Demo & Media
- Live URL: _Add deployed link_
- Screenshot / recording: _Add asset path_
