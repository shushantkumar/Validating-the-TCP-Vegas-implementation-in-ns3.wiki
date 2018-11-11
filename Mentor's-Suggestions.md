## Suggestions from the mentor
### Following suggestion were made by mentor:
* Look into the linux code for TCP Vegas.
* Look into the ns-3 code for TCP Vegas.
* Try running gfc-dumbbell topology on both ns-3 and linux stack and try to overlap their graphs for cwnd [congestion 
   window] and queue.

#### This were the suggestion's made by mentor when we were not getting queue graph for ns-3 stack in gfc-dumbbell topology:
* In this Configuration of the given dumbbell toplology , the date rate and the delay between the two routers is `150 
  Mbps` and `0.00075 ms` respectively. While the data rate between the nodes and the router is `150 Mbps` and the delay 
  between the different nodes and the router is the same as in the code provided. <br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack. <br>
  Results : The cwnd graphs followed the same pattern for both linux and ns3 were matching in the stable state. The Queue 
  traces generated for ns3 simulation gave zero queue size build up. For linux simulation queue traces value were 
  obtained. <br>
  [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration1)  

* In this Configuration of the given dumbbell toplology , the date rate and the delay between the two routers is ```1 
  Mbps``` and``` 0.00075 ms``` respectively. While the data rate between the nodes and the router is ```10 Mbps``` and the 
  delay between the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack. <br>
  Reason: 150 Mbps is a very large value and 5 senders with TCP as TCP Vegas are not enough to create congestion and also 
  TCP Vegas will not give the expected behaviour. That configuration will work for Data Center TCP but not for TCP Vegas. 
  <br>
  Results: The queue traces were zero in both but cwnd for ns3 became constant within 1 second whereas in linux it reached the stable state only after 6 seconds.  <br>
 [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration2)  

* In this Configuration of the dumbbell toplology , the date rate and the delay between the two routers is ```1 Mbps``` 
  and    ```50 ms``` respectively. While the data rate between the nodes and the router is ```10 Mbps``` and the delay 
  between the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack. <br>
  Result: In this configuration the queue length for both the stacks is almost 0 and initial behavior of congestion window is also overlapping.<br>
 [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration3)  
  
* In this Configuration of the dumbbell toplology , the date rate and the delay between the two routers is ```200 Kbps``` 
  and ```50 ms``` respectively. While the data rate between the nodes and the router is ```10 Mbps``` and the delay 
  between the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack. <br>
  Results: The value of queue traces were generated in linux but in ns3 it still remained zero. The graphs also did not 
  overlap with each other and were too different in terms of pattern and magnitude. <br>
  [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration4)  

* In this Configuration of the dumbbell toplology , the date rate and the delay between the two routers is ```200 Kbps``` 
  and ```50 ms``` respectively. While the data rate between the nodes and the router is ```1 Mbps``` and the delay between 
  the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK and DSACK, the code was executed both with linux and ns3 tcp stack. <br>
  Results: The value of queue traces were generated in linux at later stage stable to 70. <br>
  [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration5)  

* We changed value of ```diff``` in ns3 implementaion of TCP Vegas by referring to the linux implementation of TCP Vegas.<br> 
  In this Configuration of the given dumbbell toplology , the date rate and the delay between the two routers is ``` 150 
  Mbps ``` and ```0.00075 ms``` respectively. While the data rate between the nodes and the router is ```150 Mbps``` and 
  the delay between the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack. <br>
  Results:  queue traces were formed with linux stack but not with ns3 stack. <br>
  [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration6)  

* We changed value of ```diff``` in ns3 implementaion of TCP Vegas by referring to the linux implementation of TCP Vegas.<br>
  In this Configuration of the dumbbell toplology , the date rate and the delay between the two routers is ```1 Mbps``` 
  and ```50 ms``` respectively. While the data rate between the nodes and the router is ```10 Mbps``` and the delay 
  between the different nodes and the router is the same as in the code provided.<br>
  After disabling FACK, the code was executed both with linux and ns3 tcp stack.  <br>
  Results: queue traces were not formed with both linux stack and ns3 stack. <br>
  [View Graphs](https://github.com/shushantkumar/Validating-the-TCP-Vegas-implementation-in-ns3/tree/master/Configuration7)  