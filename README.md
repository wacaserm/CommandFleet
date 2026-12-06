# CommandFleet

A two-player command-line naval strategy game for CS 457 Computer Networks.
The server places five ships per player on independent 10x10 boards, validates
attacks, and hides the opponent's unhit ships. Sprint 5 adds stateful reconnection
and heartbeat-based loss detection. Python 3.10+ and the standard library are
sufficient; there are no runtime packages to install.

### Demo

[Watch the CommandFleet demo](https://github.com/wacaserm/CommandFleet/blob/main/evidence/sprint5_demo.mp4)

This demo shows a player disconnecting mid-game and reconnecting to the
same match with the board and previous moves restored.

## Run locally

Open three terminals in the repository root. With your Windows virtual
environment active, use these complete commands:

| Terminal | Command |
| --- | --- |
| Server | `python server.py -p 45700` |
| Client 1 | `python client.py -i localhost -p 45700 --alias Madison` |
| Client 2 | `python client.py -i localhost -p 45700 --alias Alex` |

On Alpine/CML, use `python3`. The server binds 0.0.0.0. In CML, run it on
MW-Server and run each client on its own client node with
`-i server.wacaser.edu`. The existing R1 DNS record must resolve that name to
192.168.20.100. This distribution has been tested on localhost, not yet verified
under your CML impairments.

## Play and reconnect

Enter a row and column from 0 through 9 when the client says Your Turn, for
example `3 7`. Both hits and misses consume the turn. Invalid/repeated attacks
do not. The first player to hit all 17 opposing ship cells wins.

| Action | Effect |
| --- | --- |
| `quit` or `q` inside the client | Intentional permanent quit, immediate forfeit during a match. |
| Ctrl+C inside the client or closing its terminal | Unexpected loss, server retains the match for reconnection. |
| `drop` inside the client | Intentional TCP reset for the reconnection demonstration. |
| Ctrl+C in the server | Stops the server and loses its in-memory state. |

After a client loss the game pauses. Restart that client with the **same alias**
within the 60-second grace period. For example, run Madison's exact client
command again. Both clients receive STATE_RESUME with unchanged boards, turn,
and scores. The match resumes when both are connected. If a deadline expires,
a connected opponent wins by forfeit; if both are offline, the match is abandoned.
Grace starts when the loss is detected. The server detects silent peers after
30 seconds without inbound bytes and sends PING heartbeats every 5 seconds.
A temporary TCP retransmission does not itself count as a disconnect.

## CLI options

| Program | Options |
| --- | --- |
| `client.py` | `-h` help; required `-i` hostname and `-p` port; optional `--alias` (otherwise prompted). |
| `server.py` | `-h` help; required `-p` port; optional `--grace-seconds` (default 60). |

The client uses socket.gethostbyname(). DNS failure prints router configuration
guidance and exits with status 1. Run
`python client.py -i commandfleet-test.invalid -p 45700` to test that path.

## Tests and current scope

Follow [SPRINT5_TESTING.md](SPRINT5_TESTING.md) to reproduce the reconnect test.
Run all local checks with:

```powershell
python -m unittest discover -s tests -v
```

[Local reconnect log](evidence/sprint5_local_reconnect_log.txt) and
[local test results](evidence/sprint5_local_test_results.txt) document local
verification only. The required CML capture, impairment screenshots, video, and
combined Sprint 5 report must be collected from your own deployment. A video
link should be added here when the recording is ready.

Alias-based reconnection is a classroom mechanism, not account authentication.
Do not expose this service to the public internet as an authenticated game.
A production design would use secret resume tokens, protected transport, and
persistent storage. The server's leaderboard is in memory and limited to 64
unique aliases per process to keep score snapshots within the frame limit.

## Repository layout and final specifications

| File or folder | Contents |
| --- | --- |
| `server.py`, `client.py`, `protocol.py` | Non-blocking authoritative server, terminal client, LF-delimited JSON helpers. |
| `tests/` | Real-TCP regression tests. |
| `SPRINT5_TESTING.md` | Manual local disconnect/reconnect walkthrough. |
| `sprint_0_sow.md` | Original proposal, retained unchanged. Final reconnect behavior is specified below. |
| `sprint_1_protocol.md`, `sprint_1_fsm.md` | Exact final messages and Mermaid server FSM. |
| `sprint_2_concurrency.md`, `sequence_diagram.md` | State isolation, client input, score synchronization, and message sequences. |
| `ai_prompts.md` | Early implementation prompts and Sprint 5 scope update. |
| `Sprint_4/` | Prior topology, capture, network report, and supporting screenshots. |
| `sprint_4_topology.yaml` | Copy of the configured Sprint 4 topology for the final required filename. |
| `evidence/` | Earlier screenshots plus actual local Sprint 5 test logs. |

## Verify Sprint 3

- [Gameplay log](gameplay_log.txt) contains real output from one server and
  two CLI clients playing four accepted turns. It also shows the forfeit
  result and the room reopening.
- Local socket checks covered split and combined frames, oversized and
  malformed messages, rejected moves, hidden fleets, a 33-turn fleet
  victory, an EOF forfeit, and leaderboard totals surviving a room reset.
- To exercise DNS failure, run
  `python3 client.py -i commandfleet-test.invalid -p 45700`. The client
  prints Cisco DNS configuration guidance and exits with status 1.

## Sprint 3 gameplay evidence

I tested CommandFleet on localhost with one server and two clients in separate
PowerShell terminals. Both clients connected, and the server recorded at least
three accepted turns as play alternated between them.

1. [Gameplay screenshot](evidence/Screenshot%202026-11-13%20003229.png)
2. [Console log](https://github.com/wacaserm/CommandFleet/blob/main/gameplay_log.txt)
3. [DNS error handling screenshot](evidence/Screenshot%202026-11-13%20003345.png): The client printed Cisco DNS troubleshooting guidance and exited with code `1` without a traceback.
