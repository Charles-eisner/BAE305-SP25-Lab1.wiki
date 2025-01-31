# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Knowing Your Instruments
* By: Charlie Eisner and Jake Miller
* Turned in on 1.31.2025

# Summary
The goal of this lab was to learn how to use different instruments and circuit components within the circuits lab, such as a digital multimeter (DMM) and electrolytic capacitor. However, the goal was not only to learn the use of these instruments but also to interpret their outputs in relation to theoretical circuitry knowledge, as well as mitigate errors in use and uncertainties in values. To begin, a digital multimeter was used to measure the resistance and capacitance of resistors and capacitors, respectively, and comparing those to the expected values. This same procedure was applied to measure voltage provided by a power supply. Finally, a function generator was used to compare AC frequency measurement methods. Ultimately, most measured values of resistance and capacitance were within expected tolerance, with the exception of the 22pF capacitor, which was skewed by the capacitance of the multimeter. Additionally, the third measured capacitor was found to be beyond tolerance. Frequency measurements were consistent among all methods, but there was a discrepancy between amplitude values of the DMM and oscilloscope, which was the result of the DMM measuring the root mean square (RMS) of the voltage output. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
1. 4 Resistors of varying resistance 
2. 10kΩ Resistor 
3. 4 Capacitors of varying capacitance (one electrolytic) 

# Assembly Procedures
The DCPS was set up by plugging it in, manipulating the current knob to the lowest setting, then using the voltage knob to set the voltage to the desired value. The DMM was used to measure each voltage by inserting the probes directly into the DCPS in the ports with the corresponding colors. 

The 10K resistor was attached to the F.G. using allegator clip wires that attached to the F.G. output port via a screw mechanism designed for the F.G. Each allegator clip was attached to each wire of the resistor. The O-scope was connected to the system along the wires of the resistor by a probe designed for the o-scope. One side of the probe connected to one end of the resistor wire by an allegator clip and the other clamped to the other using a hook. The probe was attached to the CH1 output of the O-scope. The F.G. and O-scope were plugged in, and adjusted to read the desired values. The F.G was set to sinusoidal wave form, and the knobs controlling frequency and voltage were adjusted. The “Fine” knob was adjusted to the maximum marked on the F.G. The frequency knob was adjusted to the marked 2KHz value, but later needed to be adjusted as the label on the F.G. was not accurate to a measured 2KHz. The O-scope was set to CH1 then the knobs were adjusted to get a clear picture of the wave. First the trigger knob was adjusted to balance the signal into identifiable individual waves. The Volts/Div knob and Sec/Div knobs were adjusted to scale the height and width of the wave to adequately fit the screen. The horizontal and vertical knobs were used to center the wave to the display squares 


# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012 (O-Scope)
3. Function Generator (F.G.)
4. Power Supply (DCPS)

# Test Procedures
First, the value of the four non-10K resistors were analyzed. The resistors were evaluated for their manufactured resistance then measured. To determine their manufactured resistance values, the resistors were visually inspected for their color bands. These bands were interpreted using a color chart provided in the lab. The first two bands were interpreted as numeric values, the third as a multiplier, and the fourth as the tolerance band. Once the Min/Max range was determined for the resistor, the resistor was measured using the DMM reading resistance. The resistor was removed from the breadboard and lain on the lab table. The resistor was measured holding each of the measuring probes to each wire end of the resistor. Whether this value was in or out of the expected range was recorded. This process was repeated for all four resistors.  

Next, the Capacitors were analyzed in a similar manner. Notably, the capacitors’ value was determined using printed numbers and a letter. The electrolytic capacitor was marked with its capacitance directly. The capacitors were measured with the DMM while removed from the breadboard. The value of each reading was recorded. 

Third, the output values of the DCPS were measured via DMM and compared to the set values on the device. The power supply was set to the display values of +1.5V, +7.0V, and +12V. The DMM measurements at each point were recorded. A switch on the back of the DCPS was then flipped to measure 3.3 and 5.0V values.  

