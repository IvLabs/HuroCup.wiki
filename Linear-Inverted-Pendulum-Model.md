
#Inverted pendulum    
##Overview
An inverted pendulum is a pendulum that has its center of mass above its pivot point.
We considered  an inverted pendulum with single degree of freedom in a plane.
A normal pendulum is stable when hanging downwards,whereas  an inverted pendulum is inherently unstable, and must be actively balanced in order to remain upright.
This can be done by   
1)applying an external  torque at pivot point    or   
2)by moving the pivot point horizontally changing the rate of rotation of a mass mounted on the pendulum on an axis parallel to the pivot axis and thereby generating a net torque on the pendulum. 
##Equation of motion
###*Euler lagrange method*
###*Euler lagrange method for Inverted Pendulum*
Consider a pendulum of mass m and length l with angular displacement θ from the vertical. From the geometry, the expressions for the kinetic and potential energies are  
K=(1/2)mv^2=(1/2)m(lθ)^2   
U=mgl(1-cosθ)    
Accordingly,



    
![Linear Inverted Pendulum Model](https://drive.google.com/drive/folders/0Bz2KzMk46eX5RUh4enpmZTRvblE)   
This is the Lagrange’s equation for LIPM.For solving two second order differential equation,we need few initial conditions,θ(0) and θ(dot)(0).   
Lets assume,at t=0,the position of pendulum is vertical,i.e. θ(0)=0.
At this point,the CoM will have some velocity v.
Balancing the forces at this point,  
mg=(mv^2)/l  
v=√gl   
w=√g/l   

This is the maximum angular velocity the CoM can have,else the bot will be unstable.    
Thus,for solving the differential equation,we can take any value of w less than than the worst case angular velocity.
 
 Solving this equation, we get values of θ for time t.Using this data the maximum angle θmax can be calculated. The equivalent length of limbs is assumed to be constant for application of LIPM.
The above data is applicable in sagittal plane. Using the LIPM, the stride period and hence the step period is calculated.    
Stride period=T=2π√(l/g)   
Stride period will be same as that of normal pendulum.
###*Calculating step length*







  



***
