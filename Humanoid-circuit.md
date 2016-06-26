INTRODUCTION

Pre-requisites: Basic Knowledge of Eagle Software.
To know how to get started with Eagle we suggest you to go through this page. You can refer to [Jeremy Blum](https://www.youtube.com/watch?v=1AXwjZoyNno&list=PLir_96O_k3kmHN3q-WX2HuqpN327c4vkD) tutorials on youtube. 

The circuit is the heart of a Humanoid. We preferred to design a customized PCB to power up the Humanoid. The circuit was made in Eagle Software.

POWER SOURCE

The main source of power supply is a Lithium Polonium(Lipo) Battery. We used a 2200mAh, 3S, 
20C Lipo battery. To know more about lipos, visit this page.
Generally, a higher mAh battery weighs more and since the robot should be as light as possible, we used a 2200mAh. This mAh and discharge rating perfectly fulfills our requirements. Each motor(herculex drs0101 and drs0201) draws a current of ≈1A at stall torque conditions. The robot comprises of 20motors (20 DoF) and the total current drawn will be (20motors)*(1A)=20A in the worst possible case (when all the motors are extremely loaded, which is rare). The lipo can safely discharge (20C)*(2.2Ah)=44A of current in one hour and can easily supply the required current to the motors. Herculex motors can be subjected to a voltage range of 7.4-12V. We use a 3S(for ≈12V output) battery for this purpose. The reason why we did not use 2S lipo is because it would exactly provide (2S)*(3.7V)=7.4V and as the battery discharges, the voltage levels will go down and the motor would not get the required voltage to run.

PROCESSOR 

Since the robot requires fast and real-time processing, a good processor is used. fit-PC2i is a miniature fanless PC based on Atom CPU. It is extremely small and extremely energy efficient, but still packs the full set of PC features. It has the following features.    
Intel Atom Z5xx CPU 1.1 – 1.6 GHz
Miniature dimensions – 101 x 115 x 27 mm
Idle power consumption of 5W, 8W under load.                 
Up to 2 GB RAM soldered on-board
Internal 2.5″ SATA HDD / SSD
Dual Gbit Ethernet and a serial port in fit-PC2i

MICROCONTROLLER

A microcontroller is a small, inexpensive computer, usually used for sensing input from the real world and controlling devices based on that input. Microcontrollers are easy to use with simple sensors and output devices, and they can communicate with computers fairly simply as well.
We have used the Tiva™ C Series TM4C123G LaunchPad.

