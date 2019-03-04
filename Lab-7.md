### **Lab 7 - Sensors and Feedback Control**
By: Jared Looney
***

**Summary**

In this lab, we learned more about sensors and their outputs, specifically the line following sensors. We used the signals they output to control our Redbot via the actuators. We had to analyze the ranges the outputs came in and interpret what they meant. We then used "if" statements to control the actuators based on the range. The end goal was to make the robot travel a specified course multiple times. This took a lot of troubleshooting and persistence, but it demonstrated the functionality of sensors paired with motors.

**Materials**

* RedBot
* Laptop with Arduino software

**Assembly Procedures**

1. Make sure that the RedBot is assembled and wired correctly, making sure no wires are in the way of the wheels.

2. Connect Arduino on the RedBot to the laptop and open the Arduino program. The lights on the board should light up.

3. Modify the code used in the previous lab that made the robot move forward. The first step is to make the robot follow a black line. An example of the code used to do this is shown below.

pic

4. Next, command the robot to turn 180 degrees when it senses the end of the line. It will then continue forward. An example of the code used to do this is shown below.

pic

**Test Equipment**

* Tape
* Tile Floor

**Test Procedures**

1. 

**Results**

Below are the results from the Fluke multimeter reading the various sensor outputs.

![bae305_lab6 2](https://user-images.githubusercontent.com/46796759/53445878-9150e980-39df-11e9-98c1-d07969d3b7e5.JPG)

Below are the times it took for the robot to travel 10ft at each speed.

![bae305_lab6 3](https://user-images.githubusercontent.com/46796759/53445870-8e55f900-39df-11e9-84ff-b19976cc77cb.JPG)

**Discussion**

Q1: The cutoff value we used to distinguish between tape and no tape is 4.3V. We were consistently reading 4.79V on the tape and 3.86V on the tile. The 4.3V value was in the middle.

Q2: The minimum setting on the PWM for both motors was 125. Anything less and the robot just didn't have enough power to move.

Overall, the lab demonstrated the functions of the Arduino and how it can relate to the H-bridge and actuators. Controlling the wheels separately allows for turning, reverse and moving forward. The main idea is setting the right pins as outputs and the right pins as inputs. From there you can read information coming in and decide what to send out to the motors. Some difficulties include knowing the exact phrases need in the program, as well as making sure all the pins stay connected during the testing process. This logic can be applied to other projects in the future.