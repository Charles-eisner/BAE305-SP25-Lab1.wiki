# Laboratory Report for Lab 2 of BAE305 Spring 2024
# Lab 2 – Basic Circuits
* By: Jake Miller and Charlie Eisner
* Turned in: 2/9/25

# Summary

The objective of this lab was to further develop our laboratory skills and continue translating the circuit theory we have learned into application. Specifically, we explored some of the fundamental laws of circuitry, namely Kirchoff’s Voltage Law (KVL), Kirchoff’s Current Law (KCL), and Ohm’s law.  We also explored the concepts of Thevenin voltage and resistance, as well as superposition. To begin, we learned to solder by building a simple circuit of series resistors together, which we used to measure voltage drops over the resistors and prove KVL. We then built a circuit of parallel resistors to test the rest of the aforementioned topics by measuring voltage drops over resistors in parallel, the currents going through each resistor, and Thevenin voltage and resistance equivalents. Ultimately, we found all laws upheld their arguments within a reasonable error that may have been introduced by components and the practices of novice engineers. 

# Materials

- Soldering Station
- Solder
- Solder protoboard
- 1k&Omega; resistor
- 2 x 2.2k&Omega; resistor
- 4.7 k&Omega; resistor
- 5.1k&Omega; resistor
- 6.8k&Omega; resistor
- 15k&Omega; resistor
- 220k&Omega; resistor



# Assembly Procedures
To understand and verify the mathematical laws describing circuit analysis, this lab required the assembly of two circuits: one series and one parallel. First, the series circuit was assembled using the solder protoboard and soldering station. Three resistors, 1K (R<sub>1</sub>), 2.2K (R<sub>2</sub>), and 5.1k (R<sub>3</sub>), were arranged on the protoboard such that one end of both R<sub>1</sub> and R<sub>1</sub> shared a column on the protoboard. This was repeated to connect R<sub>2</sub> and R<sub>3</sub>. See Figure 1. The resistor wires were pulled through the bottom of the board so that the resistors were as close to the board as possible. The board was then flipped, and the ends of each resistor were soldered to the copper bases of each hole. To solder, the soldering tool was heated to 523 degrees F. The soldering tool was pressed to both the wire and copper base to heat them. After a few seconds, a piece of tin solder was pressed to the wire and base to complete the solder. This proved unsuccessful, so the solder was instead placed directly to the tool to heat the solder, the melted tin was then scraped down towards the wire and base to complete the solder. This was completed with varying degrees of success, with some spreading beyond the desired base and wire. The resulting circuit can be seen in Figure 2. The circuit was then connected to the DC power supply set to 10V by power supply alligator clip wires connecting from the DC ports to the R<sub>1</sub> and R<sub>3</sub> wire ends not sharing a column with R<sub>2</sub>. 

