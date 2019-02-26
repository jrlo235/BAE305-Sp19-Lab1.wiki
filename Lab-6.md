### **Lab 6 - Simple Robot Sensing and Movement**
By: Jared Looney
***

**Summary**

In this lab, we took a deeper look at actuators and their functions. We also looked at how to use an H-bridge in conjunction with Arduino to operate the motors on our RedBot. The light sensors played an important role by providing inputs for commands. We determined different methods of controlling speed, direction, and other motor functions.

**Materials**

* RedBot
* Laptop with Arduino software

**Assembly Procedures**

1. Make sure that the RedBot is assembled and wired correctly, making sure no wires are in the way of the wheels.

2. Connect Arduino on the RedBot to the laptop and open the Arduino program. The lights on the board should light up.

**Test Equipment**

* Timer
* Tape
* Flashlight
* Fluke multimeter

**Test Procedures**

1. Place the RedBot on the black tabletop. 

2. Use the Fluke and place the red lead on the Output voltage of the left sensor and the black lead on the ground of the sensor. Record the output voltage.

3. Place your hand over the sensor and record the votlage again.

4. Shine a flashlight on the sensor and record the votlage.

5. Place the RedBot on the white tile and record the voltage.

6. Place the sensor over the black tape and record the voltage.

7. Repeat steps 1-6 using the right sensor.

8. Create an Arduino code that will read the output voltage from each sensor and display it. Below is an example of the code used to do so. Repeat the tests from steps 1-6.

pic

9. Modify this code to output an X if the sensor is over tape and an O if not. Below is an example of the modification.

pic

10. Create a code that will move the robot forward at a slow, medium and high speed. This can be done by adjusting the PWM setting on each motor, making sure they are the same. The max setting is 255. Below is an example of the code for this function.

pic

11. Record the time it takes for the robot to travel 10ft at each speed.

12. Modify the code to have the robot turn different directio and go in reverse. The turning is done by setting the PWN of each motor to a different value. Below is an example of the modification.

pic

13. Modify the code to make the robot travel 10ft, stop, then travel backward 10 ft. This is done by using the times recorded in the 10ft forward test. Add a delay to the code for the time it took, then swtich the HIGH and LOW settings. An example is below.

pic

14. Modify the code to make the robot drive straight for 5 feet and stop when it drives over a piece of electrical tape.
 This is done by adding a conditional statement and an input from the sensors. If they output a certain voltage, the PWM setting of both motors are changed to zero. An example of the code is below.

pic

**Results**



**Discussion**

