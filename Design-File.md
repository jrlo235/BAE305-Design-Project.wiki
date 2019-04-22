### **Battle Bot Design Project**
By: Jared Looney & Jimmy Morelli
***

**Summary**



**Materials**

* RedBoard w/ battery pack
* Various jumper wires and resistors
* Sheet metal
* 12 inch steel rod
* RC car w/ remote
* Sparkfun Ultrasonic Distance sensor
* 12V push/pull motor driven actuator
* Breadboard
* Transistor
* Tape Measure

**Assembly Procedures**

1. Disassemble RC car body from its frame. There should be various screws to remove and some cutting of the plastic may be necessary. 

pic

2. Measure dimensions of the RC car frame and wheel base. Make sure to note the locate of screw holes for fastening later.

3. Cut the sheet metal to fit the frame, forming a wedge shape at the front wheels. Some welding may be necessary to fit multiples pieces of metal together. Drill out holes for screws at the correct points. See the image below.

pic

4. Using the two mounting holes on the actuator, insert steel rods into the holes. Measure the distance from the mounting point on the robot to the steel rods. Cut another rod to the appropriate length and weld them together. Also weld the longer piece to the robot to fasten the actuator in place. See the image below.

pic

5. Cut and weld another steel rod to the robot body in front of the actuator that will serve as a support bar.

pic

6. Measure the distance between the end of the actuator and the support bar, and measure the distance from the end of the actuator to the front of the robot. Cut a lever arm the appropriate length and drill holes at the appropriate points (1 & 2).

pic

7. Mount distance sensor on the support bar.

8. Using Arduino program, develop the code for the sensor to read distances in front of the robot. See the code section of the repository for the code being used. The setup section should interpret the incoming sensor values and assign them to variable. The loop section uses an if statement that functions to send power to the actuator if the sensor reads a distance that is in the range of the lever arm.

9. Wire up the system using the wiring diagram below. When the output pin on the Redboard is triggered, the power will be sent through a transistor (TIP120) and 1k ohm resistor to boost the current and meet the requirements for the actuator motor. A 9V battery will be added in series to ensure the voltage requirements are met as well. The RedBoard will be powered with the battery pack.

pic schemit

10. Upload the code to the RedBoard.

**Design Decision Discussion**



**Test Equipment**

* Tape Measure
* Cardboard box or toy car
* Open area for maneuvering 

**Test Procedures**

1. 

**Results**



**Discussion**

