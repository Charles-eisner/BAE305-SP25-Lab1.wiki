# Laboratory 5 Report, BAE 305, Spring 2025

Written By: Jake Miller & Charlie Eisner

Turned in on 3/4/2025

## Intro

In this lab, we took another step further into modern circuitry by experimenting with a microcontroller and exploring how analog signals are effectively converted to digital signals, as well as the applications of such technology. We first began by connecting an LED to an Arduino in a way that we could control the blinking speed via code. We found that there is a point when the LED begins blinking so quickly we are unable to perceive it. Then, we started our exploration of analog-to-digital conversion by using a potentiometer to control the blink speed of the LED. Next, we used a photoresistor and its voltage output to control when the LED came on. Finally, we used an oscilloscope while controlling the brightness of an LED to view the basis of analog-to-digital conversion: pulse width modulation.

## Materials

•	A 330 resistor

•	A 10k resistor

•	A RedBoard (SparkFun)

•	A Photoresistor (SparkFun)

•	An LED (SparkFun)

•	A 10k Potentiometer (SparkFun)


## Methods

### Assembly Procedures

To better understand the functions of a microcontroller, multiple circuits were constructed using the many ports on the controller. Additionally, codes written through Arduino IDE were uploaded to the microcontroller, the RedBoard (which is an Arduino Uno), to control the circuit. The RedBoard connected to the computer through a USB connection that was supplied in the SparkFun kit. This connection was utilized for all circuits. Arduino IDE was set up already on the computer, so the preliminary step to establish connection between the board and the computer were not needed. The connection, however, did experience some interruptions, so the connection was at times reset by unplugging and re-plugging. In Arduino IDE, the connection could be reestablished by navigating to tools-> board-> board manager, then selecting the correct Arduino and port. 

The first circuit consisted of a resistor and LED in series. Wired into a breadboard, the 330 resistor and LED connected to red and black rails through wires, as seen in the previous lab and the resistor and LED shared a breadboard column at one end only to place them is series. The red rail connected to digital pin 13 on the RedBoard, and the black rail was connected to ground. For circuit 1, see Figure 1. Circuit 1 was accompanied by a prewritten code supplied by Arduino IDE. This code, “blink” was downloaded onto the computer by following the path file-> examples-> basic-> blink, then uploaded onto the RedBoard. 

