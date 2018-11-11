### Here are the differences we found by observing the ns-3 and linux code for TCP Vegas:
* Modified Slow Start of the TCP Vegas not implemented both in linux and ns3.<br>
   According to the TCP vegas, in slow start the congestion window increases every other RTT but it is not followed in 
   either linux or ns3 implementation of TCP Vegas. In both case, the congestion window increases in every RTT just like 
   Reno.


