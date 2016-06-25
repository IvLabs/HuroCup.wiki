####Kinematic Problem of Swayat
The forward kinematics problem is to define a mapping from the joint space of the robot
to the three-dimensional space with respect to any base coordinate frame. Despite the 20 DOF, the forward kinematics problem can be easily decomposed because five independent kinematic chains (the head, the two arms and two legs). Each of these solutions provides the exact point (position and orientation) in the three-dimensional space with respect to any base coordinate frame of any end effector along the corresponding kinematic joint. These solutions can be combined to obtain a solution for a bigger kinematic chain formed by any combination of the five independent chains (e.g. the kinematic chain from the right foot to the head or the kinematic chain from the left foot to the right hand). Apart from the ability to locate the exact position and orientation of any end effector of the robot, it provides the means to calculate the center of mass of the robot for the current configuration, which is most-needed for balancing.

####Local and World Frames

Swayat is a 20DoF mechanism with twenty Herkulex servo motors. Each of the legs contains six motors, each arm three motors and remaining two motors to actuate the pitch and the yaw motions of head. Each of these twenty motors has a single axis of rotation, so coordinate systems must be defined to describe the relative orientation between links. In Figure the axes of rotations for the joints are shown as red arrows. These directions were chosen based on the positive rotational directions in hardware to ease the transformation from model to implementation. 
![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/Frames.png?raw=true)

A front view of DARwIn-OP is shown on the left, and a side view is shown on the right. The global inertial coordinate frame is named the N frame and is also shown in the diagram. When referring to a direction for walking throughout this paper, the N frame is the coordinate system being referenced unless otherwise stated. For example, walking forward is walking in the positive X direction. Also, the N frame is located on the ground, directly between the feet in the y direction, and in the middle of the feet in the x direction. The position of the N frame is important in defining the reference trajectories for the CoM and the swing foot.

####Forward Kinematics Equation
Forward kinematics for each chain of the Swayat robot is a transformation that maps a point from the frame of the last joint to the base frame. Using the DH Parameters, we define the transformation matrices that transforms points from one frame to another. Equations are defined to arrive at each frame separately from the base frame and then from the World Frame. 

![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/DH%20Parameters.JPG?raw=true)

The transformation matrix can be obtained from the DH parameters using the following formulation:

![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/DH%20Parameters%20mat.JPG?raw=true)

Hence, an affine transformation matrix between any two frames can be found by multiplying the transformation matrix mapping from one frame to another and finally to the world frame.

![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/transformation.JPG?raw=true)

The co-ordinates of any point in local frame can be found in the world frame by simply multiplying the Transformation matrix mapping from that local frame (World Ti) to the co-ordinates in local frame [x y z 1].

![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/transformation2.JPG?raw=true)

[x y z 1] refers any point of interest (CoM of local frame links, end effector point, etc.) in a local frame. 

The CoM co-ordinates of associate joints in local frame can be found in world frame using above formulation. The following cell sheet notes the local co-ordinates of CoM of associate joints.
![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/Mass%20Matrix.JPG?raw=true)

Hence, for any configuration of links the CoM of the system can be computed as,
![](https://github.com/IVLABS/HuroCup/blob/master/Wiki/images.png?raw=true)