![Lab 2 solder board resistor](https://github.com/user-attachments/assets/320fa5a2-72f6-4cdd-9ae1-16a143cbf770)
Figure 1: Protoboard with resistors in series

![Lab 2 solder](https://github.com/user-attachments/assets/71a3a138-1ec3-4332-b1d6-a5db36238671)
Figure 2: Protoboard with soldered resistors

Second, a parallel circuit was assembled on a breadboard. Five resistors, 4.7k (R<sub>1</sub>), 6.8k (R<sub>2</sub>), 15k (R<sub>3</sub>), 220k (R<sub>4</sub>), 2.2k (R<sub>5</sub>), were placed within the breadboard in accordance with the provided circuit diagram. See Figure 3. One end of R<sub>1</sub>, R<sub>2</sub>, R<sub>4</sub>, and R<sub>5</sub> were all placed along the same column so that they would be connected within the board. R<sub>2</sub> and R<sub>3</sub> shared a column so that they would be in series, the R<sub>3</sub>, R<sub>4</sub>, and R<sub>5</sub> were connected to the same column to complete the parallel paths of R<sub>2</sub>+R<sub>3</sub>, R<sub>4</sub>, and R<sub>5</sub>. Wires were placed in the column with only R<sub>1</sub> as well as the column with R<sub>3</sub>, R<sub>4</sub>, and R<sub>5</sub>, to be connection points to the DC power supply. The supply was set to 12V and connected to the open wires using the alligator clip ends of the supply output wires. The completed circuit can be seen in Figure 3. Lastly, to set up the circuit for the analysis of Thevenin calculations, R<sub>5</sub> was removed from the circuit. Later to measure the Thevenin resistance, R<sub>5</sub> was replaced by two wires connected to where R<sub>5</sub> was originally attached, brought together on a separate column, and the power supply was removed. For the Thevenin circuit with R<sub>5</sub> replaced by the closing wires, see figure 4. 

![Lab 2 breadborad wiring](https://github.com/user-attachments/assets/089cc1a6-e0e1-4831-81f8-827d95a709d8)
Figure 3: Breadboard with resistors wired in parallel

![Lab 2 breadboard thevenin](https://github.com/user-attachments/assets/c4a5ce51-3262-4d65-8faa-ac53a1e9f243)
Figure 4: Breadboard with parallel circuit modified for measurement of Thevenin resistance


# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures

To test and understand the mathematical laws governing circuits, the assembled circuits were analyzed empirically using the DMM. Test procedures were broken down into different parts of the lab: part 1, part 2.1, part 2.2, part 2.3.  Part one uses the series circuit, parts 2.1 and 2.2 use the parallel circuit, and part 2.3 uses the Thevenin circuit derived from the parallel circuit. Before beginning part one, each resistor was checked to ensure that the resistance value was within tolerance. Similar to the first lab, this was done by comparing the expected value determined by the color bars printed on the resistor, to the DMM measured resistance when the resistor is measured end to end when free from a circuit.  

For part one, the DMM was used to measure the voltage drop for each element and the current for the whole circuit. First, to measure the voltage drop for each resistor, the DMM was set to DC voltage and then placed in parallel with each resistor. This was accomplished by clamping the DMM to the wires on each end of the resistor while keeping the resistor in the powered circuit. This was performed for each resistor and their voltage drop values were recorded. To measure the current of the circuit, the DMM was added in series to the resistors within the circuit. This was done by adding in the DMM before the first resistor, attaching the DCPS positive output directly to one DMM clamp and the second DMM clamp connecting the DCPS to the circuit. The second DCPS output remained connected to R<sub>3</sub> to close the circuit. The current was read from the DMM set to read mA DC and recorded. 

For Part 2.1, the DMM was used to measure the current through each resistor of the parallel circuit. R<sub>1</sub>, which was in series with the other resistors, was measured the same way the current was found for part one, with the DMM placed in series between the voltage source and the first end of R<sub>1</sub>. The end of R<sub>1</sub> connected to the DMM was removed from the breadboard to ensure the current did not branch through an unwanted column. The current from the DMM on mA DC was read and recorded. This DMM setting was maintained for measuring all resistors. R<sub>2</sub> and R<sub>3</sub> were measured together since they were in parallel with R<sub>4</sub> and R<sub>5</sub>, but in series with each other, meaning they would have the same current. To insert the DMM in series with the resistors, the ends of each resistor that were in the same column (the ends connecting R<sub>2</sub> and R<sub>3</sub> in series) were removed from the breadboard. The DMM was attached to these open ends closing the circuit. See Figure 5. The current was again read and recorded. For R<sub>4</sub> the end connecting the resistor to the column starting the parallel branching was removed and replaced by a small simple wire. The DMM was connected to the open end of this wire and the free end of R<sub>4</sub> to close the circuit with the DMM in series with R<sub>4</sub>. The current was measured and recorded. The same process for R<sub>4</sub> was repeated to get the measurement for R<sub>5</sub>.  

![Lab 2 current measurements](https://github.com/user-attachments/assets/b3237d82-36b2-421f-9bc6-61dc6be8cf7a)
Figure 5: DMM measuring current in series with resistors

Part 2.2 required the measurement of the voltage drop across each resistor. This voltage drop was then to be compared to a calculated voltage drop found from Ohm’s law. The voltage drop across each resistor was found by placing the DMM in parallel with the desired resistor, much the same as in part one. Each voltage was measured in DC and recorded. The calculated voltage drops were found by multiplying the known resistor values by the current found in part 2.1 Again R<sub>2</sub> and R<sub>3</sub> were paired together under one voltage. It was here that it was noted that the calculated voltage for R<sub>4</sub> was much too high. The measured voltage drop was the same as the voltage drops across R<sub>2/3</sub> and R<sub>5</sub>, which is expected of parallel voltages. The calculated R<sub>4</sub>, however, was double what it should have been. In recognizing this, the current across R<sub>4</sub> was measured again using the procedure in part 2.1. This time, however, the DMM was set to μA DC. This allowed for a more accurate reading of the current, as the mA measurement was not specific enough to reflect an accurate measurement.  

Lastly, for part 2.3, the Thevenin circuit was created by modifying the parallel circuit as outlined in the assembly procedures. The Thevenin voltage was measured by placing the DMM in parallel with R<sub>4</sub>, as the parallel branches have a constant voltage. The Norton current was measured by setting the DMM to mA DC and leaving the DMM where it was for the voltage, creating a short circuit reflective of the Norton current. To measure the Thevenin resistance, the circuit was further manipulated as specified in the assembly procedure. The Thevenin resistance was measured across R<sub>4</sub> by connecting to each end of the resistor. Each measurement was recorded. These measured values were then compared to calculated values determined by mathematical circuit analysis. The Thevenin resistance was found by calculating the effective resistance of the circuit with R<sub>5</sub> and the voltage source removed relative to the open terminals created by the removal of R<sub>5</sub>. The Thevenin voltage was calculated by finding the voltage across the parallel components. This voltage was found by subtracting the calculating the voltage drop across R<sub>1</sub> from the voltage provided at the source. Lastly, the Norton current was calculated using Ohm’s law and the calculated Thevenin resistance and voltage. For the calculations see Figure 6. 

![Lab 2 Thevenin calculations](https://github.com/user-attachments/assets/56d7b047-4367-4af2-8ff0-1cb3ee042bd9)
Figure 6: Thevenin Calculations

# Test Results
The results obtained for Part 1 of this lab are shown in the table below.

**Series Resistance Values**
|Resistance (&Omega;)|Measured Voltage Drop (V)|
|----------|----------|
|1000|1.197|
|2200|2.670|
|5100|6.125|

The measured current through the resistors was 1.23mA
   
2. The results obtained for Part 2.1 of this lab are shown in the table below.

**Measured Currents**
|Current Label|Current Measured (mA)|
|----------|----------|
|I<sub>1</sub>|1.83|
|I<sub>2/3</sub>|0.18|
|I<sub>4</sub>|0.00165<sup>***</sup>|
|I<sub>5</sub>/I<sub>L</sub>|1.65|

<sup>***</sup>Designates the value measured after switching the ammmeter to &mu;A


3. The results obtained for part 2.2 of this lab are shown in the table below.

**Voltage Comparisons**
|Voltage|Measured Voltage (V)|Calculated Voltage(V)|
|-----------|----------|----------|
|V<sub>1</sub>|8.43|8.601|
|V<sub>2/3</sub>|3.555|3.924|
|V<sub>4</sub>|3.555|3.608|
|V<sub>5</sub>|3.555|3.63|


**Power Calculations**
|Circuit Element|Calculated Power(mW)|
|----------|----------|
|Source|2.196|
|R<sub>1</sub>|1.54|
|R<sub>2/3</sub>|0.6399|
|R<sub>4</sub>|0.05830|
|R<sub>5</sub>|5.865|

4. The results obtained for part 2.3 of this lab are shown in the table below.

**Thevenin & Norton Equivalents**
||Measured Value|Calculated Value|
|----------|----------|----------|
|V<sub>th</sub>|9.69V|9.518V|
|I<sub>n</sub>|2.60mA|2.505mA|
|R<sub>th</sub>|3745&Omega;|3799&Omega;|


# Discussion

**Kirchoff's Current Law**

Kirchoff’s Current Law states that the sum of the currents going into a node must be the same as the sum of the currents going out of the node. This concept is tested in part 2.1, where we measured currents through each branch of the circuit. Using the following equation

I<sub>s</sub> - I<sub>2/3</sub> - I<sub>4</sub> - I<sub>5</sub> = 0

we found the difference to be negligible. (-0.003 mA). Thus, KCL was upheld. 

**Kirchoff's Voltage Law**

Kirchoff’s Voltage Law states that the sum of the voltage drops around any closed loops must be zero. This concept is also tested in part 2.1, where we measured the voltage drops over each branch of the circuit. Taking the source to be an active element and all resistors to be passive elements, we used the following equations:

V<sub>s</sub> - V<sub>R1</sub> = V<sub>i</sub>
Where i = R<sub>2/3</sub>, V<sub>4</sub>, V<sub>5</sub>

We found this to be true within reasonable error for all loops tested. Thus, KVL was upheld. 

**Power and Energy**

In Part 2.2, we calculated power dissipation in each component and compared to the power generated by the source to see if energy was conserved. Using the following procedure, 

&Psi;<sub>s</sub> - &Sigma;&Psi;<sub>R<sub>i</sub></sub> = 0

We found the difference to be negligible (3.2 &mu;W). Thus, the power supplied was dissipated completely by the circuit components. Energy is conserved. 

**Thevenin Equivalents**

In essence, the Thevenin equivalent voltage, resistance, and current is a simplification of a circuit to be used when connecting a load to the circuit. In part 2.3, we rearranged the circuit by removing the load (R<sub>5</sub>) to measure and calculate these values and found all measured values to be within reasonable error of the corresponding calculated values. 


# Conclusion
In summary, we accomplished our goal of experimentally proving some of the most fundamental laws of circuitry and concomitantly improved our lab techniques. By analyzing both the series and parallel circuits constructed, we found the sum of the closed loop voltages to be zero, proving KVL. Next, we measured the currents through the parallel circuit and found the sum of the currents entering and exiting the nodes to be the same, proving KCL. During this analysis, we also learned to use the &mu;A setting on the DMM when measuring smaller currents to get the most accurate results. Then, we confirmed energy was conserved by doing a power analysis of the circuit. Finally, we proved Thevenin’s Theorem to be true by measuring the Thevenin equivalents and comparing them to the values calculated using the circuit diagram. This lab was an excellent way to link circuit theory with application. 