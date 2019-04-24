### **Battle Bot Design Project**
By: Jared Looney & Jimmy Morelli
***

**Summary**

Our group chose to design an RC battle bot that has a number of defenses. The first is a wedge-like body made of sheet metal that acts as armor and has the potential to flip over opponents. The other is a steel lever arm that can move downward in a chopping motion and strike opponents. This lever arm is power by a linear actuator and motor. An ultrasonic distance sensor reads the distance of an opponent, relays the information to the RedBoard, which in turn activates the lever arm to strike when the opponent is in range.

Upon testing with stationary cardboard and metal opponents, the device worked as expected. The lever arm struck down when it was within the range. The wedge body was also able to apply a large amount of force when driven into the opponent, while providing adequate protection. Further testing is need with moving opponents.

**Materials**

* RedBoard w/ battery pack
* Various jumper wires and resistors
* Sheet metal
* 12 inch steel rod
* RC car w/ remote
* Sparkfun Ultrasonic Distance sensor
* 12V push/pull motor driven actuator
* Breadboard
* TIP120 Transistor
* Tape Measure

**Assembly Procedures**

1. Disassemble RC car body from its frame. There should be various screws to remove and some cutting of the plastic may be necessary. 

![1](https://user-images.githubusercontent.com/46796759/56538300-b02bb200-6530-11e9-9a26-a97af8ffad98.jpg)

2. Measure dimensions of the RC car frame and wheel base. Make sure to note the locate of screw holes for fastening later.

3. Cut the sheet metal to fit the frame, forming a wedge shape at the front wheels. Some welding may be necessary to fit multiples pieces of metal together. Drill out holes for screws at the correct points. See the image below.

![2](https://user-images.githubusercontent.com/46796759/56538296-af931b80-6530-11e9-9f6d-5d33e6f1e9bd.jpg)
![2 1](https://user-images.githubusercontent.com/46796759/56538301-b02bb200-6530-11e9-9285-e40fd7a6aa2b.jpg)

4. Using the two mounting holes on the actuator, insert steel rods into the holes. Measure the distance from the mounting point on the robot to the steel rods. Cut another rod to the appropriate length and weld them together. Also weld the longer piece to the robot to fasten the actuator in place. See the image below.

![3](https://user-images.githubusercontent.com/46796759/56538297-af931b80-6530-11e9-8eda-f877deca371a.jpg)
![6](https://user-images.githubusercontent.com/46796759/56538563-642d3d00-6531-11e9-93a4-90456b59a9d1.jpg)

5. Cut and weld another steel rod to the robot body in front of the actuator that will serve as a support bar.

![4](https://user-images.githubusercontent.com/46796759/56538298-af931b80-6530-11e9-854b-b013d54868fd.jpg)

6. Measure the distance between the end of the actuator and the support bar, and measure the distance from the end of the actuator to the front of the robot. Cut a lever arm the appropriate length and drill holes at the appropriate points (1 & 2). Bolt the pieces together as shown, being sure not its still loose enough to allow rotation.

![5](https://user-images.githubusercontent.com/46796759/56538299-b02bb200-6530-11e9-9a13-02e287af0894.jpg)

7. Mount distance sensor on the support bar.

8. Using Arduino program, develop the code for the sensor to read distances in front of the robot. See the code section of the repository for the code being used. The setup section should interpret the incoming sensor values and assign them to variable. The loop section uses an if statement that functions to send power to the actuator if the sensor reads a distance that is in the range of the lever arm.

9. Wire up the system using the wiring diagram below. When the output pin on the Redboard is triggered, the power will be sent through a transistor (TIP120) and 1k ohm resistor to boost the current and meet the requirements for the actuator motor. A 9V battery will be added in series to ensure the voltage requirements are met as well. The RedBoard will be powered with the battery pack.

![wire](https://user-images.githubusercontent.com/46796759/56526467-515b3e00-651a-11e9-8979-81d15c1faba3.JPG)

10. Upload the code to the RedBoard.

**Design Decision Discussion**

Many of the decisions of the design were made based upon cost factors. This include the use of premade remote control system that came with the RC car. The project could be elaborated upon if a customized remote system was developed. The user would need to purchase a remote with at least 3-4 channels. They would need to program forward and reverse controls, as well as possible implementing a control to activate the lever arm. Our group decided not to go to this extent because of the high cost of one of these remotes.

Another improvement could involve implementing sturdier, more tractive wheels. The current wheels are hard plastic and allow a large amount of slip, especially on slick surfaces. This can impair the speed and power of the robot when moving towards an opponent. Rubber wheels could be designed or purchased that would allow the robot to move faster and on a wider range of surfaces. Our group chose to stick with the current wheels because they were the cheapest option.

**Test Equipment**

* Tape Measure
* Cardboard box or toy car
* Open area for maneuvering 

**Test Procedures**

1. Place the robot on the ground in front of a cardboard box and measure the distance with the tape measure.

![IMG_0752](https://user-images.githubusercontent.com/46796759/56616645-dfebc000-65eb-11e9-8c94-8a4217d5d893.JPG)
![IMG_0753](https://user-images.githubusercontent.com/46796759/56616646-dfebc000-65eb-11e9-8bad-8a320772c04d.JPG)

2. Plug the RedBoard into the laptop and read the serial port to make sure that the distance sensor is giving an accurate distance measurement.

3. Using the remote move the robot towards the box at various different speeds, making sure that the lever arm activates each time. The distance used in the "if" statement of the code may need to be adjusted if the arm doesnt activate in time to strike the box. Notice the damage the robot does on the box.

![IMG_0754](https://user-images.githubusercontent.com/46796759/56616649-dfebc000-65eb-11e9-81a1-5b6e328fa648.JPG)

4. Run the robot full speed at the box. Make sure that all components stay intact and functional. If so, repeat with a sturdier opponent, such as a metal structure.

**Results**

The serial port was displaying accurate readings of the distance the box was in front of it. See the table below for some sample point we collected.

![21](https://user-images.githubusercontent.com/46796759/56617499-04e13280-65ee-11e9-9284-e4c73ad44e7d.JPG)

The lever arm activated at the appropriate time when placed in front of the box. The "if" statement controlled to arm so that it would activate at 23 centimeters. This distance proved to be perfect for the capable striking distance. There was only a slight lag time because of the delay in the code. This delay was shortened and worked well.

The robot maintained its structural integrity when driven full speed into the box, as well as a 2" x 4" piece of wood.

![20](https://user-images.githubusercontent.com/46796759/56617497-04e13280-65ee-11e9-9d8d-3e5f052b88fd.JPG)

**Discussion**

Overall, the design is very functional. The remote control component is effective and it can accelerate, decelerate, and turn very quickly. The sheet metal wedge-shaped body is very sturdy, and can cause some serious damage to an opponent when driven full speed. The sensor is very accurate and reliable, even while moving forward. The lever arm activates when it should and strikes the opponent. It too is very sturdy.

All that being said, there are still some limitations of the robot. The remote control only has a range of about 10 feet so you have to stay pretty close as you drive it. The linear actuator only has a stroke of a few centimeters. This means the lever arm doesnt have very much extension. Also the wheels do not have that much traction and slip frequently. The robot is limited to driving on rough surfaces like asphalt because of this.

Because of these functions and limitations, the robot would work best in a smaller weight class in a battle bot competition. A lot of weight could be reduced by replacing the battery packs with smaller, more efficient batteries. In a smaller weight class, the robot would be much more sturdy than competitors and the lever arm could inflict more damage. However, the robot is still very functional at any weight class. It would be interesting to have another battle bot to test it against.