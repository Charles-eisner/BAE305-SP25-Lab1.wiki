# Laboratory Report for Lab 4 of BAE 305 Spring 2025

# Lab 4: Operational Amplifiers

By: Jake Miller, Charlier Eisner, and Kyler Kromer
Turned in on 

## Introduction

## Materials

•	Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ
•	Capacitors: 1nF and 100 nF
•	A 10k trimmer potentiometer
•	An LM741 Op Amp


## Methods

### Assembly Procedures

Many different op-amps were used within this lab, yet they all were based around the LM741 op-amp. The setup connected to the op-amp remained the same throughout each circuit, with the components around the op-amp and their configuration changing to change the type of op-amp. The op amp had 8 pins to connect to, each with an important distinct function.  Connections 2 and 3 functioned as the negative and positive terminals for the op-amp respectively. This is where the inputs of the circuit were connected. At connection 6 was the op-amp output, the result of the op-amp modification. Connections 4 and 7 acted as -15V and +15V inputs respectively and functioned to provide the proper power needed for an op-amp to function. The –15V and +15V inputs were created using two DC power supplies. The DC power supplies (A and B) were both set to 15V, the positive output of A was connected to a red rail on the breadboard, and the negative output of B was set to a different red rail. The negative output of A and the positive output were both set to a grounded blue rail. This created a +15V rail created by the positive output of A and a –15V rail created by the negative output of B. A wire connected the positive rail to the column containing connection 7 and a wire connected the negative rail to the column containing connection 4 of the op-amp. Connections 1, 5, and 8 were left open. With this foundation set, each op amp was built. 

The first circuit, circuit 1, was an inverting op-amp. The circuit was created by looping the output back to the negative input of the op-amp. The output consisted of a wire which connected to one end of a 68k resistor (R2) using a breadboard column and the other end of the resistor in the same column as the negative input at connection 2. The input branch, listed from the op-amp back to the source, consisted of a 68k resistor (R1) and potentiometer. The potentiometer had three connection points, the central prong shared a column with the resistor (R1), connecting to the op-amp, where the other two connected to the +15V rail and –15V rail. Lastly, the positive input of the op-amp at connection 3 was connected to a wire that was grounded. The ground was connected to the blue ground rail created by the power supplies. For circuit 1, see Figure 1.

Second, circuit 2, was a moderate gain op-amp. Much of the circuit one remained, yet there were some key differences. Most notably, the potentiometer was removed, and the connection of the power source was changed. Instead of the power supplies, the circuit was powered by a function generator. The generator was connected directly to the resistor (R1) which connected to the column containing the negative input of the op-amp. Also important for the circuit, the resistors were switched out for different ones. R1, the resistor on the input branch, was replaced with an 8.2k resistor and R2, the resistor looping back from the output to the input, was replaced with a 330k resistor. The function generator powering the circuit was set to 2kHz and 100mV. Next, Circuit 3, a high-gain op-amp was set up almost identically to circuit 2. Circuit 3 changed the resistor values, as R1 became a 1k resistor and R2 became 1.5M resistor, and the voltage of the function generator from 100mV to 10mV. See Figure 2 for circuit 2.

Circuit 4 was a voltage follower. To construct this circuit, little was changed from circuit 3. The voltage follower has no resistor in the branch connecting the output back to the input. Therefore, R2 was removed and replaced with a wire. The input branch remained the same with the exception of R1 being replaced with a 68k resistor. See Figure 3. Note, this was not the correct setup for the circuit provided in the lab manual. The voltage follower was meant to have the input branch connecting into connection 3, which was positive. The loop therefore would have fed back into the negative input completely separate from the input branch. This was not caught during the lab and was not changed for the test procedures. 

Next, circuit 5 was constructed, again mirroring the layout of circuit 3. Circuit 5, an integration op amp, included a capacitor. After circuit 3 was reconstructed, a capacitor (C1) was placed in parallel with R2, connecting back to the negative input from the output. R2 and the capacitor were set in the same columns to ensure they were in parallel. The capacitor had a capacitance of 1nF. Additionally, the resistors were different than in circuit 3: both R1 and R2 were 220k resistors. The function generator was set to 4kHz and 1V peak to peak. Circuit 5 can be seen in Figure 4. Lastly, circuit 6, a differentiating op-amp was constructed. Circuit 6 was again constructed from the circuit 3 layout as a base. For circuit 6, however, R1 on the input branch was replaced by a capacitor. This capacitor was 100nF. R2 was replaced by a 4.7k resistor. The function generator was set to 1kHz and 2V peak to peak.



### Test Equipment

•	DC Power Supply (DCPS) x2
•	Function Generator (F.G.)
•	Digital Multimeter (DMM)
•	Oscilloscope (O-scope)


### Test Procedures

## Results 

## Discussion

### Inverting Op-Amp Performance



### Differentiating and Integrating Op-Amp Performance

## Conclusion

<img width="16" alt="image" src="https://github.com/user-attachments/assets/d33043eb-422d-4f17-87b6-482c1244e167" />



