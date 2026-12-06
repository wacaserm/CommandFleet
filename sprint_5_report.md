Demo

[Watch the CommandFleet Sprint 5 Demo](https://youtu.be/vXkBrZ_8vCk)

## TCP Analysis

### Retransmissions

![TCP retransmission](evidence/sprint5_retransmissions.png)

Packet 90 retransmits packet 89’s 33-byte segment approximately
434 ms later. Both packets have sequence number 1163.

### Duplicate ACKs

![Duplicate TCP acknowledgments](evidence/sprint5_duplicate_acks.png)

Packet 116 repeats packet 115’s acknowledgment number.
Wireshark identifies packet 116 as a duplicate ACK.

### Out-of-Order Delivery

![Out-of-order TCP segment](evidence/sprint5_out_of_order.png)

Packet 92 contains earlier TCP sequence bytes and arrives after
packet 91. Wireshark identifies packet 92 as out of order.

### TCP Timeouts

![TCP retransmission timeout analysis](evidence/sprint5_tcp_timeout.png)

Wireshark identifies packet 90 as a suspected retransmission of
packet 89 and reports an RTO interval of 434.228 ms.
The connection’s initial RTT was 203.662 ms.

![Game state restored after reconnection](evidence/sprint5_state_resume.png)

After reconnecting with the same alias within the 60-second grace
period, the client received STATE_RESUME. The server preserved the
board, scores, completed turns, and active player.

![CML Link Conditioning settings for the Sprint 5 gameplay capture](evidence/sprint_5_cml_link_conditions.png)

*Figure 1. Link conditioning was enabled on the MW-R1 Gi0/3 to MW-Server
eth0 link during the capture. The configured latency was [value] ms,
jitter was [value] ms, and packet loss was [value]%.*


## Part B — Architectural Choices and Project Retrospective

### Concurrency model

I used `selectors.DefaultSelector` on the server so one event loop could
manage both client connections and own the authoritative game state. The
selector tells the server when a socket is ready to read or write. Each
connection has its own input and output buffers. If a socket writes only
part of a message, the server keeps the remaining bytes queued and sends
them when the socket is writable again.

A thread per client would make each receive loop simpler to write using
blocking sockets. It would also add a stack and scheduling overhead for
each thread, along with context switches as those threads run. Since both
players share a board state, turn order, and scores, the threads would
need mutexes or a queue to coordinate updates. With one server event
loop, a move, disconnect, or reconnect can update the match state before
the next event is processed. Reconnecting replaces the player's socket
while preserving the saved board, score, and turn.

The trade-off is that a slow handler can delay every connection in the
event loop. CommandFleet handles one match, and operations such as
validating a move and building a board update are small. If I expanded
the server to support many matches, I would measure how the event loop
performs under load and consider isolating match state by room.

The client uses a different approach. A background thread reads terminal
input and places commands in a queue. The main client thread uses
`select.select()` to monitor the socket so it can display board updates
and reconnect notifications while the player is deciding what to type.

### Python standard libraries

| Library | How I used it |
| --- | --- |
| `socket` | Resolve the server hostname, establish TCP connections, and send and receive game messages. |
| `selectors` | Monitor readiness across the server's listening and client sockets in one event loop. |
| `select` | Check client socket readiness while the client also processes queued terminal input. |
| `threading`, `queue` | Read terminal input in the background and pass commands safely to the main client thread. |
| `argparse`, `math` | Parse command-line options and validate the port and reconnect grace period. |
| `json`, `re` | Encode and decode the newline-delimited JSON protocol and validate player aliases. |
| `dataclasses`, `enum` | Represent connection state and give server states explicit names. |
| `time` | Track heartbeat and reconnect deadlines with a monotonic clock. |
| `random` | Place fleets and select the starting player. |
| `os`, `sys` | Handle terminal I/O, error messages, and exit status. |
| `struct` | Pack the socket option used by the client's `drop` command to demonstrate a TCP reset. |

### Project retrospective

What could be improved. One alternative I considered was using a thread per client. That would make each client’s receive loop simpler to write, but it would require locks or a queue to coordinate changes to shared state like the boards, scores, and turn order. I would keep the selector-based server for a two-player game. If I added support for multiple matches, I would measure how long it takes for players to receive updates under load. If sending a full board after every move became a bottleneck, I would try sending only the changes during normal play and keep the full snapshot for reconnection.

For future refinement, I would replace same-alias reconnection with a server-issued resume token so a player’s alias alone can’t reclaim their spot. I would also show a countdown when a match is paused so both players know how long they have to reconnect. A separate improvement would be saving match state to disk so players could recover after a server restart as well as after losing their connection.
