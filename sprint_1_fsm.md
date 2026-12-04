# CommandFleet final server state machine

**Author:** Madison Wacaser  
**Updated:** Sprint 5, December 4, 2026  
**Protocol:** [sprint_1_protocol.md](sprint_1_protocol.md)

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> WAITING_FOR_PLAYERS: Bind listener
    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS: First CONNECT / assign Player_1 and LOBBY_WAIT
    WAITING_FOR_PLAYERS --> GAME_START: Second CONNECT / assign Player_2
    WAITING_FOR_PLAYERS --> GAME_OVER: Lobby departure / abandoned
    GAME_START --> PLAYER_TURN: Place fleets, select turn, queue initial views
    PLAYER_TURN --> PLAYER_TURN: Illegal MOVE / ERROR and retain turn
    PLAYER_TURN --> EVALUATE_MOVE: Valid active player MOVE
    EVALUATE_MOVE --> CHECK_WIN: Record shot and calculate hit or miss
    CHECK_WIN --> PLAYER_TURN: Ships remain / switch turn and queue views
    CHECK_WIN --> GAME_OVER: Fleet sunk / finalize scores once
    PLAYER_TURN --> PAUSED_FOR_RECONNECT: EOF, reset, write failure, or heartbeat timeout
    PAUSED_FOR_RECONNECT --> PAUSED_FOR_RECONNECT: Another loss / retain independent deadlines
    PAUSED_FOR_RECONNECT --> PAUSED_FOR_RECONNECT: MOVE / ERROR GAME_PAUSED
    PAUSED_FOR_RECONNECT --> PAUSED_FOR_RECONNECT: Partial return / STATE_RESUME with paused true
    PAUSED_FOR_RECONNECT --> PLAYER_TURN: Both connected / STATE_RESUME with paused false
    PAUSED_FOR_RECONNECT --> GAME_OVER: Grace expiry / forfeit or abandoned
    PLAYER_TURN --> GAME_OVER: Intentional DISCONNECT / forfeit
    PAUSED_FOR_RECONNECT --> GAME_OVER: Intentional DISCONNECT / forfeit
    GAME_OVER --> CLEANUP: Final output drains or close deadline expires
    CLEANUP --> WAITING_FOR_PLAYERS: Clear round state and retain leaderboard
    WAITING_FOR_PLAYERS --> [*]: Operator shutdown
```

| State | Behavior |
| --- | --- |
| INIT | Create the listener, bind the requested port on 0.0.0.0, and register read readiness. |
| WAITING_FOR_PLAYERS | Accept and validate CONNECT. Assign identities only on successful registration. First player waits for the second. Invalid messages receive ERROR. Lobby departure abandons the room. |
| GAME_START | Place independent fleets, initialize round points, choose the first player, and queue GAME_START and STATE_UPDATE before processing another command. |
| PLAYER_TURN | Identity comes from the socket. Validate turn, integer coordinates, and repeated shots. Errors leave state unchanged. EOF and transport failures pause the match. Intentional quit ends it. |
| EVALUATE_MOVE | Record exactly one attack and identify hit, miss, and a newly sunk ship. |
| CHECK_WIN | If the opponent has no unhit cells, finalize a fleet victory. Otherwise switch players, queue recipient-specific views, and return to PLAYER_TURN. |
| PAUSED_FOR_RECONNECT | Retain boards, shots, scores, last move, completed-turn count, and active player. Mark missing players TEMPORARILY_DISCONNECTED with independent deadlines. Read CONNECT on new sockets and service heartbeats on connected sockets. No moves are accepted. |
| GAME_OVER | Record the result and score it once. A fleet victory sends a final STATE_UPDATE with no active player, then GAME_OVER. Quit or grace expiry sends GAME_OVER. Send failures cannot change the result. |
| CLEANUP | Unregister/close round sockets and clear player registrations, boards, shots, and round points. Keep the listener and cumulative leaderboard for another round. |

The 60-second grace period begins at detection, not necessarily at physical
link failure. EOF is logged as TCP EOF and reset exceptions are logged by their
actual type. A silent link is detected by a 30-second application heartbeat
timeout. A reconnect before expiry replaces only the socket and connection
buffers; it never calls fleet generation. Both clients receive STATE_RESUME,
with their own identity and hidden-information board view. If a player is still
missing, the paused state remains. Once both are present, the saved player keeps
the turn.

A grace deadline with one connected opponent produces one forfeit win. If both
are absent, expiry abandons the match with no score award. An intentional quit
still forfeits immediately. Lobby failures need no stateful recovery because
fleets have not yet been created. The server-state check at finalization prevents
double scoring from subsequent EOF, resets, or final-send errors. A process
restart loses in-memory sessions; disk recovery is outside this design.
