# CommandFleet final concurrency specification

**Student:** Madison Wacaser  
**Updated:** Sprint 5, December 4, 2026

## Server choice and trade-offs

One synchronous thread owns the authoritative game state. A
`selectors.DefaultSelector` monitors the non-blocking listener and all connected
sockets. This supports two players plus short-lived pending CONNECT handshakes,
including a returning player, without waiting on one player's blocking read.

Each connection has an input byte buffer, FIFO output buffer, server-assigned
identity, registration deadline, and close deadline. The socket is registered
for reads and only for writes while output remains. `send()` may write fewer
bytes than requested; the unsent suffix stays queued. `BlockingIOError` returns
to the event loop. EOF, reset, broken pipe, and other socket failures close the
transport and trigger the appropriate FSM event. Sockets are unregistered before
closing, and final notifications drain before terminal teardown.

The loop dispatches one buffered complete message per peer per pass. Complete
messages stay runnable without another read event. Reading more is deferred
when a complete frame is already buffered. This bounds processing per client
and prevents a burst from monopolizing the loop. Frame limits, socket caps,
registration deadlines, and output-buffer limits bound connection resource use.

Threads would simplify a blocking receive loop per client but require locking
around board mutations, turn checks, client registration, deadlines, and scores.
They add thread stacks, scheduling, and lock-order concerns. With selectors,
these resources have one owner, so no `threading.Lock` is needed. This does not
make CPU work parallel: long callbacks would delay all players. Two 10x10 boards
are small enough for short handlers. Scaling to many rooms would need additional
room management, resource limits, and measured event-loop load.

## State ownership and reconnection

| Resource | Owner and mutation rule |
| --- | --- |
| `peers` | Event loop accepts, registers, buffers, and closes actual transports. |
| `players` | Event loop retains registered identities across disconnects, then substitutes a returning socket record for the same player. |
| `fleets`, `attacks`, `last_move`, `turns` | Setup and accepted-move handlers only. Reconnection never clears these. |
| `active`, `state` | FSM handlers only. PAUSED_FOR_RECONNECT preserves the active identity but rejects moves. |
| `points`, `leaderboard` | Round setup and terminal-result handlers only. Pause/resume changes no score. |
| `reconnect_by` | A deadline belongs to the missing identity even after its socket closes. Deadline handling and replacement are serialized. |
| Per-peer buffers and heartbeat timestamps | Event-loop read, write, and timer handlers only. Returning sockets start with fresh buffers. |

A normal move completes **validate → mutate → check victory → select turn or
finalize result → serialize and queue both views** before another command runs.
Updates are serialized copies, so later game changes cannot mutate queued
messages. Both players receive the same committed turn and score table; private
boards differ. TCP preserves order within each connection, but delivery times
across connections can differ. There is no cross-client delivery acknowledgement
barrier and no promise that a disconnected peer receives a notification.

On unexpected mid-game loss, detach the socket, retain the match data, mark the
identity temporarily disconnected, and pause the match. The grace deadline is
checked with `time.monotonic()`. During pause, new handshakes can reclaim a missing
alias, but online aliases cannot be taken over and unrelated aliases receive
ROOM_FULL. Once both are connected, queue STATE_RESUME views to both clients and
continue the saved turn. Heartbeats operate in the same loop; timeout detection
never requires a blocking wait. A final-result state guards scoring exactly once.

## Score synchronization

A fleet victory, explicit quit, or reconnect expiry with a connected opponent
gives the winner one round point and one cumulative win/point; the loser gets
one loss. Temporary disconnects and successful reconnects do not count as wins
or losses. Abandoned lobbies and both-offline expiry score no points. Round
points reset for a new match. Alias-based totals persist only for the life of
the server process.

STATE_UPDATE and STATE_RESUME contain a complete score snapshot. GAME_OVER also
carries the finalized table. The winning move sends final STATE_UPDATE first,
then GAME_OVER on each socket. Failed notifications do not rescore the match.

## Client concurrency

The client uses a daemon stdin-reader thread and a bounded `queue.Queue` so it
can receive board updates, pause/resume notifications, and server PING messages
while the user thinks. Only the main client thread reads/writes the socket and
changes displayed game state. The stdin thread puts text commands in the queue;
it never touches the socket or game state. `select.select()` monitors the socket
only, allowing the same approach on Windows and Linux.

## Libraries

| Library | Purpose |
| --- | --- |
| `socket` | IPv4 TCP, DNS lookup, connect, receive/send, socket errors, and reset testing. |
| `selectors` | Server socket readiness without a worker thread per player. |
| `select` | Client socket readiness while polling the terminal-command queue. |
| `argparse`, `math` | Required CLI flags, valid port ranges, finite positive grace periods. |
| `json`, `re` | Compact JSON-line messages, strict JSON envelope, alias validation. |
| `dataclasses`, `enum` | Per-connection records and named FSM states. |
| `random` | Legal fleet placement and random starting player. |
| `time` | Monotonic reconnect, registration, close, and heartbeat deadlines. |
| `threading`, `queue`, `os` | Client's raw stdin reader and thread-safe command handoff. |
| `struct` | Platform-specific SO_LINGER value for the intentional `drop` reset test. |
| `sys` | Exit status, arguments, standard input/output, and friendly error reporting. |
| `unittest`, `subprocess`, `pathlib` | Repeatable local tests launching actual server/client processes. |

See [sprint_1_protocol.md](sprint_1_protocol.md),
[sprint_1_fsm.md](sprint_1_fsm.md), and
[sequence_diagram.md](sequence_diagram.md) for exact messages and transitions.
