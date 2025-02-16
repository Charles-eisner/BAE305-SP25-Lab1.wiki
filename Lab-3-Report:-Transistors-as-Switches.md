# Laboratory Report for Lab 3 of BAE 305 Spring 2025

# Lab 3: Transistors as Switches

By: Jake Miller & Charlie Eisner

Turned in on 2/16/2025

## Introduction

While simple circuits with components like resistors and capacitors have become familiar to us, most real-world applications demand the use of more complex elements, such as the transistor, which is the quintessential component of modern computing. That said, this lab aims to demonstrate a straightforward application of diodes and transistors while developing our efficiency in taking circuit measurements. We first took measurements on a simple series circuit with a switch and an LED, then introduced the transistor and demonstrated its ability to function as a simple switch. For the latter part of the lab, we introduced a potentiometer to the base branch of the transistor to demonstrate its ability to provide variable current gain under different loads, essentially revealing its current-controlling abilities that make it such a powerful tool.

## Materials
• Resistors: 2.2Ω, 270Ω, 1kΩ 

• An LED (any type) 

• A sliding switch (from the Sparkfun inventor’s kit) -- Did not have so replaced with wire

• An electric motor (from the Sparkfun inventor's kit) 

• A NTE 125 diode 

• A 1kΩ trimmer potentiometer 

• A TIP31C transistor

## Methods

### Assembly Procedures
For the analysis of diodes and transistors, four circuits were used. The first circuit consisted of a diode, resistor, and a switch. It is important to note that we were lacking a switch, so a wire was used in its place. The circuit was connected through a breadboard. The following description details the circuit in order. The DC power supply was attached to the positive output to one end of the resistor( 270) via an alligator wire. The other end of the resistor was connected to the long end of the LED by sharing a breadboard column. All connections on the breadboard were connected this way. The short end of the LED was connected to the wire acting as the switch. The latter end of the switch was connected to the negative blue rail. A wire connecting out of the rail was connected back to the power supply via an alligator clip. For the full circuit, see figure 1. 

![Lab 3 figure 1](https://github.com/user-attachments/assets/8ba847fa-3bee-4fa8-9087-6eac5bab51e2)
figure 1: wiring of circuit 1 

The second circuit introduced the transistor. The first circuit up to the LED remained mostly the same and became the collector portion of the circuit.  The only change to is portion was the DC power supply was connected to a wire connecting to a red positive rail, and a wire connected that rail to the resistor to power the circuit. The switch was removed and replaced with a standard wire which connected to the transistor. The transistor had three prongs, each connecting to a different branch of the circuit. Reading left to right, the prongs are for the base, collector, and emitter. The collector (LED portion) was connected to the center prong. The emitter of the circuit was connected to the first prong and consisted of a wire connected to the blue negative rail and back to the power supply, identical to circuit 1. The base branch was connected to the third prong. This branch, listed from the transistor outward, consisted of a resistor (1K) and the wire acting as the switch, connected together by sharing a column. The switch was connected to a wire that connected to the same red positive rail as the collector branch. This allowed both the collector and emitter to be powered by the power supply. This circuit can be seen in figure 2. This circuit, however, did not work because the emitter was connected to the base prong of the transistor and the base in the emitter prong. The transistor was flipped around and the circuit worked as intended. See figure 3 for the corrected circuit. 

![Lab 3 figure 2](https://github.com/user-attachments/assets/90b03d14-43ab-4c2d-a3c0-4b7b83e2b897)
Figure 2: Incorrectly wired transistor (base and emitter switched)

![Lab 3 figure 3](https://github.com/user-attachments/assets/a27ec243-ea09-40ac-9350-d59ab7afebd2)
Figure 3: Correctly wired circuit 2

The third circuit consisted of much of the previous circuit. The difference is from the base branch of the circuit. First the transistor connected to the resistor, similar to circuit 2. Next the resistor was connected to a potentiometer at its middle prong. A potentiometer consists of three prongs, and alters its resistance based on the amount the wiper is mechanically moved along its rotational path. The last prong of the potentiometer was connected to a wire connecting it to the blue rail used to connect back to the negative end of the power supply. The first prong was connected to the wire functioning as the switch. The switch was connected to the red rail connected to the positive output of the power supply. For this circuit, see figure 4. During the testing of this circuit, the LED was broken, see figure 5, and replaced by a similar one. This causes the collector portion of the circuit to look a little different, however the underlying wiring is the same.

![Lab 3 figure 4](https://github.com/user-attachments/assets/a410d238-d74b-4072-b289-e049e40c2921)
Figure 4: Wiring of circuit 4

![Lab 3 figure 5](https://github.com/user-attachments/assets/6b05ec14-7e95-43d4-b774-66018b9dc4c5)
Figure 5: Broken LED

The final circuit consists of much of the same components of circuit 3, however the collector branch of the circuit is altered. The LED is removed and replaced with a motor and diode in series. The diode and motor were attached beginning in the same column as the resistor and ending in the same column as the wire connecting the collector branch to the transistor. Additionally, the resistor (270) was changed out to a different resistor (2.2). This circuit can be seen in figure 6.  

![Lab 3 figure 6](https://github.com/user-attachments/assets/0e63c233-e15c-48c5-b9f5-d89cdfe59611)
Figure 6: Circuit 4 wired with motor and diode

### Test Equipment
• A Digital Multimeter (DMM) 

• A DC Power supply (DCPS) 

### Test Procedures
Before beginning the test procedures, each resistor was checked to ensure it was within tolerance. The resistors were measured from outside of a circuit by the DMM by connecting each probe of the DMM to each wire of the resistor. This measured value was compared to the expected value determined by the color bands on the resistor. Each circuit had a series of procedures necessary to collect data for analysis. The same procedure was completed for each circuit, with the specific components measured on each circuit changing depending on the circuit. First the voltage drop was measured relative to the ground of the emitter. The black end of the DMM was connected via an alligator clip to the wire coming out of the blue rail that connected to back to the DCPS negative output. The wire had a large enough of the sleeve stripped away to have both attached at this point. The measurement was taken at the locations specified on the lab procedures circuit diagram by pressing the red end of the DMM (just probe, no alligator) into the connection point of wire and the breadboard. The DMM was set to DC voltage to take the correct measurements. Next voltage drops across components were taken. To measure the voltage across each component, the component remained in the circuit and the DMM probes were pressed to the wire on either side of each component to take a voltage reading in parallel to the component. The probes, rather than the alligator clips, were used for the sake of time. The DMM was on the DC voltage setting. Lastly, the current through the desired components was measured. To measure the current, the DMM was inserted in series with the component. The first connection of the component and the end connection of the previous component (these ends shared a column) were removed from the breadboard. These free ends were then connected to the DMM probes, see figure 7. The collector branch components were measured for current between the source and the component, and the base branch components were measured for current between the transistor and the component. The DMM was set to measure mA DC but was set to µA DC if the current was low.  

![Lab 3 figure 7](https://github.com/user-attachments/assets/4ac0c9da-e09e-4817-adf9-2e4ecf9ec5c8)
Figure 7: DMM inserted into series with circuit to measure current through base resistor

For the first circuit, the test points T2 and T3 were on each end of the LED. Voltage drops were measured across the resistor, LED, and switch.  The current was measured through the LED. These measurements were taken with both the switch open and closed. See the results on table 1. The second circuit measured test points T2, T3, T5, and T6. T2 and T3 were on each side of the LED and T5 and T6 were across the 1k resistor on the base branch. Voltage drop was measured across the collector resistor, the LED, the base resistor, and the switch. Currents through the LED and base resistor were measured. These measurements were taken both when the switch was on and off. See table 2 for the results of these measurements. The third circuit measured all the same points as circuit 2 except the switch. This circuit utilized the potentiometer to regulate the flow of current through the circuit. Measurements were taken at four points, a dim, midpoint 1, midpoint 2, and full brightness. The voltage values used for these points were determined by analyzing voltage readings from T2. The potentiometer was spun to each extreme, the dim was based on visibility rather than the full turn, and the T2 voltages were recorded at those points for dim and bright. The midpoints were calculated and recorded for T2. The voltage at T2 was set, then each of the measurements were taken. The T2 exact voltages for the midpoints were difficult to obtain spinning the potentiometer, so close values were taken, and the table values were adjusted accordingly. Lastly, the gain was calculated by dividing the LED current by the base resistor current. The measured values are recorded in table 3. Lastly, for circuit 4, the same procedure was followed as for circuit 3. Notably, the motor replaces the LED. The same method to determine midpoints was used for circuit 4. During the current measurement of midpoint 1, the AC current was accidentally measured in place of the DC current. The Gain was calculated by dividing the motor current by the base resistor current. All measurements for circuit 4 were recorded on table 4. The lab procedure does indicate that the T6 voltage rather than T2 was meant to be used to determine midpoints and act as the independent variable. This error was not noticed until data analysis and therefore was too late to correct. Measurements from tables 3 and 4 were condensed into tables 5 and 6, respectively, both of which are visualized in figures 7 and 8. Figure 7 includes two sets of graphs, one set using T6 as the independent variable to demonstrate the error that was made, and the other set using T2 as the independent variable.

## Results

![Lab 3 table 1](https://github.com/user-attachments/assets/81d8ef77-d855-4e45-96a2-bcb714a84b77)

Table 1: Measured values corresponding to circuit 1

![Lab 3 table 2](https://github.com/user-attachments/assets/350f5cd1-20e6-43b5-b4f6-d8f6a1bf782a)

Table 2: Measured values corresponding to circuit 2

![Lab 3 table 3](https://github.com/user-attachments/assets/2f8e2242-0864-4194-a5fd-010e9bf2c7ea)

Table 3: Measured and calculated values corresponding to circuit 3

![Lab 3 table 4](https://github.com/user-attachments/assets/990bc8bc-2879-4264-a9e4-88b3e1599931)

Table 4: Measured and calculated values corresponding to circuit 4

![image](https://github.com/user-attachments/assets/cf49cb66-7373-4ba6-965a-6f432486e314)

Table 5: Condensed data from circuit 3

![image](https://github.com/user-attachments/assets/287cc15c-b13c-47f0-9b0b-7ab701df0e65)

Figure 7: Graphical representations of table 5. Note that T2 was the true independent variable. Measurements with respect to T6 were included, as this is what should have been varied in the lab.


![image](https://github.com/user-attachments/assets/635f13bf-4284-4f01-98b3-6e07ec83bc6b)

Table 6: Condensed data from circuit 4. Note that the red data points indicate where measurements were taken in AC rather than DC.

![image](https://github.com/user-attachments/assets/f8c8cf84-e0cd-48eb-916e-fe81cb81801c)

Figure 8: Graphical representations of Table 6. Data points at T2 = 4.69V were measured in AC and are thus not representative of the trends seen in the rest of the graphs.


## Discussion

### Comparing Current Through the LED in Circuits 1 and 2 

 

We found that in both circuit 1 and circuit 2, the closed-switch current in the LED was the same at ~11.5mA, while the open-switch current was zero for both, despite the LED being directly connected to a separate voltage source and ground. These measurements illustrate the ability of the transistor to function as a switch, as current only flowed through the LED when the switch in the base branch of the transistor was closed.  

 

### Operating in the Saturation Region for Circuit 2  

 

We found the collector-emitter voltage drop (VCE) across the transistor in circuit 2 to be 0.018V when the switch was closed and the LED was on. Meanwhile, the collector current (Ic), which was the current through the LED, was 11.5mA. The saturation region includes the set of VCE  and Ic values where the transistor is fully on, allowing it to function essentially as a switch with a tiny voltage drop and no current control. A visual of this region can be found in figure 9. The measured VCE is negligible, and the current measured is that of the closed switch current through the LED in circuit 1. Thus, we can assume the transistor operates in the saturation region when the switch in circuit 2 is closed. 

 

![image](https://github.com/user-attachments/assets/3bf2fbd9-2906-4493-851c-bd30f57e198f)

Figure 9: Regions of transistor operation. https://electronics.stackexchange.com/questions/220731/output-resistance-of-a-bjt-in-saturation 

 

### Comparing V<sub>ce</sub> and I<sub>c</sub> of the LED and Motor 

 

When comparing the voltage drops over the maximum brightness LED and the full throttle motor, we found the voltage drop over the motor (0.165V) to be significantly greater than that of the LED (0.024V). Meanwhile, the difference between the currents through each component was even larger, with a current of 11.4 mA flowing through the LED and a current of 145mA flowing through the motor. Note that the current through the LED at full throttle in circuit 3 is approximately the same as the current through the LED in circuit 1. This demonstrates the amplifying power of the transistor to meet the current requirements of the component. Say the switch provides just enough current to power the LED; this would mean placing the motor in the same circuit would not receive enough current to power it. Transistors, however, can provide variable gains in current based on the demands of the components.  

## Conclusion

Given these results, we can conclude that transistors are capable of functioning not only as simple switches, but also as current control devices. The switch capability was demonstrated in circuit 2 when the switch through the base of the transistor dictated whether or not current flowed through the collector. While we did have the measuring errors as described in the test procedures, the variable gain/current control capability was still adequately demonstrated in circuits 3 and 4—especially circuit 4. As the motor began to spin at a faster rate, the current was an order of magnitude greater than the current through the LED. Overall, these demonstrations were extremely helpful in taking our knowledge of transistors beyond the classroom.