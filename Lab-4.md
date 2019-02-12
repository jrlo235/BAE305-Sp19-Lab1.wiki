### **Lab 4 - Op Amps**
By: Jared Looney
***

**Summary**

The goal of this lab was to demonstrate op amp functions, how they would be setup in a circuit, and their basic structure. It was also demonstrated that these amps have certain limitations that are important to understand.

In the lab, three amplifier circuits were constructed and the input and output voltage were measured.

**Materials**

* Breadboard
* 8 pin DIP op amp
* various wires and connectors
* various resistors and potentiometers 

**Assembly Procedures**

1. Using the op amp pinout, construct a unity gain inverting op amp circuit, as seen in the image below.

![bae305_lab4 5](https://user-images.githubusercontent.com/46796759/52667149-17e4d180-2ede-11e9-8787-c0a316d8c6ee.JPG)
![bae305_lab4 6](https://user-images.githubusercontent.com/46796759/52667156-1b785880-2ede-11e9-85c0-f87166919fe7.JPG)

2. Construct a moderate gain inverting op amp circuit, as seen in the image below.

![bae305_lab4 7](https://user-images.githubusercontent.com/46796759/52667168-1fa47600-2ede-11e9-8f2b-9f5a731f83b6.JPG)

3. Construct a high gain inverting op amp circuit as seen in the image below.

![bae305_lab4 8](https://user-images.githubusercontent.com/46796759/52667184-2501c080-2ede-11e9-98a6-818a44bc34b4.JPG)

**Test Equipment**

* DC voltage source
* 2 Fluke multimeters

**Test Procedures**

1. Set each channel of the DC voltage source to 15V.

2. Connect the positive lead of the first channel to the V+ on circuit 1. Connect the negative lead to ground.

3. Connect the negative lead of the second channel to V- on circuit 1. Connect the positive lead to ground.

4. Place the lead of one multimeter to Vi and the lead of the other multimeter to Vo. The setup should look like the image below. Adjust the trim pot and take about 8 points from 0V to the saturation point.

![bae305_lab4 4](https://user-images.githubusercontent.com/46796759/52667143-13201d80-2ede-11e9-84d7-66eeefc79c75.JPG)

5. Repeat steps 1-4 with the other two circuits.

6. Observe the voltage follower, integrating op amp, and differentiating op amp that Dr. Dvorak has set up. The outputs are shown on the oscilloscope.

**Results**

The graph of Vo vs. Vi for the first circuit are shown below.

![bae305_lab4 1](https://user-images.githubusercontent.com/46796759/52666766-24b4f580-2edd-11e9-9f9d-c47c61c8a1bd.JPG)

The graph of Vo vs. Vi for the second circuit are shown below.

![bae305_lab4 2](https://user-images.githubusercontent.com/46796759/52666774-27afe600-2edd-11e9-82c2-53d0fbd22acf.JPG)

The graph of Vo vs. Vi for the third circuit are shown below.

![bae305_lab4 3](https://user-images.githubusercontent.com/46796759/52666777-2aaad680-2edd-11e9-8b54-abaafab19635.JPG)

**Discussion**

Q1: The expected gain for the first circuit is 1. The results represented this closely. There was slight error due to the intruments. The expected gain for the second circuit is 40.2. The results did not seem to match this, most likely due to the upstream resistor that was added. The expected gain for the third circuit is 1500. The results for this circuit do not really match that closely, likely due to the upstream resistor.

Q2: No matter what the gain, the output voltage never exceeded 15V. This is because that's the maximum that the DC power source allows. Also, the op amps can only handle a certain amount of voltage before it is damaged.

Q3: The LM741 op amps are symmetric, as long as the voltages supplied to it are symmetric.

Q4: The differentiating and integrating op amps performed as expected. For example, a sine wave was differentiated to an offset cosine wave in both cases. They did have their limits however. There are certain frequency ranges where they can't perform.

Overall, the lab familiarized groups with op amps and their functions. It was also clear what their limitations can be. These principles can be applied to future labs and projects.