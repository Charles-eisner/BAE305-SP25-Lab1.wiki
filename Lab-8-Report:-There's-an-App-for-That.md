# Lab 8 Report: There's an App for That

Written By Charlie Eisner and Jake Miller

Turned in 

## Introduction

The purpose of this lab was to introduce us to the concept of app development, which could be applicable to future projects. We were tasked with building an app in the MIT App Inventor that created a user interface for the code previously developed in Lab 6, which controls two motors that could be used for a remote control car. To begin, we assembled the full RC car by attaching the motors and wheels to the Arduino. After this, we began the first stage of app development, where we successfully implemented several buttons to correspond with direction and speed options to move the car via our instructor’s phone (Charlie’s would not work). We then began implementing Bluetooth control before running out of time.

## Materials

•	Computer running Arduino IDE and Chrome

•	Android phone with MIT AI2 companion app installed

•	Sparkfun

   o	   RedBoard

   o	   Ultrasonic sensor

   o	   Two motors

   o	   Plastic wheels

   o	   Motor driver

   o	   Battery pack

•	Adaptor cable to connect the phone to the RedBoard

•	HC-05 Bluetooth UART module

•	Binder clip

•	Velcro 

•	Scissors

•	4 AA batteries


## Methods

### Assembly Procedures
For this lab, the RedBoard Arduino kit was utilized to construct a robot car. The assembly in this lab is a continuation of lab 6. The final assembly of lab 6 –RedBoard, two motors, motor driver, and ultrasonic sensor -- acted as the starting point. While the lab 6 circuit needed to be reassembled, it was reconstructed the same way as previously, using the lab 6 guide as a reference. To see the details of this base circuit, refer back to the lab 6 report. To make the robot into a working car, velcro was used to attach the motors to the bottom side of the RedBoard base plate. Cut with scissors, one side of the Velcro was stuck to the edge of the base plate on the bottom side near the breadboard. The other side was stuck to the motors. Before placing the Velcro on the motors, the code was run to analyze which direction the motors spun. The motors were then oriented such that the forward command in the IDE code caused both motors to spin forward. The velcro was then connected, placing the motors underneath the base plate such that when the wheels were connected to the motors, they jutted out from underneath the plate. on the outside of the plate. The battery pack was filled with the batteries, then Velcroed to the bottom of the base plate. The battery pack was placed underneath the breadboard so that it would not drag when the wheels turned. The binder clip was clipped to the base plate on the side of the RedBoard to decrease the about of the baseplate that would drag. To see the completed robot car assembly, see Figure 1. 

