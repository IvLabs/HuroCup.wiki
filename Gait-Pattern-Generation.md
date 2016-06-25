##  Analysis of Hip Inclination #

From the Linear Inverted Pendulum Model, it was inferred that the maximum inclination of stance leg when seen in side view is 8.93 degrees. Taking the point of contact of foot with the ground to be the origin , the stance hip trajectory was found using simple geometry. The vertical swing of COM  and hip is assumed to be zero . By dividing the time period into hundred small intervals , the stance hip trajectory was plotted using the method of sline interpolation as follows :-

X coordinate of stance hip : x_hip_stance=hip_height * cos (theta)    
Z  coordinate of stance hip :z_hip=hip_height *sin (theta)    
Where theta denotes the inclination of stance leg with the vertical     
Thus x-coordinates of stance hip range from -33.14 to 33.14 (mm)    
  
The step length as calculated from the LIPM is 75 mm. The pitch angles of all joints are same at the instant of start of stance  phase for swing leg and at the start of swing phase of stance leg. Thus we can calculate the maximum distance of separation between two hips as seen in top view which comes out to be 8.72mm . From this we can know the angle between two hips made with the vertical in top view. This angle is mere 6.756 degree. This  value, being very small can be neglected for human walking.    
As the maximum angle between two hips is 6.756 degree, using this the swing hip trajectory is found out using simple geometry.     
X coordinate of swing hip trajectory : x_hip = x_hip_stance + 74*sin(delta)      
Z coordinate of swing hip trajectory : Same as z coordinate of stance hip.     
Where delta denotes the range of angles obtained by taking the maximum hip inclination on both the sides .      

Thus swing hip and stance hip trajectories were generated and plotted in top view.