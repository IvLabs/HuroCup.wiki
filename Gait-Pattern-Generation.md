##  Analysis of Hip Inclination #

From the Linear Inverted Pendulum Model, it was inferred that the maximum inclination of stance leg when seen in side view is 8.93 degrees. Taking the point of contact of foot with the ground to be the origin , the stance hip trajectory was found using simple geometry. The vertical swing of COM  and hip is assumed to be zero . By dividing the time period into hundred small intervals , the stance hip trajectory was plotted using the method of sline interpolation as follows :-

X coordinate of stance hip : x_hip_stance=hip_height * cos (theta)
Z  coordinate of stance hip :z_hip=hip_height *sin (theta)

Where theta denotes the inclination of stance leg with the vertical
Thus x-coordinates of stance hip range from -33.14 to 33.14 (mm)