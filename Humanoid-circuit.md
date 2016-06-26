# **1. INTRODUCTION**

Pre-requisites: Basic Knowledge of Eagle Software.
To know how to get started with Eagle we suggest you to go through this page. You can refer to [Jeremy Blum](https://www.youtube.com/watch?v=1AXwjZoyNno&list=PLir_96O_k3kmHN3q-WX2HuqpN327c4vkD) tutorials on youtube. 

The circuit is the heart of a Humanoid. We preferred to design a customized PCB to power up the Humanoid. The circuit was made in Eagle Software.

# **2. PROCESSOR** 

Since the robot requires fast and real-time processing, a good processor is used. fit-PC2i is a miniature fanless PC based on Atom CPU. It is extremely small and extremely energy efficient, but still packs the full set of PC features. It has the following features.    
Intel Atom Z5xx CPU 1.1 – 1.6 GHz
Miniature dimensions – 101 x 115 x 27 mm
Idle power consumption of 5W, 8W under load.                 
Up to 2 GB RAM soldered on-board
Internal 2.5″ SATA HDD / SSD
Dual Gbit Ethernet and a serial port in fit-PC2i

# **3. MICROCONTROLLER**

A microcontroller is a small, inexpensive computer, usually used for sensing input from the real world and controlling devices based on that input. Microcontrollers are easy to use with simple sensors and output devices, and they can communicate with computers fairly simply as well.
We have used the Tiva™ C Series TM4C123G LaunchPad.

# **4. IMU**
# **5. FORCE SENSOR**
# **6. CAMERA**

# **7. PCB**

## 7.1. Power Supply

Let us go step by step..

The main source of power supply is a Lithium Polonium(Lipo) Battery. We used a 2200mAh, 3S, 
20C Lipo battery. To know more about lipos, visit this page.
Generally, a higher mAh battery weighs more and since the robot should be as light as possible, we used a 2200mAh. This mAh and discharge rating perfectly fulfills our requirements. Each motor(herculex drs0101 and drs0201) draws a current of ≈1A at stall torque conditions. The robot comprises of 20motors (20 DoF) and the total current drawn will be (20motors)\*(1A)=20A in the worst possible case (when all the motors are extremely loaded, which is rare). The lipo can safely discharge (20C)\*(2.2Ah)=44A of current in one hour and can easily supply the required current to the motors. Herculex motors can be subjected to a voltage range of 7.4-12V. We use a 3S(for ≈12V output) battery for this purpose. The reason why we did not use 2S lipo is because it would exactly provide (2S)*(3.7V)=7.4V and as the battery discharges, the voltage levels will go down and the motor would not get the required voltage to run.

The 3S lipo battery used, should ideally give 12V DC supply. But in practice flickering voltage ripples are observed. The lipo may also discharge excessively to meet the demands of the Load. To overcome the above stated problems, a Lipo protection circuit is designed.
###Overcurrent/reverse current protection
A 20A fuse is used to prevent excessive discharge of lipo. 
An N-channel mosfet (CSD18503KCS) was used as a switch to avoid reverse current flow. 
An electrolytic capacitor is used to reduce the voltage ripples.
A 12V zener diode is used as a voltage regulator.
An LED is used as an indicator of power supply.
###Discharge Protection
The 3S Lipo battery consists of three 3.7V lipo cells in series. In order to make sure that one cell doesn’t discharge more than another cell, we check the voltages continuously across every cell. This is made possible by reading the ADC values across each cell. To Know more about discharge protection visit this page. 
Since we have used Tiva, it takes an input of 3.3V. So it can’t take an input voltage in the range of 3.2V to 4.2V. So we scale down the voltage in the ratio 2:1, 4:1 and 8:1 for first, second and third cells respectively.

## 7.2. Fitpc Input
Fitpc can take an input between 10-12V. Here we supply 12V regulated supply to the fitpc.

## 7.3. Motor control

The Herculex motors follows a full duplex asynchronous communication protocol. Each motor is assigned a unique ID for distinction of each herculex when several herculex are linked to one bus. By giving IDs to motors, Main Controller can control only the Herculex that you want to control. This allows the fitpc to communicate with the servos in the network by sending a request packet(data-angles) and receiving ACK packet(feedback) back from them.

Since the motor must be controlled programmatically, we connected the motors to a GPIO pin of tiva via a switching circuitry. 

**_Switching circuitry_**

It mainly consists of a BJT and a p-channel mosfet. In the mosfet, the source terminal is connected to 12V and the load(motors) is connected between the drain terminal and ground. The  mosfet will be in ‘ON’ state if Vgs is negative(gate voltage < source voltage) and is lesser than Vth(a negative value for p-channel mosfet) and will be in the ‘OFF’ state if Vgs(gate voltage > source voltage) is greater than Vth(i.e if Vgs is less negative or positive when compared to Vth). We use a BJT as switch to give the desired voltage input to the gate terminal in order to drive the mosfet in ON/OFF state. BJTs are much more suitable than MOSFETs for driving low-power devices from MCUs. MOSFETs are better for high-power applications. 
Here we have used a common emitter n-p-n transistor, where the tiva GPIO is connected to the base terminal. The load is connected between 12V supply and the collector terminal. Here, the mosfet circuitry is the load and we need to switch it ON/OFF. Hence the collector terminal goes to the gate terminal of the mosfet. 
If the GPIO has a logic level ‘LOW’, the transistor will be in “cut-off region” or “OFF mode”. Thus the mosfet will also be in the ‘OFF’ state.
If the GPIO has a logic level ‘HIGH’, the transistor will be in “saturation region” or “ONmode” . Thus the mosfet will also be in the ‘ON’ state.

Now, one question arises.. 
Why didn’t we directly control the gate terminal of the MOSFET with a GPIO pin of tiva and use an n-channel mosfet?
Case 1: When the load is connected between 12V and the drain, and the source is connected   
              to ground.
              In this case, when the mosfet is in the ‘OFF’ mode, the ground line is cut and the  
              disconnected motor coil acts like a current source building whatever voltage(back emf) is 
              necessary to keep the original current flowing. Since this current now has no path to flow 
              (as ground line is cut), it may burn the motor coils thus damaging it.
                        
Case 2: When the load is connected between source and ground, and the drain is connected   
              to 12V. 
              In this case, when the mosfet is in the ‘ON’ mode, mosfet acts like a closed circuit and the    
              12V connected to drain appears on the source terminal. This makes Vgs negative (gate
              voltage would either be 0V or 3.3V, which will be given by tiva. In both cases Vgs will
              be negative). To make Vgs positive Vg should be greater than Vs(=12V) and we do not
              have a supply greater than 12V.

The motors are powered as soon as the absolute value of gate voltage exceeds the threshold voltage, described in the mosfet datasheet. The load(motors) is connected between drain terminal of the mosfet and ground. When the mosfet is in ‘ON’ state, 12V supply line from the source terminal appears on drain terminal. This power line from drain is connected in parallel to a group of seven sets of motors and each set consisting of three motors connected in daisy chain(parallel connection). Here, we have connected not more than three motors in daisy chain because as the load increases the voltage across the battery keeps on decreasing. 

VOILA! We’re done with this block of the circuit.




