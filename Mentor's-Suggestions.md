## Suggestions from the mentor
### Following suggestion were made by mentor:
* Look into the linux code for TCP Vegas.
* Look into the ns-3 code for TCP Vegas.
* Try running gfc-dumbbell topology on both ns-3 and linux stack and try to overlap their graphs for cwnd [congestion 
   window] and queue.

#### This were the suggestion's made by mentor when we were not getting queue graph for ns-3 stack in gfc-dumbbell topology:
* Sender to router, router to router and router to receiver bandwidth = 150Mbps<br>
  Fack Disabled <br>
  Results : The cwnd graphs followed the same pattern for both linux and ns3 were matching in the stable state. The Queue traces generated for ns3 simulation gave zero queue size build up. For linux simulation queue traces value were obtained.  

* Sender to router and router to receiver bandwith = 10Mbps <br>
  Router1 to Router2 bandwidth = 1 Mbps <br>
  Fack Disabled <br>
  Reason: 150 Mbps is a very large value and 5 senders with TCP as TCP Vegas are not enough to create congestion and also 
  TCP Vegas will not give the expected behaviour. That configuration will work for Data Center TCP but not for TCP Vegas.<br>
  Results: The queue traces were zero in both but cwnd for ns3 became constant within 1 second whereas in linux it reached the stable state only after 6 seconds.  <br>

* Router1 to Router2:  Bandwith = 1Mbps <br>
  Delay = 50ms <br>
  End Hosts to Router: <br>
  Bandwith = 10Mbps <br>
  Delay = Same as before <br>
  Fack Disabled <br>
  Result: In this configuration the queue length for both the stacks is almost 0 and initial behavior of congestion window is also overlapping.<br>
  

* Router1 to Router2: Bandwidth = 200Kbps <br>
  Delay = 50ms  <br>
  End Hosts to Router: Bandwith = 10Mbps  <br>
  Delay = Same as before  <br>
  Fack disabled   <br>
  Results: The value of queue traces were generated in linux but in ns3 it still remained zero. The graphs also did not 
  overlap with each other and were too different in terms of pattern and magnitude. <br>

* Router1 to Router2: Bandwidth = 200Kbps  <br>
  Delay = 50ms  <br>
  End Hosts to Router: Bandwith = 1Mbps  <br>
  Delay = Same as before  <br>
  DSACK,Fack disabled  <br>
  Results: The value of queue traces were generated in linux at later stage stable to 70.
