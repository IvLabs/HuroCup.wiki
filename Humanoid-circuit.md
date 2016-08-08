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

A microcontroller is a small, inexpensive computer, usually used for sensing input from the real world and controlling devices based on that input. Microcontrollers are easy to use with simple sensors and output devices, and they can communicate with computers fairly simple as well.
We have used the Tiva™ C Series TM4C123G LaunchPad.

# **4. IMU**
# **5. FORCE SENSOR**
# **6. CAMERA**

# **7. PCB**

## 7.1. Power Supply

Let us go step by step..

The main source of power supply is a Lithium Polonium(Lipo) Battery. We used a 2200mAh, 3S, 
20C Lipo battery. To know more about LIPO batteries, visit this page.
Generally, a higher mAh battery weighs more and since the robot should be as light as possible, we used a 2200mAh. This mAh and discharge rating perfectly fulfills our requirements. Each motor(HerculeX drs0101 and drs0201) draws a current of ≈0.6A at stall torque conditions. The robot comprises of 20motors (20 DoF) and the total current drawn will be (20motors)\*(0.6A)=12A in the worst possible case (when all the motors are extremely loaded, which is rare). The lipo can safely discharge (20C)\*(2.2Ah)=44A of current in one hour and can easily supply the required current to the motors. HerculeX motors can be subjected to a voltage range of 7.4-12V. We use a 3S(for ≈12V output) battery for this purpose. The reason why we did not use 2S lipo is because it would exactly provide (2S)*(3.7V)=7.4V and as the battery discharges, the voltage levels will go down and the motor would not get the required voltage to run.

The 3S lipo battery used, should ideally give 12V DC supply. But in practice, flickering voltage ripples are observed. The lipo may also discharge excessively to meet the demands of the Load. To overcome the above-stated problems, a Lipo protection circuit is designed.
###Overcurrent/Short-Circuit protection:
A 20A fuse is used to prevent excessive discharge of lipo. 
###Reverse Polarity Protection:
A P-channel MOSFET (FQP30N06L) is  used to avoid reverse polarity connections of the power supply. When the polarity of the power supply is reversed, the MOSFET acts as an open circuit 
An N-channel MOSFET can also be used but P-channel was preferred here because when N-channel MOSFET is used it cuts the lower voltage like the ground.Cutting the ground from the circuit is not at all preferred.

There is a jumper to connect a Main  Power Switch.
An electrolytic capacitor is used to reduce the ripples in the voltage.
A 12V zener diode is used as a voltage regulator. The series resistance which should be used is very less and hence neglected as that small resistance can be obtained through the tracks connected.
A LED is used as an indicator of power supply

### Discharge Protection
The 3S Lipo battery consists of three 3.7V lipo cells in series. In order to make sure that
 a)  one cell doesn't discharge more than another cell and
 b)  each cell doesn't discharge more than 3.2 volts,
             we check the voltages continuously across every cell. This is made possible by reading   
             the ADC values across each cell.
