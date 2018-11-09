# Brief About TCP Vegas
Tcp Vegas is actually a modification of TCP reno [all changes are only in sending side],but it provides 37 to 71% better throughput with less losses compared to TCP reno.In TCP reno RTT is computed using coarse-grained timer but in TCP vegas RTT is computed using fine-grained timer.

Three techniques that Vegas employs to increase throughput and decrease losses
1. New retransmission Mechanism
2. Congestion Avoidance Mechanism
3. Modified slow-start Mechanism

### New retransmission Mechanism
Reno uses two mechanisms to detect packet loss - one is Fast Retransmit and the other is timeout. According to Fast Retransmit whenever we get 3 duplicate acknowledgement then that means a packet loss, so we need to retransmit the relevant packet and enter fast recovery. While in case of timeout, in addition to retansmission of packet  we reset the cwnd value and enter slow-start mechanism.<br><br>
Like Reno, Vegas adapts the same behavior in case of timeout but instead of Fast Retransmit it follows a entirely different approach. Vegas can retransmit a packet after getting the first or second duplicate ACK instead of waiting for the third duplicate ACK. Vegas records the clock time when a particular packet is sent. So, whenever a duplicate ACK is received, vegas calculates the difference between the current time ( the time when a duplicate ACK is received) and the time when the relevant packet is sent, and the packet is retransmitted if this difference is greater than the timeout value for that particular packet. After a retransmission whenever a first or second new ACK is received, vegas again checks if the time since the packets are sent have become greater than the timeout value then retransmit those packets.<br><br>

### Congestion Avoidance Mechanism
Let BaseRTT to be the RTT of a segment when the connection is not congested. [commonly it is the RTT of the first segment sent by the connection].If we assume that we are not overflowing the connection, then the expected throughput is given by: <br> `Expected = WindowSize/BaseRTT` ,where the windowSize is the size of current congestion window [equal to number of bytes in transmit]. <br><br>
Vegas also calculates the current Actual sending rate.This is done by recording the sending time for a distinguished
segment, recording how many bytes are transmitted between the time that segment is sent and its acknowledgment is
received, computing the RTT for the distinguished segment when its acknowledgment arrives, and dividing the number of
bytes transmitted by the sample RTT. This calculation is done once per round-trip time. <br><br>
By comparing Expected with Actual sending rate vegas will adjust it's window.We will have `Diff = Expected - Actual`,where the Diff is positive or zero by definition.Also we define two thresholds, `α < β` roughly corresponding to having too little and too much extra data in the network, respectively. When `Diff < α` , Vegas increases the congestion window linearly during the next RTT, and when `Diff > β` ,Vegas decreases the congestion window linearly during the next RTT. Vegas leaves the congestion window unchanged when `α< Diff < β`.<br><br>

### Modified Slow-Start Mechanism
In slow-start strategy the congestion window size is doubled every RTT. Vegas improves the slow-start strategy by reducing the doubling of the congestion window size to every two RTT. After every intermediate RTT, it compares expected and actual sending rates. If the rates decrease by a router buffer, then Vegas stops the exponential increase and uses linear increase in congestion window size. This strategy can still make sure that as much bandwidth as possible is used, but not too much that the network becomes congested so quickly.<br> 
  
