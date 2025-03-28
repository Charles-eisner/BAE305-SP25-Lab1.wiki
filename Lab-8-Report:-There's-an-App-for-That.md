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

### Test Materials

### Test Procedures

## Results

The block commands used to program the buttons controlling speed and direction, along with the resulting app interface, are shown below. A button was created for each of the possible speed & direction combinations. This was achieved by sending a string through serial communication upon button activation. This string corresponds to the proper serial input to control the motors from the Arduino environment.

<img width="281" alt="image" src="https://github.com/user-attachments/assets/95ac6e5c-9d1c-4d77-84d9-4d39a4c628ec" />

Figure #: Block code sending serial communication to the Arduino.

<img width="337" alt="image" src="https://github.com/user-attachments/assets/d488f31e-b020-4a4a-9757-fdc73e140349" />

Figure #: App interface showing communication status and user buttons.

## Discussion

### Moving The Car

In the previous lab, we determined that an input speed of ~25 was the minimum speed requirement to move the unloaded motors. Unfortunately, it was difficult to find an accurate speed that moved the full car assembly, as the friction in the motors prevented the car from moving very well at max speed. When lifting the front end of the car, we found a speed input of ~100 allowed the car to move. 

While the exact number was difficult to determine, a lesson can still be learned: increasing the load of the motor requires an increase in voltage input to compensate.


## Conclusion

In summary, we were able to make a fully functional app compatible with our previously developed code. While we were unable to finish integrating Bluetooth, the wired version of the car was able to be controlled entirely from a phone without sacrificing any features.
 
This app development, while tedious, helped introduce us to block coding and its applications, especially since we are building a remote control car for our project. While we currently have no plans to implement an app, future iterations certainly could. Aside from the app, the difficulty found in getting the car to move due to the friction in the motors may make us reconsider our mechanical design. 
