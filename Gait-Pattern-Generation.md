#Gait Pattern Generation #
Gait is the pattern of the movement of the limbs. Gait pattern generation of humanoid  is nothing but generating the trajectories of the limbs in order to implement the gait. The trajectories are used in calculating the angles of the motors using inverse kinematics.
In designing these gaits we used the following constraints:

##Constraints: #

1)The foot of the robot should always be parallel to the ground.
2)There is a knee flexion in the initial gait of the robot. This is because when the robot stands straight and it tries to walk , as the swing leg lifts its legs to walk it is lifted off the ground in a circular fashion and its not possible for the robot  to put its leg forward and work. And the other reason for knee flexion is  that the COM of the robot is at a lesser height which makes it more stable. 
3)The vertical swing of COM  and hip is assumed to be zero. 

###Static Walking: #

         The static walking of the robot means that the COM of the robot always lies in the supporting polygon.
 In the double support phase , the polygon formed by both the feet together forms the support polygon and in a single support phase, the area covered by stance foot is  defined as the support polygon. From the front view during the swing phase , the humanoid bends towards the stance leg which makes the COM of the humanoid  lie inside the foot of stance leg.

##DSP and SSP Phases:   #

      The stride length of a robot  includes stance phase and swing phase of a single leg. 
Here we will solve the whole kinematics for the stance phase. Since we considered our robot  to be LIPM (Linear Inverted Pendulum Model) which is applicable to the stance phase of the walking gait.
 The whole walking gait cycle can be divided into four parts  say dsp1, ssp1, dsp2, ssp2.
dsp1 (double support phase of right leg) : In this phase, the robot shifts its COM onto the foot of its right foot.
ssp1 (single support phase of right leg) : In this phase, the robot's stance foot (right leg foot ) is at x=0 and the                           swing leg (left leg) completes a swing of a step length.
dsp2 (double support phase of left leg)  : In this phase, the robot's COM is shifted onto to left foot.
ssp2 (single support phase of left leg)  : In this phase, the stance foot (left foot ) is at x=75mm  and the swing leg completes a swing of a step length.
The stance phase and swing phase are seen in correspondence with a single  leg of the robot.
Stance Phase: This includes dsp1, ssp1 and dsp2 phases of the walking gait cycle.
Swing Phase : This includes the ssp2 of the walking gait cycle.

##Time period Of Walking Gait Cycle (T) : #

         The time period of the stance phase is same as half of the time period (Tpend) of the linear inverted pendulum.  
Time period of ssp   =  Time period of Swing phase = Tssp1=Tssp2=0.9Tstance
Time period of dsp=Tdsp1=Tdsp2=0.05Tstance
Time period of stance phase =Tdsp1+Tdsp2+Tssp1=0.05Tstance+0.9Tstance+0.05Tstance=Tstance=0.5Tpend
T=Tstance +Tswing=Tstance+0.9Tstance=1.9Tstance
Tstance % = (1Tstance/1.9Tstance)*100=52%
Tswing %= 48%

## Trajectories Generation:   # 
##  Hip Trajectories #

From the Linear Inverted Pendulum Model, it was inferred that the maximum inclination of stance leg, when seen along the Coronal Plane is 8.93 degrees. Taking the point of contact of stance foot with the ground to be the origin , the stance hip trajectory was found using simple geometry.By dividing the time period into hundred small intervals , the stance hip trajectory was plotted using the method of spline interpolation as follows :-

X coordinate of stance hip : x_hip_stance=hip_height * cos (theta)    
Z  coordinate of stance hip :z_hip=hip_height *sin (theta)    
Where theta denotes the inclination of stance leg with the vertical     
Thus x-coordinates of stance hip range from -33.14 to 33.14 (mm) 
The step length as calculated from the LIPM is 75 mm. 
The pitch angles of all joints are same at the instant of start of stance  phase for swing leg and at the start of swing phase of stance leg. Thus we can calculate the maximum distance of separation between two hips as seen in top view which comes out to be 8.72mm .
 From this, we can know the angle between the two hips made with the vertical in top view. This angle is mere 6.756 degrees. 
As the maximum angle between two hips is 6.756 degree, using this the swing hip trajectory is found out using simple geometry.     
X coordinate of swing hip trajectory : x_hip = x_hip_stance + 74*sin(delta)      
Z coordinate of swing hip trajectory : Same as z coordinate of stance hip.     
Where delta denotes the range of angles obtained by taking the maximum hip inclination on both the sides .      

Thus swing hip and stance hip trajectories were generated.  

![alt text](Pictures/stance hip.png "Title")

![alt text](Pictures/swing hip.png "Title")       

During walking , the COM shifts its position from center to stance leg and then back to center and this pattern repeats itself when swing leg becomes stance leg. Accordingly, there is a corresponding lateral shift in the positions of swing hip and stance hip which can be observed in the top view. When seen in front view the maximum angle made by the COM with the vertical (when it is shifted maximum to the stance leg side) is 8.865 degree .Thus the plot of shift of COM in top view is generated geometrically using this value of angle.

![alt text](Pictures/topview.png "Title")   

##2)Foot Trajectories : #
   
###Stance Foot  #

       During the whole stance period, the stance foot will be at x=0 according to the 'N' reference frame. 

###Swing Foot:  #
During the dsp1, the swing foot at  x=-75, (half of the step length behind the stance foot).

During the ssp phase, the swing foot travels along the trajectory and in the dsp2 phase it is at x=75
(half of the step length in front of stance foot).

Swing Foot Trajectory in its ssp phase: 
### Gaussian Curve:   #
          The Gaussian curve is much smoother (the slope is much finer) than the general sine curve. This makes the torques applied during the pickup and land off of the swing leg.
During the dsp1 , the stance and swing legs cover 5% of their trajectories and during the SSP phase, they cover 90% of their trajectories and the remaining   5%  trajectories in the dsp2. 
![alt text](https://github.com/IVLABS/HuroCup/blob/master/%2BAngles/swingfoot_traj.jpg "Title")   
## Inverse Kinematics for pitch angles: #
      As we determined the trajectories of the swing leg and stance leg in the stance phase, the pitch angles of the motors can be calculated using the transformation matrix.
Transformation matrix =
[ -sin(t1 + t2 + t3),         -cos(t1 + t2 + t3),    0,           - 93.0*sin(t1 + t2) - 93.0*sin(t1)]
[                  0,                          0, -1.0,                                            0]                                                   
[  cos(t1 + t2 + t3),     -1.0*sin(t1 + t2 + t3),    0,      93.0*cos(t1 + t2) + 93.0*cos(t1) + 67/2]
[                  0,                          0,    0,                                          1.0]
 
     The last column of the above matrix is equated to the (x,y,z) of the hip of the leg with respect to the foot frame, in this way:
 - 93.0*sin(t1 + t2) - 93.0*sin(t1)=-foot_x+hip_x
93.0*cos(t1 + t2) + 93.0*cos(t1) + 67/2=-foot_z+hip_z

## Calculating roll angles for stance foot motor   
In order to calculate roll angle for the foot, let us consider the front view of the biped.
For proper balancing, the CoM must be above the stance leg foot with a slight error in either direction.
For simplicity ,let us consider it to be exactly above the stance leg foot.    
Therefore from geometry,   
tan(θmax⁡)=w/L,   
Thus we got the maximum roll angle for stance foot.   
The values would be varying from - θmax to + θmax in specific time period T which is total stride time.
Assuming the distribution to be sinusoidal, we get    
θ(t)=θmax⁡ sin⁡(2*t*π)

