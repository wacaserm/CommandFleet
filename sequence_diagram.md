# CommandFleet move and reconnect sequences

```mermaid
sequenceDiagram
    participant P1 as Player 1
    participant S as Server event loop
    participant P2 as Player 2
    P1->>S: MOVE row and col
    S->>S: Check identity, game state, turn and coordinate
    alt Invalid or paused move
        S-->>P1: ERROR and preserve current turn
    else Valid active move
        S->>S: Record hit or miss and check victory
        S->>S: Switch turn or finalize win and points
        par Queue Player 1 view
            S-->>P1: STATE_UPDATE with scores
        and Queue Player 2 view
            S-->>P2: STATE_UPDATE with identical scores
        end
        opt Opponent fleet sunk
            S-->>P1: GAME_OVER with final scores
            S-->>P2: GAME_OVER with final scores
        end
    end
```

```mermaid
sequenceDiagram
    participant P1 as Player 1
    participant S as Server event loop
    participant P2 as Player 2
    Note over P1,S: P1 transport ends by EOF or reset
    S->>S: Close socket and preserve match with 60 second deadline
    S-->>P2: STATE_UPDATE paused true and saved active player
    P2->>S: MOVE during pause
    S-->>P2: ERROR GAME_PAUSED
    alt Same alias returns before deadline
        P1->>S: New TCP connection and CONNECT original alias
        S->>S: Reattach original player ID without resetting fleets
        par Queue Player 1 snapshot
            S-->>P1: STATE_RESUME own view and saved turn and scores
        and Queue Player 2 snapshot
            S-->>P2: STATE_RESUME own view and same turn and scores
        end
        Note over P1,P2: Continue the saved turn when both are connected
    else Grace period expires
        S->>S: Finalize forfeit if one player remains
        S-->>P2: GAME_OVER and finalized scores
        S->>S: Cleanup and reopen the lobby
    end
```

The parallel branches represent independent delivery on different sockets,
not multiple server threads or identical arrival times. Each recipient's bytes
remain ordered. If both players are missing, a returning player receives a paused
snapshot until the other returns. Both-offline expiry abandons the match with no
winner. Application heartbeats detect silent peers separately from TCP loss repair.
