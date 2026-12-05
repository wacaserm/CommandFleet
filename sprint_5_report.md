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