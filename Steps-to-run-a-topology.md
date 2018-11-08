* Unzip the gfc-dumbbell folder
* copy the files in the respective directory as following
1. Copy the dce-gfc-dumbbell.cc in the ns-3-dce/example folder and edit the wscript.
2. Copy gfc_dumbbell_parse_cwnd_v2.py and gfc_dumbbell_versus.py in ns-3-dce/utils folder.
3. Copy PlotScripts-gfc-dumbbell folder in ns-3-dce folder.
4. Run ./waf "--run dce-gfc-dumbbell --stack = linux" command in ns-3-dce directory to compile the code in linux stack.
4. Run ./waf "--run dce-gfc-dumbbell --stack = ns3" command in ns-3-dce directory to compile the code in ns3 stack.
5. After successfully running the example, a results folder will be created. This folder will contain a folder named gfc- 
   dumbbell. This folder contains all the results named according to the start date and time of the simulation.
