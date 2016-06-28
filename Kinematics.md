#### Definition ####
KINEMATICS is the branch of classical mechanics which describes the motion of points, objects, and systems of objects without consideration of the masses of those objects nor the forces that may have caused the motion (OR) simply stated, it is the study of the motion of a body without considering the body's mass. 
#### Key Terms: ####
###### Degrees of freedom: ######
Degree of freedom (DOF) of a mechanical system is the number of independent parameters that define its configuration. A rigid object in 3D space is free to be translated along or rotated about the co-ordinate axes-x, y, z. For ex. say an object's translation along and rotation about the x axis is x1 and alpha(roll), about the y axis is y1 and beta(pitch), about the z axis is z1 and gamma(yaw). The parameters x1,y1,z1, alpha, beta, gamma fully describe the object's position and orientation. We can in turn say that, the object is free to position/align itself in space in any manner, where these parameters are the only constraints. In other words, the object has six degrees of freedom.
###### Joints: Revolute and Prismatic ######
A joint, unlike a free body can either rotate about an axis or translate along one. The (DOF) for a joint thus reduces from six to just one. Each new joint in a robotic system (manipulator) has one DOF and defines a particular frame in the joint space. When the freedom is of rotation about one of the axes, it is called a revolute joint whereas a prismatic joint has a freedom of translation.
###### Forward/Inverse Kinematics ######
The forward kinematics problem is to determine the position and orientation of the end-effector, given the values for the joint variables of the robot. The joint variables are the angles between the links in the case of revolute
or rotational joints, and the link extension in the case of prismatic or sliding joints. On the other hand, the Inverse kinematics problem determines values for the joint variables that achieve a desired position and orientation for the end-effector of the robot.
###### Redundancy ######

###### Singularity ######
###### Affine Transformations ######
###### Translation ######
###### Rotation ######
####  ####