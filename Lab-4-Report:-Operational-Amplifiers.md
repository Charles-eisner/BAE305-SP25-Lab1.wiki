# Laboratory Report for Lab 4 of BAE 305 Spring 2025

# Lab 4: Operational Amplifiers

By: Jake Miller, Charlier Eisner, and Kyler Kromer
Turned in on 2/24/25

## Introduction

The main purpose of this lab was to be able to learn how operational amplifiers can be used to construct basic amplifier and signal conditioning circuits. Another portion of this lab studies the limitations of Op-Amps. We wanted to build multiple circuits, such as inverting amplifying, low moderate, high gain circuits, voltage follower, and integrating and differentiating circuits. After these circuits were built, we measured the voltage output of the Op-Amp compared to the voltage that was input. We also calculated the voltage gain of the circuit. In this lab, the type of Op-Amp used was the LM741. In order to take the readings, we built the circuits and then used the DMM to take the voltage readings. The outcome of this lab was the different voltage readings and voltage gain. 

## Materials

•	Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ

•	Capacitors: 1nF and 100 nF

•	A 10k trimmer potentiometer

•	An LM741 Op Amp


## Methods

### Assembly Procedures

Many different op-amps were used within this lab, yet they all were based around the LM741 op-amp. The setup connected to the op-amp remained the same throughout each circuit, with the components around the op-amp and their configuration changing to change the type of op-amp. The op amp had 8 pins to connect to, each with an important distinct function.  Connections 2 and 3 functioned as the negative and positive terminals for the op-amp respectively. This is where the inputs of the circuit were connected. At connection 6 was the op-amp output, the result of the op-amp modification. Connections 4 and 7 acted as -15V and +15V inputs respectively and functioned to provide the proper power needed for an op-amp to function. The –15V and +15V inputs were created using two DC power supplies. The DC power supplies (A and B) were both set to 15V, the positive output of A was connected to a red rail on the breadboard, and the negative output of B was set to a different red rail. The negative output of A and the positive output were both set to a grounded blue rail. This created a +15V rail created by the positive output of A and a –15V rail created by the negative output of B. A wire connected the positive rail to the column containing connection 7 and a wire connected the negative rail to the column containing connection 4 of the op-amp. Connections 1, 5, and 8 were left open. With this foundation set, each op amp was built. 

The first circuit, circuit 1, was an inverting op-amp. The circuit was created by looping the output back to the negative input of the op-amp. The output consisted of a wire which connected to one end of a 68k resistor (R2) using a breadboard column and the other end of the resistor in the same column as the negative input at connection 2. The input branch, listed from the op-amp back to the source, consisted of a 68k resistor (R1) and potentiometer. The potentiometer had three connection points, the central prong shared a column with the resistor (R1), connecting to the op-amp, where the other two connected to the +15V rail and –15V rail. Lastly, the positive input of the op-amp at connection 3 was connected to a wire that was grounded. The ground was connected to the blue ground rail created by the power supplies. For circuit 1, see Figure 1.

