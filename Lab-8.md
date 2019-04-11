### **Lab 8 - Transistors and Transistor Switches**
By: Jared Looney & Jimmy Morelli
***

**Summary**

In this lab, transistor functions and uses were discussed. It was demonstrated how they can be used as switches and to control devices. In order to get hands on experience, we constructed a number of circuits that used transistors to control objects such as LEDs and fan motors. We also looked at how a microcontroller can be used in conjunction with these devices.

**Materials**

* Various resistors and wires
* Breadboard
* Transistor
* LED
* Fan
* Redboard
* Button Switch
* Diode

**Assembly Procedures**

1. Build Circuit 1 as shown below.

![bae305_lab8 1](https://user-images.githubusercontent.com/46796759/54640538-6c8fe500-4a66-11e9-81b0-dd50fd3da835.jpg)

2. Build Circuit 2 as shown below.

![bae305_lab8 2](https://user-images.githubusercontent.com/46796759/54640542-70bc0280-4a66-11e9-9299-b78d7fe91ad9.jpg)

3. Build Circuit 3 as shown below.

![bae305_lab8 3](https://user-images.githubusercontent.com/46796759/54640553-74e82000-4a66-11e9-9f4d-4b08c0fb2682.jpg)

4. Build Circuit 4 as shown below.

![bae305_lab8 4](https://user-images.githubusercontent.com/46796759/54640558-7ade0100-4a66-11e9-9f57-6349e1b9d13e.jpg)

5. Build Circuit 5 as shown below.

![bae305_lab8 5](https://user-images.githubusercontent.com/46796759/54640575-803b4b80-4a66-11e9-9d04-2be2f5e19cdc.jpg)

**Test Equipment**

* Fluke Multimeter
* Laptop with Arduino program

**Test Procedures**

1. Test and record the voltages at each test point as indicated in the diagram for Circuits 1-4. Use these values to calculate current and voltage drop.

2. Test and record the voltages at each test point as indicated in the diagram for Circuit 5. Also test four midpoint potentiometer settings. Use these values to calculate voltage drop and current.

3. Write an Arduino code to control the fan so that its off for 10s, ramps up for 30s, full speed for 10s, ramps down for 30s, and repeats. The necessary code and circuit setup are shown below.

![bae305_lab8 15](https://user-images.githubusercontent.com/46796759/54644065-ce544d00-4a6e-11e9-973f-8853c4241b59.JPG)
![bae305_lab8 6](https://user-images.githubusercontent.com/46796759/54640581-84676900-4a66-11e9-8ed1-d46bad82729b.JPG)

4. Measure the actual resistor values with the multimeter for each resistor used. Use these actual values in the current calculations.

**Results**

The actual resistor values are shown below.

![bae305_lab8 7](https://user-images.githubusercontent.com/46796759/54640588-8a5d4a00-4a66-11e9-8463-09dcf6c621fe.JPG)

The results for Circuit 1 are shown below.

![bae305_lab8 8](https://user-images.githubusercontent.com/46796759/54640605-921cee80-4a66-11e9-91f3-f5b09610fd75.JPG)

The results for Circuit 2 are shown below.

![bae305_lab8 9](https://user-images.githubusercontent.com/46796759/54640619-977a3900-4a66-11e9-849d-dc7c6ec7cd98.JPG)

The results for Circuit 3 are shown below.

![bae305_lab8 10](https://user-images.githubusercontent.com/46796759/54640627-9cd78380-4a66-11e9-8c22-f21d36878296.JPG)

![bae305_lab8 11](https://user-images.githubusercontent.com/46796759/54640640-a52fbe80-4a66-11e9-9cff-d419511caddb.JPG)

The results for Circuit 4 are shown below.

![bae305_lab8 12](https://user-images.githubusercontent.com/46796759/54641592-f345c180-4a68-11e9-9a86-3de136024abd.JPG)

The results for Circuit 5 are shown below.

![bae305_lab8 13](https://user-images.githubusercontent.com/46796759/54642622-76681700-4a6b-11e9-8516-6a545d0c43c4.JPG)

![bae305_lab8 14](https://user-images.githubusercontent.com/46796759/54642628-7a943480-4a6b-11e9-8fe1-61ea988fe059.JPG)

**Discussion**

Q1: When the switch is off, the current through it is zero or very near zero in both circuits. When the switch is on, the current through it in 1 is 0.011A and 0.00006A in 2. This is very significant difference due to the presence of the transistor.

Q2: The voltage drop across the transistor in Circuit 2 is 0.237V. This is much less than the maximum voltage listed, so this is ideal.

Q3: The voltage drop across the resistor in Circuit 4 is 0.576V. This is about double the voltage drop in Circuit 2, but it is still much less than the maximum value listed.

Q4: In Circuit 4, about 0.055A is going through the motor. In circuit 2, about 0.0014A is going through the LED. If the switch could barely handle the LED current, a transistor would definitely be required for the motor. The motor draws much more current than the LED.

Q5: The gain is much higher in Circuit 5 than in Circuit 3. This is because the motor requires more power than the LED. The saturation voltage is much less in Circuit 5 than is Circuit 3. This, again, is because the motor is requiring more power.

Overall, we learned the functionality of transistors in circuits. They can be used as control devices and in times when larger power is required downstream. They also pair well with microcontrollers for operating devices like motors. This information will be useful in our design project. Some challenges can be making sure the components are wired up properly and knowing exactly where to take measurements, but these can easily be overcome.