# Sprint 5: test the updated code

Run these commands in your CommandFleet folder, using three separate terminals.
On Linux/CML, replace `python` with `python3` if needed. No pip installs are needed.

## 1. Start locally

1. Server terminal: `python server.py -p 45700`
2. Client 1 terminal:
   `python client.py -i localhost -p 45700 --alias Madison`
3. Client 2 terminal:
   `python client.py -i localhost -p 45700 --alias Alex`

Play at least three accepted turns. Before disconnecting, note the completed-turn
count, marked hit/miss cells, ships remaining, displayed scores, and active player.
Both clients use the same server port. Enter coordinates only in the active
client. Invalid and repeated attacks should preserve the turn.

## 2. Disconnect without forfeiting

Press **Ctrl+C in the Madison client**, not the server. The client exits without
sending an intentional quit. The server should log TEMPORARILY_DISCONNECTED,
state preservation, and a 60-second grace period. Alex's board should remain
visible, with a pause message. Moves cannot be accepted during this pause.

Within 60 seconds of the server detecting the loss, restart Madison:

```powershell
python client.py -i localhost -p 45700 --alias Madison
```

Both clients should print STATE_RESUME. Check that the same board cells, scores,
ships, completed-turn count, and active player remain. Play one more legal move
to prove the match continues. Don't restart the server between these steps.

The alias is case-sensitive. If a socket is still considered connected, the
server rejects a second use of that alias. A silent link may take up to 30 seconds
without inbound traffic to be detected; the 60-second grace starts afterward.

## 3. Test a reset and the timeout

- Type `drop` inside one client to intentionally reset its TCP connection.
  This is a reproducible reset demonstration. The server should usually name
  ConnectionResetError; keep the actual log, since operating-system behavior
  can differ. Reconnect using the same alias and verify the saved state again.
- On a separate match, disconnect a client and do not return. After the default
  60-second grace period, the connected opponent should win by forfeit once.
- For a quicker separate timeout test, start the server with
  `python server.py -p 45700 --grace-seconds 5`. Use the normal 60-second default
  for the recorded assignment demonstration.
- Typing `quit` is intentionally different: it sends DISCONNECT and forfeits
  immediately. Do not use quit for the state-preservation test.

## 4. Run the regression checks

```powershell
python -m unittest discover -s tests -v
```

The suite uses real local sockets and server/client processes. Tests cover board
and turn preservation, both-player recovery, timeout/quit scoring, a full fleet
victory, heartbeat expiry, malformed/oversized messages, partial writes, and
friendly DNS failure. The console-interrupt automation runs on POSIX; Windows
still runs the CLI drop/resume path, and you should test Ctrl+C manually.

The supplied local console log is an actual localhost run, not CML impairment
evidence. You still need the real CML degraded capture, annotated screenshots,
combined report, and your own voiceover video. Keep those separate from these
local checks. The remaining assignment workflow starts after these checks pass
on your machine.
