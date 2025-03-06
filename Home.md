# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 5 – The Brain: Microcontrollers
By: Kynady Thomas and Natalie Cupples

March 4, 2025

# Summary
The goal of this lab is to learn the basics of using microcontrollers using an Arduino. The Arduino IDE software was used to program, compile, and upload code to the Arduino. The code must be compiled with a compiler specific to the board being used. LEDs were controlled using pulse width modulation, via code that was uploaded to the Arduino IDE. This lab uses a photoresistor, which changes resistance depending on the light being sensed. In addition, the LED was also controlled via code and potentiometer.

# Materials 
*  A 300 &Omega resistor
*  A computer running Arduino IDE
*  A SparkFun Inventor's Kit:
   - RedBoard
   - Photoresistor
   - An LED
   - A 10 k&Omega potentiometer
   - A momentary button
   - A 10 k&Omega resistor


# Assembly Procedures
**_Part 1-Blinking an LED_**
1. Place RedBoard and breadboard onto the sparkfun base. The breadboard is attached using adhesive included in the kit, and the RedBoard is attached using two screws.
2. Connect the RedBoard to the computer and start the Arduino IDE and the computer.
3. Connect the Arduino UNO to the computer (Tools>Board>Arduino UNO) and the correct COM port (Tools>Port>COM?).
4. Open the blink program (File>Examples>Basics>Blink) and download it onto the Arduino.
5. Place a 330 ohm resistor and an LED in series on the breadboard to pin 13 on the RedBoard. Connect to ground. 

_**Part 2-Controlling an LED with a potentiometer**_
1. Open the Analog Read Serial sample program (Examples>Basics>AnalogReadSeriel) and upload it to the Arduino.
   a) Without taking apart the circuit in part 1, connect the potentiometer to power with the variable resistance pin (the middle pin) connected to A0. 
   b) Verify that the program is operating properly using the serial monitor (Tools>Serial Monitor). Verify that the Baud Rater is 9600bps. 
   c) Include the code to control the LED and set the blinking time to the value found in part b.
![](https://media-hosting.imagekit.io//ffaac69d753f469b/IMG_5786.jpg?Expires=1835836224&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=mAsy8mUy8DvWkbUlkZqCkns-B8UyLFdZIoIgHR20pbHgfwhBo7atHqh6YwqEBQJZWssyVy6UvkBQL-N3Qq8YPN-rHAcS27YRng7kP8Blqa5QH~mIUxRhYrpsEDtjjhBivrvZ2PK0ohRnNb8wTdDHxQq2XEIdwKjQZjoqVIJso78NtwSKhRL9MQER1eGT~7NjANoQwqw3z9prs~lcLeTqVUDjpxufwkqXN3H68lqO14u9qZJ6J1lpwCfnX~9rU9BCkrtryHO6qKfqqdMVtgLb5PBrnKqUK0OIb7V0PsJrOFe6jESjWGGBqL1DSDDvZ44oaXr5-SXJKgkhWXh5MUfC-w__)

**_Part 3-Controlling an LED with a photoresistor_**
1. Replace the potentiometer with a photoresistor placed in series with a 10 k&Omega resistor. Use the program from part 2. Connect the photoresistor to the 5V pin, the resistor to ground, and A0 to the node between them. The analog input should be connected to the node between the photoresistor and the resistor.
2. Use different objects to block the light on the photoresistor.
3. Use and if else statement to turn the LED on only when the brightness sensed by the photoresistor is low (as a nightlight would work). The following if else statement was added to the code:

if(sensorValue > 650) { 
 digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW 
//run if true 
} else 

**_Part 4-LED dimmer using PWM_**
1. Using the circuit from part 2, change the LED pin to one that is PWM capable. We used A11
2. Read the voltage from the potentiometer and map the voltage value. The following code was added: 
sensorValue = map(sensorValue, 0, 1023, 0, 255);
analogWrite(LED, sensorValue);
![](https://media-hosting.imagekit.io//9eeed60092924028/IMG_5822.PNG?Expires=1835836242&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=AM5d1xqdaRJTqK~~egINkONAuEHWd3FYUOSEP4vP0wtnf~Fw6i~kuCE5oZTHtTBiUdqS1kaS9d~4XsYv-hjsHqC3k2y66TOIRJbzeLLSgNotcQCHydgSgEmeRvrYHUOsAgAOfgH7BWis5ky9SrxiB5OO9b1MPqzj~WHkLpW4x8Ml01rqTEWEtgKYqhndmhxzl2yrkGelwoEC73HPVJJnlGg1iiqGYzpi8Um4OnoVlk8QWcPva9INe3Gh3UWDOIwVMB8ua~pYQnCnOxbi2AfDOqzLUSw8t2Bb7wiMMEFXXHnwAa3j9lTM~LakFegfIqh-cWsJZRl3dLGOUrp7XmDHlA__)

# Test Procedures
**_Part 1-Blinking an LED_**
1. Assemble the RedBoard and the breadboard onto the sparkfun base.
2. Connect the RedBoard to the computer and start the Arduino IDE on the computer.
3. Select the board Arduino UNO and the correct COM port.
4.Open the blink program and download it to the Arduino UNO.
5. Connect a 330 &Omega resistor and an LED in series to pin 3 in the RedBoard. Connect to ground.
6. The LED flashed with a delay from the code. Decrease the delay until the LED stops blinking (the LED appears to be On all the time). This was approximately 15ms.

_**Part 2-Controlling an LED with a potentiometer**_
1. Open the Analog Read Serial program. Upload and run it on the Arduino.
 
   a) Using the circuit from part 1, connect the potentiometer to power (5V and Ground) with the variable resistance pin connected to A0.

   b) Verify that the program is operating properly using the serial monitor. Verify that the Baud Rate on the serial monitor is 9600bps. 

   c) Include the code to control the LED and set the blinking time to the value read from the potentiometer. The potentiometer read 320. 

