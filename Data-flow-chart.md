# Data flow of DLSim

![alt text](https://github.com/asu-trans-ai-lab/DLSim/blob/main/media/DLSIM_Data_Flow_Chart.jpeg)

Fig.1: Flow chart of DLSim

DLSim consists of 6 main modules as follows:

# 1. Input data module

DLSim uses different types of input data depends on desired simulation type which include static or static+dynamic. If users want to use only static mode which include user equilibrium assignment mode, they should present the files in the blocks **a** and **b**.

## a. Network data

Network data block has 2 main input files as node.csv, link.csv.

## b. Demand and setting data

Demand and setting data block has 2 main input files as demand.csv, settings.csv.

## c1. Scenario

Scenario data block has 3 main input files as work zone, incident, information.

## c2. Signal timing

Signal timing data block has 2 main input files as cycle time, green time.

# 2. Routing Module

## d. Static routing

(macroscopic) routing module -> static MOE files as the model based estimates
outing module -> static MOE files
static_link_performance is generated VDF based estimates
first stage: static VDF based estimates as initial values for travel time 
 + LR price based modifications 
  
### Fluid queue-based VDF for travel time estimation


### Label correcting algorithm for finding shortest path


### Column pool-based traffic assignment


## e. Dynamic routing

assignment_mode = dta: (macroscopic) routing module -> (mesoscopic) simulation module 
(mesoscopic) simulation module -> dynamic MOE files as simulation based estimates 
dynamic_link_performance is generated from the meso simulation 
second stage: 
for VMS and real time information users, consider additional LR price based modifications in the second stage routing before simulation 

### Road resource constraint-based price and credit

### Space-time-state-based dynamic programming

### Trip chaining and VRP with multiple activity locations


**Key point: Understand the connection and recognize potential inconsistency between different resolutions **
**Needs for using internally consistent VDF such as fluid queue based VDF**




run iteratively through VDF for estimating travel time for the entire analysis period 
--> generate the static link_performance file, 
--> generate VDF based estimated travel time in path_flow.csv
--> generate OD-level VDF based travel time in accessibility.csv

# 3. Traffic flow modelling module 

## f1. Spatial queue


## f2. Kinematic wave

## f3. Simplified car following

## f4. Multiresolution moving block



insider simulator 
  for VMS and real time information users, consider additional simulated travel time from the queueing 

for each simulation time interval

end for

--> generates the dynamic link_performance file 
--> generate averaged simulated travel time in path_flow.csv
--> genenate the experienced path-level travel time for individual vehicles in agent.csv
--> generate the experienced link-level time sequences for individual vehicles in trajectory.csv

# 4. Simulation module

## g. Traffic mesh net-based mesosopic traffic simulator

macroscopic process
use modified travel time in VDF based routing 

mesoscopic process
reduced time-dependent outflow capacity in the queue-based simulation

# 5. Output module:

## h. Static result

### h1. static_link_performance.csv

### h2. path_flow.csv

### h3. accesibility.csv

## i. Dynamic result

### i1. dynamic_link_performance.csv

### i2. path_flow.csv(dynamic)

### i3. agent.csv

### i4. trajectory.csv

# 6. Visualization and data exchange module:

## j. NeXTA
reads static and dynamic files
static MOE is displayed as text through the configuration tool, link volume and speed visualized at time = 0 
dynamic MOE is displayed through dynamic MOE dialog, link volume, speed and density, visualized at time > 0 during 24-hour horizon

## k. CAV-API
Macroscopic-level data exchanges 
 link-based static signal timing data based cycle time, green time for each analysis period 
 link-based static capacity, perceived travel time for routing through LR prices and credit on entire analysis period 
 route suggestions for each OD pair for different agent types (e.g. sov, hov, trucks)

Mesoscopic-level data exchanges:  
 link-based dynamic capacity, signal timing data for each second/min
 route suggestions for each OD pair, information classes, individual vehicles