![BAE 305 Lab 5 Figure 1](https://github.com/user-attachments/assets/5c5a5ee3-166b-4e1a-a69f-193258bd1be1)

Figure 1: Schematic of circuit 1

Circuit 2 consisted of circuit 1, along with the additional connection of a potentiometer. The potentiometer was connected into the breadboard, then each of the prongs were connected to the larger circuit. The outer prongs were connected to the red and black rails, to power and ground them respectively. The middle prong was connected to the A0 analog pin on the RedBoard. Another example code, Analog Read Serial, was used to control this circuit. The code was combined with the blink code, as will be discussed in the test procedures. This code allowed the potentiometer to control the blink rate in the LED. Initially, the circuit did not work, with no response from the potentiometer. The circuit was not directly connected to the 5V output of the LED, but rather completely powered out of a digital pin. This issue was noticed and corrected, with the red rail being connected to the 5V output to power the circuit. The LED input was removed from the rail and connected directly to digital pin 13. For the new components added to Circuit 2, see Figure 2. 

![BAE 305 Lab 5 Figure 2](https://github.com/user-attachments/assets/2a36e867-c7b9-4187-a5d7-6e19a51d39da)

Figure 2: Schematic of new components of circuit 2

Circuit 3 Consists of all the components of circuit 2, except the potentiometer is replaced. A photoresistor and 10k resistor replace the potentiometer, wired in series with the photoresistor connecting to the 5V powered rail, the 10k resistor connected to ground, and A0 analog pin connected between them. To do this the analog pin was connected to the column that connected the photoresistor and the resistor. The code was adjusted to incorporate the photoresistor analog read in an if statement, which will be discussed in the test procedures. For the schematic of circuit 3, see Figure 3. 

![BAE 305 Lab 5 Figure 3](https://github.com/user-attachments/assets/e74a596e-7190-4385-adbf-de844afbb06c)

Figure 3: Schematic of circuit 3

Lastly, circuit 4 was constructed in an identical manner to circuit 2. The circuit was reconstructed, avoiding the initial error experienced with the circuit. An alteration, however, was made to the circuit 1 component of the set-up, as the digital pin 13 connection was replaced with a digital pin 10 connection. This was necessary for pulse with modulation (PWM capabilities in pin 10). For the changes made for circuit 4, refer to Figure 4. 

![BAE 305 Lab 5 Figure 4](https://github.com/user-attachments/assets/960ca5ea-351a-4c40-a110-9b4f0e4d2cf2)

Figure 4: Schematic highlighting the changes made to make circuit 2 to make circuit 4

### Test Equipment

* Oscilloscope  

* Computer running Arduino IDE 

### Test Procedures

Each circuit had a unique set of procedures, designed to highlight the capabilities of the Arduino and the integration of code into the circuit. Circuit 1 used a pre-built code called blink. To incorporate the code into the Redboard, the Redboard was connected to the computer via a USB connection. The code could then be uploaded from Arduino IDE where it was compiled and sent to the Redboard. The code would then run continuously in a loop until new code was uploaded or the circuit was disrupted. After the original blink code was run without alterations, the code was modified by reducing the delay time between each on-off cycle. This resulted in an increased blink speed. The reducing of the blink speed continued until the on-off cycle was so fast that it appeared to be constantly on. The delay time necessary to achieve the constant light was recorded in Results.  

The code for circuit 2 required some changes before it was capable of using the analog inputs of the potentiometer to control the blink speed of the LED. Starting with the analog read serial code, the blink code was copied and pasted over into the code, with the set up and loop portions of the code remaining in their prospective sections. Then, the delay times on the LED blink were changed from a coded number to the analog read variable “sensorValue”. This allowed for the received sensor value to directly control the blink on off cycle time. This code was uploaded to the Redboard to be applied to the circuit. Once uploaded, the circuit continually read serial inputs and controlled the LED accordingly. In the Arduino IDE, under the tools tab, “serial monitor” was selected, which opened a display reading out the serial values as they were received. For the circuit 2 code, see Figure 5. 

![BAE 305 Lab 5 Figure 5](https://github.com/user-attachments/assets/1054b556-b568-4dbe-a823-2e774c6214fb)

Figure 5: Code for circuit 2

Circuit 3 used the photoresistor read to control whether the LED was on or off using an if statement. To create this code, the blink delay lines, were removed and rather the on and off were controlled by the if statement: when true the LED would turn on, and when false the LED would turn off. The statement used was if (sensorValue < 500). This allowed for the LED to turn on only if the sensor value is low enough, meaning there was little light being received. The code was uploaded and tested. Again, the serial monitor was displayed on the computer screen to visualize the input values. Both a finger and phone were used to block the photoresistor, with the finger not blocking enough light to turn on the LED. Serial read values were recorded in the results. For the circuit 3 code, see Figure 6. 

![BAE 305 Lab 5 Figure 6](https://github.com/user-attachments/assets/07b463ab-52d1-4f42-85e0-c8f760bd1764)

Figure 6: Code for circuit 3

Lastly, circuit 4 utilized pulse with modulation (PWM) to control the LED. Again, the potentiometer was set up to control the analog read. The code was derived from the analog read serial code. First, the LED input needed to be added into the setup. The PWM pin 10 was established using the “#define” command, then the “pinMode” command to define pin 10 as an output. Next in the loop, the analog signal needs to be converted into the PWM value range, so the “map” function was used to associate 1023 with 255, and 0 with 0. This allowed the analog read to be interpreted for the PWM. Lastly, the LED brightness was output based on the mapped analog value using the “analogWrite” command. For this code, see Figure 7. To read the PWM once the code was uploaded, an O-scope was used to visualize the voltage. The O-scope was connected to the positive wire of the LED and a ground. The voltage was viewed through CH1. For the PWM cycle at multiple different points, see Figures 8 and 9. 

![BAE 305 Lab 5 Figure 7](https://github.com/user-attachments/assets/4c710094-9225-4995-9ef9-19d9ff415a49)

Figure 7: Code for circuit 4


## Results

![BAE 305 Lab 5 Figure 8](https://github.com/user-attachments/assets/9f2c0a28-6aa9-4fbe-a39b-4f466b397a5f)

Figure 8: O-scope read for circuit 4 with large duty cycle

![BAE 305 Lab 5 Figure 9](https://github.com/user-attachments/assets/45bf8db8-fd67-4726-9c3e-2666d3ef8ce0)

Figure 9: O-scope read for circuit 4 with small duty cycle

## Discussion

### Controlling Delay on the LED

When adjusting the delay between blinks in the first part of the lab, we found we were unable to distinguish between blinks at a delay speed of approximately 10ms. This made the LED appear to always be on, while it was still blinking very rapidly. This persistence of vision is exploited frequently in our lives. A simple example would be in filmography, especially in older films when the movie was played by showing a series of pictures very rapidly, causing us to perceive motion. LEDs, and almost all other digital devices we use each day, use this same concept.

### Analog Vs. Digital Signals

There are essentially two types of signals: analog and digital. Analog signals are considered continuous and become infinitesimally more accurate down to the quantum level. For example, temperature can be measured as an analog signal. Depending on the thermometer quality, you can continue to measure temperature to thousands of decimal places. The same is true for measuring speed or time. In digital signals, however, there are essentially only two options: on or off. While these signals are discrete values, they can be translated to analog signals and vice versa to optimize the flow of information.

This can be seen in the serial monitor in part 2 of the lab when controlling the LED with the potentiometer. The Arduino has a 10-bit analog-to-digital converter (ADC) that functions on a 0-1023 scale, per Electronic Wings (https://www.electronicwings.com/arduino/adc-in-arduino) Essentially, there are 1023 discrete digital values that the Arduino can describe relative to an analog source. When the LED was receiving all 5 volts from the Arduino, the serial monitor read 1023--its maximum value. This corresponded to 1023 milliseconds between blinks. When receiving 0 volts, the monitor read 0--its lowest value. This corresponded to 0 milliseconds between blinks.

### Photoresistor and LED

When controlling the LED with the photoresistor in part 3 of the lab, we found the LED responded immediately to the changes in light. This is because the photoresistor essentially functioned as a potentiometer. As the amount of ambient light decreased, the serial monitor reading immediately decreased proportionally, which turned on the LED and indicated less resistance in the photoresistor. When increasing the ambient light, the serial monitor immediately increased in value as the resistance of the photoresistor increased, turning on the LED.

### Pulse Width Modulation

When controlling the brightness of the LED with the potentiometer in the final part of the lab, we were able to visually see how analog values are actually represented by digital signals via pulse width modulation (PWM). PWM allows the output to be a value between being completely on and completely off by rapidly turning the system on and off with a duty cycle that results in a desired average value. This behavior is shown by the Oscope in Figures 8 and 9.


## Conclusion

In summary, there are an infinite number of applications for microcontrollers and digital signals. The simple demonstrations performed in this lab were enough to showcase how powerful the manipulation of these tools can be. The first part of the lab revealed to us that much of what we see in modern electronics is really a distortion caused by the limitation of our perception, as most stimuli can be averages of discrete values and we will not know the difference. When blinking the LED at intervals of only 10ms, we were unable to tell that it was blinking. The second and third parts of the lab showed us how analog signals are read on a discrete scale by digital converters. Dimming the LED in the final part of the lab built upon the idea introduced in part one by demonstrating how the discrete values can be manipulated by duty cycles of PWM to get a desired intermediate value.

This was an excellent lab that provided many practical lessons to help us understand how microcontrollers can be so powerful. 
