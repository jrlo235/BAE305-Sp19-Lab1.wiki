### **Lab 3 - Circuit Simulation**
By: Jared Looney
***

**Summary**

In this lab, PartSim was utilized to build two different circuits and measure voltages and currents with the simulated tools. Also, physical circuits were constructed on breadboards that were the same as the simulated circuits. These physical circuits were measured using a digital multimeter and recorded. This process illustrated how useful online tools can be and how they can be used to troubleshoot actual circuits.

Also, TinkerCAD was used to familiarize groups with the basics of circuit and component drafting software.

**Materials**

* Breadboard
* Various wires and resistors
* DC Power Supply

**Assembly Procedures**

1. Create a new project in PartSim and build the following circuit.

![lab3 1](https://user-images.githubusercontent.com/46796759/52349624-f45ceb00-29f4-11e9-8950-8e0511cf4a28.PNG)

2. Create the same circuit using the breadboard with resistors and the DC power supply set at 10V.

3. Create a new project in PartSim and build the following circuit.

![lab3 2](https://user-images.githubusercontent.com/46796759/52349632-f757db80-29f4-11e9-9b4d-2c263324c762.PNG)

4. Create the same circuit using the breadboard with resistors and the DC power supply set at 20V.

![lab3 3](https://user-images.githubusercontent.com/46796759/52349649-0048ad00-29f5-11e9-9a6d-55b41d8c6ff4.JPG)

5. Create a new project in PartSim and build the following circuit.

![lab3 4](https://user-images.githubusercontent.com/46796759/52349660-0474ca80-29f5-11e9-878c-070207e99f46.PNG)

6. Using TinkerCAD, start a simulation with a Arduino with an analog input. See the image below.

![lab3 5](https://user-images.githubusercontent.com/46796759/52350328-54a05c80-29f6-11e9-96c6-f210417ff0a3.PNG)

**Test Equipment**

* Fluke digital multimeter
* Laptop with PartSim

**Test Procedures**

1. Run the simulation on the first PartSim circuit. Record the currents and voltages for each component found in the report.

2. Make sure the Fluke is in the DC voltage setting, and place each lead on either side of each component. Record the voltage for each.

3. Make sure the Fluke is in the current setting, break open the circuit at each component, and place the Fluke leads in series. Record each voltage.

4. Repeat steps 1-3 for the second circuit.

5. For the TinkerCAD circuit, locate the analog input dial. Start the simulation and the light should be blinking. If the light blinking changes speed when the dial is rotated, the circuit is correct.

**Results**

Both the simulated and measured currents and voltages for the first circuit are shown in the table below.

![bae305_lab3 1](https://user-images.githubusercontent.com/46796759/52380956-b7691680-2a3d-11e9-85bb-25f777713e79.JPG)

The currents that were measured and simulated for the second circuit are shown below.

![bae305_lab3 2](https://user-images.githubusercontent.com/46796759/52380959-bafc9d80-2a3d-11e9-9f45-44b8d24ddfff.JPG)

The voltages that were measured and simulated for the second circuit are shown in the table below.

![bae305_lab3 3](https://user-images.githubusercontent.com/46796759/52380962-c223ab80-2a3d-11e9-9d7e-5ebc5b37fd21.JPG)

The various resistances of the sensor at different output voltages and the maximum current are shown in the table below.

![bae305_lab3 4](https://user-images.githubusercontent.com/46796759/52380972-c9e35000-2a3d-11e9-8705-11c4837290d3.JPG)

**Discussion**

Q1: I1=I2+I4+I5 2.77=0.994+0.698+1.08; I5=I6+I7 1.08=1.07+0.00979

Q2: Components R1, R2, and R4 all have the same voltage of 6.98V. Components R5, R6, and R7 all have the same voltage of 4.60V. All the others have different voltages.

Q3: The difference in voltage is due to the set up of the circuit. When in parallel, resistors all have the same voltage. This is because the current is different to each but they all have the same power source. The opposite is true for resistors in series.

Q4: If the output voltage is 3.63V, R1 is 12.4k. See Equation 1 below.

(Equation 1): Vout=[Rx/(35.79k+Rx)]*14.1

Q5: Using equation 1, if the output voltage is 0.354V, R2 is 921. 

Q6: Using equation 1, if the output voltage is 1.09V, R3 is 2.99k. 

Q7: If the max current is 0.4 mA, it will not work. Using the equation, Vout=-(R?*I-Vin), the Vout ends up negative. The maximum current to not have a negative output is 0.394 mA.

Overall, this lab was very effective at illustrating how powerful simulators like PartSim can be. They are often more reliable at determined the correct readings, and they can also point out where errors might be in actual circuits. Simulators, as well as programs like TinkerCAD, help the user visualize what is going on in the circuit and make layout much easier to follow than tracing around a breadboard.