Lastly, the o-scope and DMM were used to measure the outputs of the function generator. Four methods of measurement were used to determine the voltage and frequency values. First, the on screen squares were used to determine the horizontal distance between peaks of different waves (frequency), and the vertical distance between the highest and lowest point of the wave. The horizontal axis was time, so the inverse was taken and recorded to be frequency. The vertical axis was voltage, so values were recorded directly. Second, a cursor button on the o-scope allowed for cursors to be adjusted using the horizontal and vertical knobs. Each cursor read a voltage or time where it was located on the display. The Frequency and voltage was recorded by moving the cursors to the same locations in which the graphical grid measurements were taken. Third, A measure button was selected on the o-scope, and a voltage and time were noted on the display. Fourth, the DMM measured across the resistor, pressing the each probe to an end of the resistor wire. The O-scope and F.G. remained connected to the resistor. The voltage was much lower than the other measurements, it was then recognized that the prior measurements of voltage read from lowest to highest point, rather than from the midpoint to the peak—as per the definition of amplitude. The first three measurements of voltage were divided by SQRT(2) to adjust for this mismeasurement as per RMS.  

# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Color Code|Expected Resistance (&Omega;)|Minimum-Maximum Range (&Omega;)|Measured Resistance (&Omega;)|
|----------|----------|----------|----------|
|Brown-Black-Black-Gold|10 ± 5%|9.5 - 10.5|10.2|
|Brown-Green-Brown-Gold|150 ± 5%|142.5 - 157.5|148.5|
|Green-Brown-Red-Gold|5100 ± 5%|4845 - 5355|4996|
|Red-Red-Green-Gold|2.2M ± 5%|2.09M - 2.31M|2.21M|

   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Label|Expected Capacitance (&mu;F)|Minimum - Maximum Range (&mu;F)|Measured Capacitance (&mu;F)|
|----------|----------|----------|----------|
|10 &mu;F|10 &mu;F|NA|10.9|
|105Z|1 +80%, -20%|0.8-1.8|1.094|
|102K|0.001 ± 10%|0.0009-0.0011|<p style="color:red">0.00137</p>|
|22J|2.2*E-6 ± 5%|(20.9-23.1)E-6|<p style="color:red">330E-6</p>|

**Power Supply Test**
|Power Supply Set Voltage (V)|DMM Measured Voltage (V)|
|----------|----------|
|1.5|1.49|
|7.0|6.99|
|12.0|12.0|
|3.3|3.392|
|5.0|5.17|
|12|11.98|

**Oscilloscope Measurements and Frequency Test (Set at 2kHz)**
|Measurement Method|Measured Amplitude (V)|Measured Frequency (kHz)|
|----------|----------|----------|
|Counting Squares|5.999|2|
|Moveable Cursors|5.849|2|
|Measurement Features|5.899|2.028|
|DMM|3.975V|2.005|


# Discussion

When measuring the voltage output of the power supply with the DMM, we found the DMM reading to be within a reasonable tolerance (< 5%) for all tested values. This was expected, as the power supply should be precise to ensure functionality and safety. 

When measuring the voltage drop on the 10kΩ resistor supplied by the function generator, there was a discrepancy between the measured value from the O-Scope and the DMM. We determined this difference was due to the O-scope's amplitude corresponding to the voltage drop when current was at its peak in one of the alternating directions, whereas the DMM calculated the effective voltage drop using the Root Mean Square (RMS) voltage of the AC, which is essentially the effective voltage drop.  

# Conclusion
In summary, we accomplished our goal of becoming more familiar with the laboratory equipment and basic electrical components relevant to this class. We found all resistors to be within tolerance, and we realized measuring capacitors with extremely small values is difficult with a DMM due to the intrinsic capacitance of the device. The measurements of the power supply were as expected, and all frequency measurements/calculations were within reasonable error of the expected 2kHz set by the function generator. Finally, the calculated RMS value found by using the amplitude from the O-Scope was within reasonable error of the DMM reading. 