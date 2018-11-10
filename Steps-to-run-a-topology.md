* Unzip the gfc-dumbbell folder
* copy the files in the respective directory as following
1. Copy the dce-gfc-dumbbell.cc in the ns-3-dce/example folder and edit the wscript.
2. Copy gfc_dumbbell_parse_cwnd_v2.py and gfc_dumbbell_versus.py in ns-3-dce/utils folder.
3. Copy PlotScripts-gfc-dumbbell folder in ns-3-dce folder.
4. Run `./waf --run dce-gfc-dumbbell --stack = linux` command in ns-3-dce directory to compile the code in linux stack.
4. Run `./waf --run dce-gfc-dumbbell --stack = ns3` command in ns-3-dce directory to compile the code in ns3 stack.
5. After successfully running the example, a results folder will be created. This folder will contain a folder named gfc- 
   dumbbell. This folder contains all the results named according to the start date and time of the simulation.
6. Now for getting graphs for linux stack for cwnd and queue,go to utils directory,open terminal there and run 
   `python gfc_dumbbell_versus.py` and `python gfc_dumbbell_parse_cwnd_v2.py` commands there,A folder will be created in 
    results/gfc-dumbell naming cwnd. We can see then get the graphs of linux-cwnd by plotting using linux-plotscript- 
    gfcdumbbelll.Similarly we can also plot queue size graph. 
7. Similarily we can run for ns-3 stack.

