### **Lab 5 - The Brain**
By: Jared Looney
***

**Summary**

The goal of this lab is to learn the basics of microcontrollers. This includes the hardware on the device itself, how to hook up a circuit to the device, and how to use code to make the device perform certain functions.

To do this, we went through a few tutorials that gave sample circuits and the code that went along with it. We set up the circuits and modified the code for our needs.

**Materials**

* RedBoard
* Various resistors, potentiometers, and wires
* Breadboard
* Laptop with Arduino software

**Assembly Procedures**

1. Connect the Redboard to the laptop and run the Arduino program.

2. Build the following circuit 1 on the breadboard and connect it to the RedBoard as shown.

pic

3. Build the following circuit 2 on the breadboard and connect it to the RedBoard as shown.

pic

4. Build the following circuit 3 on the breadboard and connect it to the RedBoard as shown.

pic

5. Build the following circuit 4 on the breadboard and connect it to the RedBoard as shown.

pic

**Test Equipment**

* LED
* Button press
* Arduino program

**Test Procedures**

1. Connect circuit 1 to the RedBoard and upload the Blink sample code to the device. Observe the LED blinking.

2. Connect circuit 2 to the RedBoard and upload the AnalogReadSerial sample code. Using the serial window, observe the values change as the potentiometer is adjusted.

3. Modify this code by first making it display volts, then have it read channel A1, and finally use two potentiometers and read A1 and A0.

4. Connect circuit 3 to the RedBoard and upload the DigitalReadSerial sample code. Demonstrate that the program is wokring by pressing the button.

5. Modify the code in the program to control an LED. The circuit should resemble the image below.

pic

6. Connect circuit 4 to the RedBoard and upload the AnalogInOutSerial code and demonstrate operation.

**Results**

No data was collected for this lab.

For the circuit 1 using Blink, operation was simply a blinking LED. For circuit 2, the program first displayed the A/D values when the potentiometer was changed. Once modified it gave the voltage. For circuit 3, the program displayed a one when the button was pushed and a zero when it wasn't. When modified, the LED lit up when the button was pushed. For circuit 4, the LED was brightened or dimmed by the potentiometer and the value was printed.

**Discussion**

The declaration section lay out all the variables that will be used in the setup and the loop sections. An initial value is given to the variables. The setup section contains statements that are the foundation for the loops to come. The setup statements are only executed once and void previous setups. The loop section contains statements that are repeated continuously until stopped, such as "if" and "for."

The modifications made to the AnalogReadSerial code included making the output a decimal instead of an integer. We also had to divide to get from A/D count to voltage. To modify the code to read a different port required simply changing the variable to A1 from A0. A snippet of the code is shown below with the changes highlighted.

pic

To modify the DigitalReadSerial program to control an LED, an "if" statement was needed. It was added that if the button read "HIGH," the LED was lit up and vice versa. A snippet of the code with the changes highlighted is shown below. 

pic