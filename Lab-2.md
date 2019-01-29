### **Lab 2 - Soldering and Reverse Engineering**
By: Jared Looney
***

**Summary**

 As an introduction to this lab, groups were given resources for the basics of soldering. These techniques were then applied in the lab to solder specified components to circuit boards. These boards are essential components of the robot we are constructing for later testing. The later part of the lab consisted of piecing together the body, motors and wheels of the robot, as well as using a pin out to make sure all components are connected properly. The lab as a whole provided introductory knowledge of building and micro-circuit development.

**Materials**

* 2 Rubber Wheels
* SparkFun Chassis
* 2 Gearmotors
* Half Breadboard
* Breadboard power supply stick
* SparkFun Motor Driver
* 2 Line Follower Sensors
* SparkFun RedBoard
* 4 AA batteries
* Various jumper wires

**Assembly Procedures**

1. Attach front and rear motor mounts to each motor. Mount motor assemblies to the bottom portion of chassis.

![bae305_lab2 1](https://user-images.githubusercontent.com/46796759/51942841-08e22780-23e6-11e9-9c2b-e3f225c37ff5.png)

2. Attach a wheel to each motor.

3. Place each line follower sensor on a square peg on the line follower mount.

4. Place the mount plate on top and connect a jumper wire to each of the 3 pins of the sensor.

![bae305_lab2 2](https://user-images.githubusercontent.com/46796759/51943370-4b583400-23e7-11e9-8711-862c2c2fa26f.png)

5. Attach this line follower assembly to the front, rectangular slot on the bottom piece of the chassis.

6. Place all four batteries in the battery case and mount to the bottom of the chassis.

7. Attach the nub caster to the bottom of the chassis, as well as the four side struts.

8. Obtain the top chassis plate and pull all wires through. Then align with the side struts.

![bae305_lab2 3](https://user-images.githubusercontent.com/46796759/51943936-c53ced00-23e8-11e9-987c-1088cb052758.png)

9. Press the top plate to attach all struts. This may require a little bit of force.

10. Solder 5 pairs of header pins to the open ports on the power supply stick.

11. Place the power supply stick on the half breadboard, along with the motor driver, leaving adequate space between them.

![img_0594](https://user-images.githubusercontent.com/46796759/51944376-e05c2c80-23e9-11e9-9c60-35abe8778a89.JPG)

12. Stick the half breadboard to the top of the chassis, along with the RedBoard.

13. Using jumper wires follower the pin out below, making sure to connect all components to the ground rail and 5V rail.

![bae305_lab2 4](https://user-images.githubusercontent.com/46796759/51944711-c1aa6580-23ea-11e9-83b1-4425daf9f2a6.JPG)

14. The final product should look like the image below. Plug battery case into power supply stick and turn on for testing.

![img_0595](https://user-images.githubusercontent.com/46796759/51944720-c838dd00-23ea-11e9-8b3c-52fd4edf93c5.JPG)

**Test Equipment**

* PC with Arduino code
* Line of tape on the ground

**Test Procedures**

1. Power on the robot and connect PC to the RedBoard.
2. Place robot on the ground in front of the tape line.
3. Execute code.
4. Make sure each wheel is turning properly.

**Results**

Upon initial testing, we discovered our wheels were not spinning at all. After examining the breadboard, we found the the ground wires from each of the motors had come loose. We resolved the wiring issue and tested again. This time the test went smoothly and the robot followed the line as it should.

**Discussion**

This lab was a good introduction to microcircuit construction. The basic principles of soldering were applied when attaching the header pins to the power supply stick. The terminology was also useful to get familiarized with. The ability to read a pin out is another useful skill that was learned, as well. Also, troubleshooting was learned when the initial testing did not work. This skill can be applied to all projects.

Overall, the assembly and testing supplied fundamental skills needed for future labs. 