Since we have used Tiva, it takes an input of 3.3V. So it can’t take an input voltage in the range of 3.2V to 4.2V. 
The voltage across the first cell is around 3.2 to 4.2 volts and therefore it is scaled down to half using the potential divider network  and the ADC value is taken. The obtained add value say adc1, is multiplied by 2 in the code.
The voltage across the first two cells together will be from 6.4 to 8.4 volts and therefore it is scaled down to one-fourth and the ADC value is taken. The obtained ADC value say adc2, is multiplied by 4 in the code.
The voltage across the three cells together will be from 9.6 to 12.6 volts and therefore it is scaled down to one-eighth and the ADC value is taken. The obtained ADC value say adc3, is multiplied by 8 in the code.
The adc1 value represents the voltage across the first cell of lipo battery and (adc2-adc1)  represents the voltage across the second cell and (adc3-adc2) the voltage across the third cell.
![alt text](https://github.com/IVLABS/HuroCup/blob/master/Circuit_Cad_Version-1.0/Pwr_INput.JPG "Title")   

###3.3 Volts
The 3.3 volts needed in the board is generated using the LM2937, which is a linear regulator, the power that can be generated at the maximum is , (5-3.3)*0.5=0.85W
![alt text](https://github.com/IVLABS/HuroCup/blob/master/Circuit_Cad_Version-1.0/3.3Volts.JPG "Title") 

###5 Volts
 The 5 volts is generated using the PTN78000W IC  , which is a switching voltage regulator with a maximum output current of 1.5A.
![alt text](https://github.com/IVLABS/HuroCup/blob/master/Circuit_Cad_Version-1.0/5Volts.JPG "Title") 

###Fitpc
Fitpc can take an input of  10-15V unregulated. Here we supply 12V regulated supply to the fitpc.

##Motor control

The Herculex motors follow a full duplex asynchronous communication protocol. 
Each motor is assigned a unique ID for the distinction of each HerculeX when several HerculeX are linked to one bus.
Motor Control
                The HerkuleX motors can be controlled by sending the request packet from the USB port of the PC. 
This can be done using the HerkuleX manager or a USB to TTL converter(FTDI Chip).
This also can be done by sending the same packet of data to some microcontroller and the microcontroller sends this to the motors using one of its serial ports.
Here we used the Tiva C Series TM4C123G LaunchPad as a microcontroller which deals with 3.3 volts . But the HerkuleX motors work on 5 volts TTL logic level. So there should be a 3.3-5 volt bidirectional converter. To suffice this purpose, we used BSS138 Mosfet with pull up registers as a bidirectional converter.

          Due to the IDs of motors, Main Controller can control any HerkuleX it wants to control. This allows the fitpc to communicate with the servos in the network by sending a request packet(data-angles) and receiving ACK packet(feedback) back from them.



Since the motor must be controlled programmatically, we connected the motors to a GPIO pin of tiva via a switching circuitry. 
##Motors’ Power
                  As soon as the circuit is powered, the motors are not given the power. Whenever we want the motors to run, then only the power is switched on using a GPIO pin of Tiva. This is done using a switching circuitry.

**_Switching circuitry_**

It mainly consists of a BJT and a p-channel MOSFET. In the MOSFET, the source terminal is connected to 12V and the load(motors) is connected between the drain terminal and ground. The  MOSFET will be in ‘ON’ state if Vgs is negative(gate voltage < source voltage) and is lesser than Vth(a negative value for p-channel MOSFET) and will be in the ‘OFF’ state if Vgs(gate voltage > source voltage) is greater than Vth(i.e if Vgs is less negative or positive when compared to Vth). We use a BJT as a switch to give the desired voltage input to the gate terminal in order to drive the MOSFET in ON/OFF state. BJTs are much more suitable than MOSFETs for driving low-power devices from MCUs. MOSFETs are better for high-power applications. 
Here we have used a common emitter n-p-n transistor, where the tiva GPIO is connected to the base terminal. The load is connected between 12V supply and the collector terminal. Here, the MOSFET circuitry is the load and we need to switch it ON/OFF. Hence the collector terminal goes to the gate terminal of the MOSFET. 
If the GPIO has a logic level ‘LOW’, the transistor will be in “cut-off region” or “OFF mode”. Thus the MOSFET will also be in the ‘OFF’ state.
If the GPIO has a logic level ‘HIGH’, the transistor will be in “saturation region” or “ONmode” . Thus the MOSFET will also be in the ‘ON’ state.

Now, one question arises.....
Why didn’t we directly control the gate terminal of the MOSFET with a GPIO pin of tiva and use an n-channel MOSFET?
Case 1: When the load is connected between 12V and the drain, and the source is connected   
              to ground.
              In this case, when the MOSFET is in the ‘OFF’ mode, the ground line is cut and the  
              disconnected motor coil acts like a current source building whatever voltage(back emf) is 
              necessary to keep the original current flowing. Since this current now has no path to flow 
              (as ground line is cut), it may burn the motor coils thus damaging it.
                        
Case 2: When the load is connected between source and ground, and the drain is connected   
              to 12V. 
              In this case, when the MOSFET is in the ‘ON’ mode, MOSFET acts like a closed circuit and the    
              12V connected to drain appears on the source terminal. This makes Vgs negative (gate
              voltage would either be 0V or 3.3V, which will be given by the tiva board. In both cases Vgs will
              be negative). To make Vgs positive Vg should be greater than Vs(=12V) and we do not
              have a supply greater than 12V.

The motors are powered as soon as the absolute value of gate voltage exceeds the threshold voltage, described in the MOSFET datasheet. The load(motors) is connected between the drain terminal of the MOSFET and ground. When the MOSFET is in ‘ON’ state, 12V supply line from the source terminal appears on drain terminal. This power line from the drain is connected in parallel to a group of seven sets of motors and each set consisting of three motors connected in a daisy chain(parallel connection). Here, we have connected not more than three motors in daisy chain because as the load increases the voltage across the battery keeps on decreasing. 
![alt text](https://github.com/IVLABS/HuroCup/blob/master/Circuit_Cad_Version-1.0/Motors_Switching_Circuit.JPG "Title") 

##Switches
There are 4 switches connected to the tiva board. 
A switch is connected to a GPIO Pin using the pull-up resistor.
The pull-up resistor should be of one-tenth of the internal resistance of the GPIO pin.
Whenever the switch is not pressed it takes a HIGH (3.3 volts) as input and when the switch is pressed it takes a LOW (0 volts) as input.
Whenever a Vcc is connected, a capacitor is connected to reduce the ripples in supply voltage.

##LEDS
There are four LEDs and one RGB led on the board or which can be connected to the board.
A Led is connected to the GPIO Pin of Tiva microcontroller board using  a transistor.
The base of a transistor is connected to the GPIO pin via a resistor. The resistor is to increase the input impedance so that transistor can be switched between its cut-off and saturation levels.
The led along with a resistor is connected between 5Volts and the collector of the transistor.
When the base of transistor receives a HIGH (3.3 Volts), the transistor lies in the saturation region and the led glows and when the base receives a LOW (0 volts), the transistor is in its cut-off region and the led does not glow.
##FTDI
FTDI chip is being used to control the motors directly from fitpc.
Initially, we placed the FTDI circuit on the PCB, but it is very hard to solder and desolder the FTDI chips. And moreover, the FTDI chips get burnt sometimes, which makes it even more difficult. So it has been decided that,  it would be better to use a module of FTDI chip which is already available in the market.

VOILA! We’re done with this block of the circuit.




