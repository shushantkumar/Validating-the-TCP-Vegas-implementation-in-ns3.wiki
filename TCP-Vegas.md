# Brief About TCP Vegas
Tcp Vegas is actually a modification of TCP reno [all changes are only in sending side],but it provides 37 to 71% better throughput with less losses compared to TCP reno.In TCP reno RTT is computed using coarse-grained timer but in TCP vegas RTT is computer using fine-grained timer.

Three techniques that Vegas employs to increase throughput and decrease losses
1. Fast retransmission and Fast recovery
2. Congestion Avoidance Mechanism
3. Modified slow-start Mechanism