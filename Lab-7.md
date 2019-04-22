### **Lab 7 - Sensors and Feedback Control**
By: Jared Looney & Jimmy Morelli
***

**Summary**

In this lab, we learned more about sensors and their outputs, specifically the line following sensors. We used the signals they output to control our Redbot via the actuators. We had to analyze the ranges the outputs came in and interpret what they meant. We then used "if" statements to control the actuators based on the range. The end goal was to make the robot travel a specified course multiple times. This took a lot of troubleshooting and persistence, but it demonstrated the functionality of sensors paired with motors.

**Materials**

* RedBot
* Laptop with Arduino software

**Assembly Procedures**

1. Make sure that the RedBot is assembled and wired correctly, making sure no wires are in the way of the wheels.

2. Connect Arduino on the RedBot to the laptop and open the Arduino program. The lights on the board should light up.

3. Modify the code used in the previous lab that made the robot move forward. The first step is to make the robot follow a black line. An example of the initialization, setup and if statement used to do this is shown below.

![bae305_lab7 1](https://user-images.githubusercontent.com/46796759/53765911-56e3c280-3e9f-11e9-87ea-4e132e57b7b6.JPG)

![bae305_lab7 2](https://user-images.githubusercontent.com/46796759/53765919-5a774980-3e9f-11e9-8672-d36f511c7fa4.JPG)

4. Next, command the robot to turn 180 degrees when it senses the end of the line. It will then continue forward. An example of the code used to do this is shown below.

![bae305_lab7 3](https://user-images.githubusercontent.com/46796759/53765923-5fd49400-3e9f-11e9-8789-24be2bf92312.JPG)

The full code for this lab is shown below.

![bae305_lab7 4](https://user-images.githubusercontent.com/46796759/53765928-63681b00-3e9f-11e9-986a-9bff22a9e128.JPG)
![bae305_lab7 5](https://user-images.githubusercontent.com/46796759/53765935-66fba200-3e9f-11e9-9cbd-357a42709eae.JPG)

**Test Equipment**

* Tape
* Tile Floor

**Test Procedures**

1. Place the black tape on the white tile floor in the pattern shown below.

![bae305_lab7 6](https://user-images.githubusercontent.com/46796759/53765941-69f69280-3e9f-11e9-9405-1fcbc420c35d.jpg)

2. Upload the code to the Redbot and place it on the course. The robot should follow the path, turn around, and do it another two times.

**Results**

Our robot was able to follow the course multiple times.

![bae305_lab7 7](https://user-images.githubusercontent.com/46796759/53766385-ae366280-3ea0-11e9-929a-b0f8adf86e7d.jpg)

There was no other data collected for this lab

**Discussion**

In order to develop the code, we first checked the sensor output values in the serial window. Once we knew the range for on tape and off tape, we could set our "if" statements to that. Our first if statement was set to make the robot turn 180 degrees by making each motor turn a separate direction if both sensors sensed the end line. There was a delay on this command that lasted the amount of time needed to make the turn.

Our next "else if" statement controlled the left sensor by making the left motor stop if the line was sensed. The same method was applied to our right sensor and motor.

The final "else" statement just made the motors both go forward at the same speed. This would be for the straight line conditions.

Difficulties in the coding process were in the order of the if statements. If the wrong statement lead out, the rest wouldnt have a chance to perform. Another difficulty was finding the right delay time to keep the robot spinning. If it was too much, the robot wouldnt be able to find the line again.

Overall, the lab was very useful for demonstrating practical applications for sensor/microcontroller setups. It was interesting to see how feedback can be used to control other operations. Also, the troubleshooting needed for this work is a very valuable skill. 