### **Lab 10 - Android Programming**
By: Jared Looney & Jimmy Morelli
***

**Summary**

In this lab, we looked into an easy method for creating apps to be used on an Android smartphone. MIT's App Inventor has a simple interface that allows users to add components and use puzzle piece blocks to program the app. Our group created an app that is a verbal interpreter. The user speaks a phase in English, the phrase is displayed on the screen, the user clicks the translate button, the phase is displayed in Spanish, the user clicks the speak button, and finally the translation is spoken aloud for the user. It can used by travelers when they are abroad or also for employer/employee communication.

**Materials**

* Laptop with MIT App Inventor

**Assembly Procedures**

1. Open App Inventor and create a new project

2. In the Designer tab, add the following components in the following order: Label, Button, Label, Button, SpeechRecognizer, YandexTranslate, TextToSpeech.

3. Change the text in the first label to "To be translated," the text in the first button to "Click to translate," the text in the second label to "Translated," and the text in the second button to "Click to pronounce." The .aia file is located in the code section comments. See the image below.

![bae305_lab10 1](https://user-images.githubusercontent.com/46796759/55427677-8137a700-5555-11e9-8991-4e374548653d.JPG)

4. Go to the Blocks tab and add a when statement for the first button that call the speech recognizer when pushed.

5. Add a when statement for after the speech recognizer gets the text. This statement will call the translator and assign the text to be translated to the first label. 

6. Add another when statement for after the translator gets the translation. This should call the text to speech and give it the translation. It will also assign the translated text to the second text box.

7. The finished program should look like the image below.

![bae305_lab10 2](https://user-images.githubusercontent.com/46796759/55427675-8137a700-5555-11e9-8fbc-6a2577d84501.JPG)

**Test Equipment**

* Android smartphone

**Test Procedures**

1. Open the Connect tab and select AI Companion.

2. Enter the displayed code on the Android smartphone.

3. Click the translate button and speak a simple word like "Hello" then click the pronounce button

4. Repeat step 3, but with a harder phrase like "How are you today?"

**Results**

The app displayed the spoken phrases as text on the screen. When translated, the Spanish phrase as displayed as text as well. When the pronounce button was clicked, the Spanish phrase was spoken on the phone speaker. See the image below for an example.

![8d825387db6448948b7c08cf2d4f13da](https://user-images.githubusercontent.com/46796759/55584597-90079080-56f2-11e9-9f87-d784d39c62d8.png)

**Discussion**

Overall, this lab gave us a good look at how simple app development can be with tools like App Inventor. Our translator app was fairly easy to program and when tested, it performed as expected. There were a few challenges such as determining which order components should go in and which block statements to use. These issue were solved quickly with trial and error.