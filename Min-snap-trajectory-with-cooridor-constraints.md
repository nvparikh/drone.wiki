Objective:-
Minimum snap trajectories with corridor constraints.
Reference:- http://www-personal.acfr.usyd.edu.au/spns/cdm/papers/Mellinger.pdf
Code reference:-  coursera video lecture upenn, assignment 3.
- run the simulation via command "runsim"
- waypoints are there in "runsim"
- trajectory related parameters are in file "traj_generator.m"
- simulation time can be adjusted from "simulation_3d.m"

Attempt 1:-
- Minimum snap trajectories were generated successfully without corridor constraints.
- They were generated without using fmincon and with using fmincon
- In order to generate it without fmincon the no. of boundary constraints must be equal to no. of parameters so that we 
can inverse the params = (A)-1*b, A = [](polynomial_degree+1, no. of segmements), b= constraint values, positions at segment time.
- Using fmincon, we only satisfy minimum continuity constraints such as same position, velocity and acceleration.
- The corridor constraints implementation is wrong and will be corrected in approach 2.
-----------------
Learnings:
-----------------------
Previously implemented corridor constraints are not actually corridor constraints and are more of 
time based constraints which enforces that the quadcopter should have 
traversed expected |amount of distance| within given time. It basically tries to influence its
speed and acceleration thats why fmincon is unable to converge since equality and non-equality 
constraints both are influencing the speed and its higher derivatives.

for ex:- the constraints are based on graph of <x,t> that we should have traversed certain x at certain t.
its not based on spatial corridor of <x,y,z>-<x',y',z'>. 
- Draw a straight line from <x,y,z>-<x',y',z'>
- anywhere on this straight line which corridor width (CW) is valid position.
- However, if its time based <x,t> even if we are on the same position <x0,y0,z0>, previous 
constraints <x0,t>, 0<t<Inf, will invalidate that position since both x and t are not increasing linearly.

The previous implementation is based on following calculations
![google-photos 92@gmail.com GITHUB album Dec 15 image](https://photos.app.goo.gl/p2MWRtPDQfwMnmLU7)
------------------------------------------------------------

Attempt 2:-