![BAE 310 Lab 4 Figure 1](https://github.com/user-attachments/assets/85a1c7fa-b250-48a1-b469-b79527ac69d7)
Figure 1: Wiring of Circuit 1 (Note: Va is +15V and Vb is -15V)

Second, circuit 2, was a moderate gain op-amp. Much of the circuit one remained, yet there were some key differences. Most notably, the potentiometer was removed, and the connection of the power source was changed. Instead of the power supplies, the circuit was powered by a function generator. The generator was connected directly to the resistor (R1) which connected to the column containing the negative input of the op-amp. Also important for the circuit, the resistors were switched out for different ones. R1, the resistor on the input branch, was replaced with an 8.2k resistor and R2, the resistor looping back from the output to the input, was replaced with a 330k resistor. The function generator powering the circuit was set to 2kHz and 100mV. Next, Circuit 3, a high-gain op-amp was set up almost identically to circuit 2. Circuit 3 changed the resistor values, as R1 became a 1k resistor and R2 became 1.5M resistor, and the voltage of the function generator from 100mV to 10mV. See Figure 2 for circuit 2.

![BAE 310 Lab 4 Figure 2](https://github.com/user-attachments/assets/c8002a62-817b-4126-ac68-c0d7524a9ced)
Figure 2: Wiring for Circuit 2

Circuit 4 was a voltage follower. To construct this circuit, little was changed from circuit 3. The voltage follower has no resistor in the branch connecting the output back to the input. Therefore, R2 was removed and replaced with a wire. The input branch remained the same with the exception of R1 being replaced with a 68k resistor. See Figure 3. Note, this was not the correct setup for the circuit provided in the lab manual. The voltage follower was meant to have the input branch connecting into connection 3, which was positive. The loop therefore would have fed back into the negative input completely separate from the input branch. This was not caught during the lab and was not changed for the test procedures. 

![BAE 310 Lab 4 Figure 3](https://github.com/user-attachments/assets/ed99cdac-870f-4ec2-b666-b3ea1ad8c338)
Figure 3: Wiring of Circuit 4

Next, circuit 5 was constructed, again mirroring the layout of circuit 3. Circuit 5, an integration op amp, included a capacitor. After circuit 3 was reconstructed, a capacitor (C1) was placed in parallel with R2, connecting back to the negative input from the output. R2 and the capacitor were set in the same columns to ensure they were in parallel. The capacitor had a capacitance of 1nF. Additionally, the resistors were different than in circuit 3: both R1 and R2 were 220k resistors. The function generator was set to 4kHz and 1V peak to peak. Circuit 5 can be seen in Figure 4. Lastly, circuit 6, a differentiating op-amp was constructed. Circuit 6 was again constructed from the circuit 3 layout as a base. For circuit 6, however, R1 on the input branch was replaced by a capacitor. This capacitor was 100nF. R2 was replaced by a 4.7k resistor. The function generator was set to 1kHz and 2V peak to peak.

![BAE 310 Lab 4 Figure 4](https://github.com/user-attachments/assets/ec969a45-5388-4641-96f3-a2ff3081969c)
Figure 4: Wiring for Circuit 5

### Test Equipment

•	DC Power Supply (DCPS) x2

•	Function Generator (F.G.)

•	Digital Multimeter (DMM)

•	Oscilloscope (O-scope)


### Test Procedures
Before constructing and testing the circuits, the resistors and capacitors were measured to ensure they were within tolerance. The resistor values were determined based on the color bands and the capacitors from the number label. They were then measured by the DMM by connecting to each end of the resistor/capacitor. The resistors were measured with the DMM set to ohms DC and the capacitors set to nF DC. The 100nF capacitor was found to be measuring 10nF so it was replaced. All other resistors and capacitors were found to be within tolerance. See Table 1.  

Once circuit 1 was constructed, output voltage was measured at multiple different input voltages. The voltages were set using the potentiometer. Turning the potentiometer regulated the current flow through the input branch, changing the input voltage at the op amp. The DMM was grounded at the black probe by clipping it to an open wire coming out of the grounded rail. The red probe was touched to the exposed wire of R1 between R1 and the potentiometer. This would measure Vi. The potentiometer was then set to the desired Vi and the red probe of the DMM was moved to measure the Vo by touching the probe to the exposed wire of R2 between R2 and the op amp output. This was repeated for input voltages of –15, -14, -12, -5, 0, 5, 12, 14, 15. The input and output voltages were recorded in Table 2. This data was then plotted in excel. See Graph 1 

Circuits 2 and 3 used the O-scope to measure the input and output voltages of the circuit. These voltages were then used to calculate the gain for the circuit. The O-scope was attached to the circuit at two different points in the circuit with two different probes. The first probe was connected to the exposed wire of resistor one where the function generator was connected and connected to CH1 of the O-scope. The second probe was connected to the exposed wire of R2 on the side connecting to the output of the op amp and connected to CH2 of the O-scope. The second clip of each O-scope probe was grounded by connecting it to a wire in the blue grounded rail. The O-scope probe placements can be seen in Figure 2. On the O-scope, both channels were displayed on the window, and measured from center to peak. Once the function generator was turned on, the O-scope was adjusted to balance the waves, and the voltage measurements were taken. The gain was then calculated by dividing the output voltage by the input voltage. This gain was compared to the calculated gain. To obtain the calculated gain, the output voltage was divided by the input voltage, which the output voltage determined by the basic equation for inverting op amps. For the gain calculations for circuits 2 and 3 see Figure 5. The measured gain was much lower than the calculated voltage. The voltage was remeasured, yet the gain was still too low. With some assistance from the lab instructor, the O-scope probes were set to a 10x magnification, and the voltage waves were rebalanced and measured. This remeasurement resulted in a gain much closer to the calculated value. See Figure 6. Circuit 3 followed the exact same procedure. However, the input voltage was difficult to balance on the O-scope, so after some effort adjusting the wave, the input voltage was measured using from the middle of a positive peak to the middle of a negative peak. For this measurement see Figure 7.  

![BAE 310 Lab 4 Figure 5](https://github.com/user-attachments/assets/3211df5e-ff62-4019-8f14-8b4e7931651b)
Figure 5: Calculations for theoretical gain in circuits 2 and 3

![BAE 310 Lab 4 Figure 6](https://github.com/user-attachments/assets/361749e6-1742-4fa4-bb95-a2e6883cdf1d)
Figure 6: Measuring of Circuit 2 on the O-scope before switching the probes to 10x magnification

![BAE 310 Lab 4 Figure 7](https://github.com/user-attachments/assets/16466533-a3cc-464b-84ab-2e955051f078)
Figure 7: Measuring of Circuit 3 on the O-scope with 10x magnification. CH1 measured midpoint to midpoint

For the voltage follower op amp, circuit 4, the input and output voltages should be the same. To confirm this, the O-scope was again used to measure the input and output voltages. Both probes to the O-scope remained the same between circuits 3 and 4, but R1 changed between circuits and the output voltage probe was connected to a wire as R2 was absent from the circuit. Once the F.G. and DCPS were turned on, the waves were balanced and lined up on the O-scope display screen. The scales were adjusted to ensure the boxes measured the same voltage scale. The input and output waves lined up, as can be seen in Figure 8. Next, the peak frequency was determined by observing the behavior of the wave on the O-scope as the frequency was increased on the F.G. The frequency was increased on the generator until the amplitude of the wave began to decrease. To find this frequency the magnitude knob of the frequency on the F.G. was increased. Once the point at which the amplitude of the wave began to decrease was determined, the frequency measured by the O-scope was recorded.  

![BAE 310 Lab 4 Figure 8](https://github.com/user-attachments/assets/00c44a03-d13a-4a97-9295-43e555e9b519)
Figure 8: Voltage reading on O-scope for Circuit 4

The O-scope was also used to measure the input and output voltages of circuits 5 and 6, as seen in Figures 9-14. In circuit 5, the probe measuring the input was connected just after the F.G. and before R1, while the probe measuring the output was connected at the node downstream of the resistor, R2, and the capacitor, C1, in parallel. In circuit 6, the probe measuring the input voltage was connected just after the function generator and before C1. The probe measuring the output voltage was connected just after R2. The scales were adjusted for clarity and to ensure the input and outputs were on the same scale. For both circuits, the F.G. output was switched between sine, triangle, and square waves, and frequency and voltages was fluctuated to evaluate circuit behavior. The results are shown in Figure 9-14. 


## Results 

<img width="382" alt="image" src="https://github.com/user-attachments/assets/63058f1a-da16-4ad6-af46-8984780e8f17" />

Table 1: Tabulation of voltage inputs, outputs, and gain for circuit 1

<img width="384" alt="image" src="https://github.com/user-attachments/assets/f38c1f1f-4cc3-4a89-b50f-0fa782f7787d" />

Graph 1: Voltage Output and Gain vs. Voltage Input

![BAE 310 Lab 4 Figure 9](https://github.com/user-attachments/assets/c4632dd3-3131-4f17-bad0-66ce96dc3885)
Figure 9: Circuit 5 O-scope voltage reading for sine function

![BAE 310 Lab 4 Figure 10](https://github.com/user-attachments/assets/5a4eb669-3617-44a3-a6ce-199f82ba4862)
Figure 10: Circuit 5 O-scope voltage reading for triangle function

![BAE 310 Lab 4 Figure 11](https://github.com/user-attachments/assets/f5334fec-cc4f-46c1-8994-49e673e030a7)
Figure 11: Circuit 5 O-scope voltage reading for square function

![BAE 310 Lab 4 Figure 12](https://github.com/user-attachments/assets/9dfee75e-b7ca-4394-9ba7-b28236389746)
Figure 12: Circuit 6 O-scope voltage reading for sine function

![BAE 310 Lab 4 Figure 13](https://github.com/user-attachments/assets/fe7b4645-2794-4303-bb58-ec43693de3c7)
Figure 13: Circuit 6 O-scope voltage reading for triangle function

![BAE 310 Lab 4 Figure 14](https://github.com/user-attachments/assets/6aa46cee-fa6d-4ff6-99b7-811dcb91e5bf)
Figure 14: Figure 6 O-scope voltage reading for square function

## Discussion

### Inverting Op-Amp Performance

When testing the moderate gain and high gain inverting op-amps, we found the measured gain to be less than the theoretical gain for both of the circuits. For the moderate gain circuit, the measured value was 38, while the theoretical gain was 40.24. In the high gain circuit, the measured value was 1214, while the theoretical gain was 1500. This discrepancy is likely due to real-world op-amp behavior vs. ideal op-amp behavior. The formulas associated with theoretical gain make several assumptions about the op-amp, such as infinite input impedance and zero output impedance, thus no current will flow through- the op amp. In reality, there is high input impedance, but not infinite. Consequently, some current will flow through the op-amp and reduce the gain. This is exacerbated in the high gain circuit, as the 1.5M resistor competes with the resistance of the op-amp.

We also found that the gain was slightly less when a negative voltage was the source, which may be attributed to the accuracy of the LM741. Modern op-amps have better symmetry.


### Differentiating and Integrating Op-Amp Performance

Both the differentiating and integrating op-amps performed their expected functions. While it is difficult to visualize performance with the sine waves due to the slight phase shift in the oscilloscope and the similarity of the sine and cosine waveforms, the plots of the triangular and square waves beautifully showcase the mathematical power of the op-amps.

As can be seen in Figure 13 depicting the triangle wave of the differentiating circuit, the points of the input triangle wave align with the near-vertical lines of the output wave, indicating a high rate of change in the input. When the input square wave in Figure 14 is constant, the output voltage is zero, indicating no change in voltage.

In Figure 10 depicting the triangle waveform of the integrating circuit, the inflection points of the output wave align with the peak of the input triangles. In Figure 11 depicting the square waveform of the integrating circuit, the peaks of the output triangles align with the vertical jumps of the input square wave. This is exactly the opposite of what is seen in the differentiating circuit, which is expected since differentiation and integration are inverse operations.

## Conclusion

This lab taught us how to not only build circuits with different operational amplifiers, but also how the different circuits varied with voltage gain and the voltage difference between what was going into the operational amplifier and what was coming out of the amplifier. This lab also involved using the oscilloscope and function generator and generating different waves to read the voltage gain for the low moderate and high gain circuits. Our results showed that the inverting amplifier changed the sign of the voltage from negative to positive and vice versa, and the voltage gain from the low moderate amplifier was 38 and the voltage gain for the high gain circuit was 1214. We noticed that both voltage gains measured were slightly smaller than the theoretical gain calculated.

This lab did a great job overall of teaching us how to build different circuits with the LM741 Operational Amplifier which involves principles we may see in the future in our career when working with circuits. It also allows us to experiment and see how the voltage gain differs with the actual measured gain compared to the theoretical value.



