# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 4 – The Brain: Microcontrollers
By: Kynady Thomas and Natalie Cupples

March 4, 2025

# Summary 
The goal of this lab is to learn how to use Op Amps to construct basic amplifier and signal conditioning circuits and to observe the performance limitations of the devices. To achieve our goal, we built inverting amplifying circuits, low, moderate, and high gain circuits, a voltage follower, and integrating and differentiating circuits. Finally, we created a repository in github to store our lab report detailing our results. This report is stored in this repository as a wiki. 

# Materials DONE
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

**Part 1-Limits of Op Amps**
1. Build the unity gain inverting op amp circuit shown in figure 2.
![image](https://github.com/user-attachments/assets/69256f20-b4fb-46f5-a6de-48678931748c)

   a) Drive the voltage divider with the positive and the negative voltage supplies. To collect Vo vs Vi data, adjust the potentiometer to change the input voltage. Take at least 9 Vi values as you change the output from negative to positive saturation points and record the results in a table.

   b) Create a graph showing the scattered points around the line for the expected gain.

2. Build the moderate gain inverting op amp circuit shown in figure 3. The function generator is connected to Vi and use the oscilloscope to plot Vi and Vo in channels 1 and 2, respectively.
![image](https://github.com/user-attachments/assets/eb1b08ba-613d-4dbf-b89f-9ed5b756279f)

   a) Measure and calculate the gain of the circuit using the oscilloscope.

3.Build the high-gain inverting op amp circuit displayed in figure 4. Repeat tests from step 2 and record the data.

![image](https://github.com/user-attachments/assets/e5b71f88-fdae-489f-a47a-57989c5ec5a8)

**Part 2-Op Amps and Frequency Response**
1. Build the circuit shown in figure 5.

![image](https://github.com/user-attachments/assets/754343f9-3b67-4561-ad3e-3246f04bed1c)

   a)Verify the the input and output voltages are the same. Connect the function generator to Vi and the oscilloscope to Vi and Vo to collect Vo vs. Vi data.

   b) Estimate the gain for this circuit. Increase the frequency to find the frequency limit. Record the limit.

2. Build the integrating op amp circuit shown in figure 6.
![image](https://github.com/user-attachments/assets/9e623e16-5e13-46ee-817b-c55ad5bbab15)

   a) Connect the function generator to observe the input and output wave forms for 10 kHz, 2Vp-p, sine, square, and triangle waves.

   b)Change the voltage and frequency to observe the differences. Note any differences found.

3. Build the differentiating op-amp circuit shown in figure 7. 
![image](https://github.com/user-attachments/assets/91f9b60a-f9b5-440c-a7da-acf71ab39416)

   a) Connect the function generator to observe and sketch the input and output waveforms for 1 kHz, v2Vp-p, sine, square, and triangle waves.

   b) Change the voltage and frequency to observe differences. Note any found.

# Test Equipment DONE
1. Oscilloscope

# Test Procedures
**Part 1-Limits of Op Amps**
1. Build the circuit shown in figure 2.

   a) Drive the voltage divider with the positive and negative voltage supplies. Adjust the potentiometer to change the input voltage to collect Vo vs. Vi data. We recorded values at Vi=-15,-14,-12,-5,0,5,12,14,15.

   b) Create a graph displaying the results.

2. Construct the circuit shown in figure 3. Connect Vi to the function generator and use the oscilloscope to plot Vi and Vo in channels 1 and 2, respectively.

   a) Measure and calculate the gain of the circuit using the oscilloscope.

3. Build the circuit shown in figure 3. Connect the function generator to Vi and use the oscilloscope to plot Vi and Vo in channels 1 and 2.

   a) Use the oscilloscope to measure and calculate the gain of the circuit.

**Part 2-Op Amps and Frequency Response**
1. Build the circuit shown in figure 5.

   a) Verify that the input and output voltages are the same. To collect Vo vs. Vi data, connect the function generator to Vi and the oscilloscope to Vi and Vo.

   b) Estimate the gain for this circuit. Increase the frequency using the function generator to find and record the frequency limit of the 741 op amp.

2. Build the circuit shown in figure 6. 

   a) Connect the function generator to observe and sketch the input and output wave forms for 10 kHz, 2Vp-p, sine, square, and triangle waves.

   b) Adjust the voltage and frequency to observe changes in the waveforms. Note any differences.

3. Build the circuit shown in figure 7.

   a) Connect the function generator to observe and sketch the input and output wave forms for 10 kHz, 2Vp-p, sine, square, and triangle waves.

   b) Adjust the voltage and frequency to observe changes in the waveforms. Note any differences.

# Test Results DONE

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

![](https://media-hosting.imagekit.io//ef0ad237614b4f78/Screen%20Shot%202025-02-24%20at%205.29.48%20PM.png?Expires=1835044411&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=XjZ4SgL4O0BlYmDQKoz26lDCLC1Gg5hI8-6Y3~4NPozuZkvB5nc5IZKRCm8E7t-7ELvEUnC2rfqBFFLsroaOniu6ALe7qby3BkoopJcsmGwNZRB2GOoDZFG9WFOfWpyw6nk6Qzz8ozYS5F8Y~yjdwXfRz7bBW57Ha7Eu2TZWRvflJ0l9tmEJtue5t8FvlMI5xaWE5ckTIsPyf022xJUJ4nz01C9i-uEaLl8dLcz-x5qakfrbDJlzA753Lb5LhWCEyxySI-1w-ECjwnlcGj~Uxxph4PHytCVBw3twDCNUMN0q8liuh3vts8liv7XJMRKy-4dgAaLwesfPbcA2-B3eqA__)

# Discussion
We were able to determine that all resistors and capacitors fell within the tolerance, as shown in Table 1. When collecting the Vo vs. Vi data, we found that as Vi increases, Vo decreases, as shown in Table 2 and the scatterplot. Some points of interest from this data are when Vi=14 and 15 (and -14 and -15), the values are very similar, indicating that the voltage out has reached a maximum (and minimum). For part 1.c of this lab, the oscilloscope had the voltage gain at about -50 V. However, when we actually calculated this value, we got -40.244 V. Similarly, for #2, the oscilloscope showed a voltage gain of about -1000 V when we found it to be -1500 V. We also determined that op-amp circuits with higher resistance loads tend to have more accurate maximum output voltages. In addition to this, we learned that while usually negligible, LM741 op amps are not perfectly symmetrical and can vary by 1 or 2 volts. 

For part 2 of this lab, we had trouble with finding any values for the three different circuits (Dr. Jarro said something might be wrong with our breadboard). However, for 1.a, we calculated that the estimated voltage gain is 1.1 V and the frequency limit is 15 kHz for the 741 op amp. We did not get to finish the remainder of the lab.



# Conclusion
In summary, all of the resistors and capacitors fell in tolerance and were okayed to use in the lab. For Part 1, we determined that when the voltage in increases, the voltage out decreases given a unity gain inverting op amp circuit. We also found that when given a moderate/high gain inverting op amp circuit, the voltage gain is Rf/Rin. These values calculated out to be 40.244 V and 1500 V for 1.c and 2, respectively. For Part 2 of the lab, we determined that the voltage gain for 1.a is 1.1 V and that the op-amp has a frequency limit of about 15 kHz. 