**_Part 3-Controlling an LED with a photoresistor_**
1. Use the program from part 2 and replace the potentiometer with a photoresistor in series with a 10 k resistor. Connect the 5V pin to the photoresistor, ground to the resistor, and A0 to the node between them. The analog input should be connected to the node between the photodetector and the resistor. 
2. Use different objects to block the light on the photoresistor. The results were recorded in Table 2.
3. Use and if else statement to turn on the LED only when the brightness sensed by the photoresistor is low. 

**_Part 4-LED dimmer using PWM_**
1. Use the circuit from part 2 with the potentiometer. Change the LED pin to one that is PWN capable.
2. Read the voltage from the potentiometer (using the Arduino software) and map the voltage value, from 0 to 1023, to a value from 0 to 255. 

# Test Results
The results obtained for step 1 of this lab are shown in the table below.

**Table 1-Resistor Values Table**
|Expected Value|Measured Value|
|----------|----------|
|330 &Omega;|326 &Omega;|
|10 k&Omega;|9.8 k&Omega;|

2. The results obtained for step 2 of this lab are shown in the table below.

**Table 2-Light vs Analog Values Table**
|Object|Analog Value|
|----------|----------|
|Flashlight|1012|
|Natural Light|964|
|White Paper|853|
|Book|632|
|Hand|334|
|Foam|158|
|Paper Towel Dome|71|
|Coat|0|


# Discussion
In part 1 of the lab, we were tasked with decreasing the delay in the uploaded code to a point where the light is still blinking, but appears to stay constant. We found this value to be approximately 15 ms. The "persistence of vision is when the eye cannot distinguish the individual flashes, so the human eye perceives it as a continuous light.
This "persistence of vision" can be found in other visual displays, such as animation and film production. In film production, this method is used to create smooth motion. An analog signal is a continuous wave that varies over time, which means it has an infinite number of values within a range. The analog signal is typically a smooth curve, as opposed to the steps found in a digital signal. A few real-world examples of analog signals are sound waves and temperature readings on a thermometer. A digital signal only has specific values (on or off), usually 1s and 0s. Digital signals can be found in computers and microcontrollers. In addition, we found that when using the potentiometer to control the blinking time, the Serial Monitor reads 0 when the potentiometer is all the way down and it reads 1023 when it is turned all the way up. In part 3, we observed that the LED turned on immediately after blocking the light because there was no delay in the code. In addition, we observed that the LED turns off immediately after the object was removed for the same region. In part 4, we observed that the period of the wave increased as the brightness of the LED increased.

# Conclusion
In summary, all of the resistors fell in tolerance and were okayed to use in the lab. For Part 1, we determined that to give the visual that the LED remains constantly lit, we had to decrease the delay to 15 ms. For Part 2, we learned how to control an LED using a potentiometer and found that the value given by the Serial Monitor was 320. For Part 3 of this lab, we used multiple objects to cover a photoresistor and recorded the values that each one produced. We were able to get readings from 0 to 1012. We also wrote and used a short code to turn on the LED when the brightness was low. For Part 4, we used the same circuit as before and mapped the voltage values from 0 to 1023 to 0 to 255. We then illustrated these values with the oscilloscope. 

