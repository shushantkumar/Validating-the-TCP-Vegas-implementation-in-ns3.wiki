### Here are the differences we found by observing the ns-3 and linux code for TCP Vegas:
* Modified Slow Start of the TCP Vegas not implemented both in linux and ns3.<br>
   According to the TCP vegas, in slow start the congestion window increases every other RTT but it is not followed in 
   either linux or ns3 implementation of TCP Vegas. In both case, the congestion window increases in every RTT just like 
   Reno.

* Linux implementation contained given below chunk of code whose equivalent code was not found in ns3 implementation of TCP Vegas.  
The line 271 of the Linux implementation of TCP Vegas contains the following lines of   code: <br>
                 
 			if (tp->snd_cwnd < 2)  
		                tp->snd_cwnd = 2; 
			else if (tp->snd_cwnd > tp->snd_cwnd_clamp) 
				tp->snd_cwnd = tp->snd_cwnd_clamp;  

The equivalent of the above mentioned piece of code in ns3 implementation of TCP vegas was missing.


       `
                

  	

