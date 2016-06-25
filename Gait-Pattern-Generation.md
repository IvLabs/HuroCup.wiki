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

Thus swing hip and stance hip trajectories were generated.  

![alt text](Pictures/stance hip.png "Title")

![alt text](Pictures/swing hip.png "Title")       

During walking , the COM shifts its position from center to stance leg and then back to center and this pattern repeats itself when swing leg becomes stance leg. Accordingly there is corresponding lateral shift in the positions of swing hip and stance hip which can be observed in the top view. When seen in front view the maximum angle made by the COM with the vertical (when it is shifted maximum to the stance leg side) is 8.865 degree .Thus the plot of shift of COM in top view is generated geometrically using this value of angle.

![alt text](Pictures/topview.png "Title")   

## Calculating roll angles for stance foot motor  
In order to calculate roll angle for the foot, let us consider front view of the biped.
For proper balancing, the CoM must be above the stance leg foot with slight error in either direction.
For simplicity ,let us consider it to be exactly above the stance leg foot.    
Therefore from geometry,   
tan(θmax⁡)=w/L,   
Thus we got the maximum roll angle for stance foot.   
The values would be varying from - θmax to + θmax in specific time period T which is total stride time.
Assuming the distribution to be sinusoidal, we get    
θ(t)=θmax⁡ sin⁡(2*t*π)