![BAE 305 lab 8 Figure 1](https://github.com/user-attachments/assets/3a72f717-e434-4a5e-a857-b81a0abb2410)

Figure 1: Wiring for robot car without Bluetooth

Next the HC-05 Bluetooth UART module was added to the robot to allow the robot to be controlled through a phone. The HC-05 consists of 6 labelled prongs in which it is connected to the breadboard. This circuit utilizes four of these prongs: VCC, GND, TX, RX. Each prong was connected to a unique column on the breadboard. The VCC was connected to the powered red rail connected to 5V. The GND was connected to the grounded blue rail. The TX prong was connected directly to the RedBoard at digital pin 2. The RX prong is connected in a more complicated circuit involving resistors. First, a 2K resistor is connected to the blue grounded rail. The other side of the resistor is in a unique breadboard column. From this column a wire connects to the RX prong of the HC-05.  From that same column, a 1K resistor connects to a different unique column then to digital pin 3 in the RedBoard. For the HC-05 circuit within the robot, see Figure 2. 

![BAE 305 lab 8 Figure 2](https://github.com/user-attachments/assets/0402b670-b6c6-4447-b4a8-95f957e0d143)

Figure 2: Wiring for robot car with HC-05 for Bluetooth

### Test Materials
* Arduino IDE 
* MIT AI2
  
### Test Procedures
Lab 8 functions as an expansion of lab 6, as a result the Arduino IDE code from lab 6 was used in this lab. To see this code, refer to the lab 6 report. Lab 8, integrates this code with code created in MIT AI2, an app inventor software run by MIT that uses block code to run an app. Created on a chrome interface, the MIT AI2 software Uses a Drop down interface to create commands and organize functions. The User creates variable names and selects interactive pieces of the app interface to run code. First a new project was created, and a button, serial component, and clock component were added to the designer tab. To interact with the Arduino, code to initialize global interactions and establish serial communication were written into the MIT AI2 code under the block tab. This code was copied from the lab manual, written and provided by Dr. Jarro. To see the code establishing serial communication, see Figure 3. The code was then expanded to control the robot with more buttons, as discussed in the results section.  

![BAE 305 lab 8 Figure 3](https://github.com/user-attachments/assets/8a6a4661-a0dd-449d-ba2d-627158f367db)

Figure 3: Block code provided by Dr. Jarro for base robot

To connect the robot to the phone through the HC-05 requires modification to both the AI2 block code and the Arduino IDE code. In the designer tab of the AI2 code multiple pieces were added. Under connectivity, the “Bluetooth client” object was added. “List picker” and “Label” were added to the digital phone interface. The “GetApiLevel” object was added after being imported through the extension section. Extension was provided in a public github created by Dr. Jarro. Lastly, the “tiny DB” object was selected. In the AI2 block tab, code provided by Dr. Jarro in the Lab 8 manual was incorporated into the code, with the “list picker” being set as Bluetooth picker and “label” being set as status label.  The code added into the block tab can be seen in Figure 4. 

![BAE 305 lab 8 Figure 4](https://github.com/user-attachments/assets/91ac4329-6349-4d0b-aa84-f4d894203c0e)

Figure 4: Block code provided by Dr. Jarro for robot with Bluetooth

The Arduino IDE code also required modification to work with the HC-05. This code allowed the RedBoard to connect and communicate with the phone via Bluetooth. All Bluetooth related Arduino IDE code was written and provided by Dr. Jarro in the Lab 8 manual. To see this code, see Figure 5, Figure 6, and Figure 7. Figure 5 was added before the setup loop, Figure 6 was added within the setup loop, Figure 7 was added inside the void loop to replace the if(Serial.available()>0) if statement , and Figure 8 was added to the very end of the code.  

![BAE 305 lab 8 Figure 5](https://github.com/user-attachments/assets/9b45adc2-f26a-4da1-aba4-e6e9657f9704)

Figure 5: Arduino IDE code provide by Dr. Jarro for section before setup loop

![BAE 305 lab 8 Figure 6](https://github.com/user-attachments/assets/95e04f51-2680-415d-b8a5-0643a894d03a)

Figure 6: Arduino IDE code provide by Dr. Jarro for setup loop

![BAE 305 lab 8 Figure 7](https://github.com/user-attachments/assets/608af542-e9df-47d9-a96a-fef0bb843ae7)

Figure 7: Arduino IDE code provide by Dr. Jarro for void loop

![BAE 305 lab 8 Figure 8](https://github.com/user-attachments/assets/f4d2ca6b-a03d-4b0c-993f-27a87bb5ea2e)

Figure 8: Arduino IDE code provide by Dr. Jarro for very end of the code

## Results

The block commands used to program the buttons controlling speed and direction, along with the resulting app interface, are shown below. A button was created for each of the possible speed & direction combinations. This was achieved by sending a string through serial communication upon button activation. This string corresponds to the proper serial input to control the motors from the Arduino environment.

<img width="281" alt="image" src="https://github.com/user-attachments/assets/95ac6e5c-9d1c-4d77-84d9-4d39a4c628ec" />

Figure 9: Block code sending serial communication to the Arduino.

<img width="337" alt="image" src="https://github.com/user-attachments/assets/d488f31e-b020-4a4a-9757-fdc73e140349" />

Figure 10: App interface showing communication status and user buttons.

## Discussion

### Moving The Car

In the previous lab, we determined that an input speed of ~25 was the minimum speed requirement to move the unloaded motors. Unfortunately, it was difficult to find an accurate speed that moved the full car assembly, as the friction in the motors prevented the car from moving very well at max speed. When lifting the front end of the car, we found a speed input of ~100 allowed the car to move. 

While the exact number was difficult to determine, a lesson can still be learned: increasing the load of the motor requires an increase in voltage input to compensate.


## Conclusion

In summary, we were able to make a fully functional app compatible with our previously developed code. While we were unable to finish integrating Bluetooth, the wired version of the car was able to be controlled entirely from a phone without sacrificing any features.
 
This app development, while tedious, helped introduce us to block coding and its applications, especially since we are building a remote control car for our project. While we currently have no plans to implement an app, future iterations certainly could. Aside from the app, the difficulty found in getting the car to move due to the friction in the motors may make us reconsider our mechanical design. 
