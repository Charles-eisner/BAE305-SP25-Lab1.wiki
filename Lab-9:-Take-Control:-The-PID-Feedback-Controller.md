# Lab 9: Take Control: The PID Feedback Controller

Written by Jake Miller and Charlie Eisner

Turned in on 4/8/2025

## Introduction

The purpose of this lab was to experiment with the performance-integral-derivative (PID) feedback controller theory developed in lecture. Using the remote control car developed in previous labs, we attempted to design a PID system that allows the car to smoothly arrive at a set distance from a designated surface, regardless of starting position. To do this, a custom PID library was imported to Arduino IDE, and our previous controller code was modified to respond to logic statements involving the PID variables. 

## Materials

* Computer with Arduino IDE and Chrome 

* SparkFun Inventor’s Kit 

* RedBoard 

* Motor driver 

* Two Motors 

* Ultrasonic sensor 

* Two plastic wheels 

* Battery pack 

* Binder clip 

## Methods

### Assembly Procedures

This lab utilizes the robot car set up from the previous labs (lab 6 and lab 8). The robot car was set up the same way as the lab 8 robot without the HC-05. While the robot was deconstructed between labs, the robot was reassembled using the previous lab procedures. The car consisted of two motors attached via Velcro to the bottom of the base plate wired to the RedBoard through the motor driver, an ultrasonic sensor facing the front of the car (facing outward above the wheels), and a binder clip attached to the opposite side of the base plate to prevent drag. For a more detailed description of the car’s wiring, please refer back to lab 6 and lab 8 assembly procedures. The full assembly used in this lab can be found in Figure 1.

![BAE 305 Lab 9 Figure 1](https://github.com/user-attachments/assets/f3f1bf81-22fc-4b5a-9ee0-df6f05b96e37)
Figure 1: Full constructed RedBoard robot

### Test Materials

* Arduino IDE 

* Clipboard  

### Test Procedures

The goal of this lab was to use PID controls to move the robot. To do so, PID first needed to be incorporated into the lab 6 Arduino IDE code. The PID library needed to be downloaded to the IDE, which was done so in Library manager. The PID_V2 library by Brett Beauregard was selected. The lab 6 code was then adjusted by the inclusion of code provided in the lab manual written by Dr. Jarro. At the top of the code, “(#include <PID_V2.h>)” was added to include the functions of the PID library.  Before the setup loop, “setpoint”, “measurement”, “output”, “Kp”, “Ki”, and “Kd” were initialized as doubles. The line “PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);” was also added. Within the setup loop, additional code was added – “myPID.SetTunings(Kp, Ki, Kd);” and “myPID.SetMode(AUTOMATIC);” – in separate lines. Lastly, the line “myPID.Compute();” was added to the void loop. This line computes the output based on the error and PID coefficient values. The code was then run to test to see the new code had been properly integrated into the existing code.

Once the code ran and the coefficient values could be read, the code needed to be further modified so that it could control the car’s movement. To accomplish this, the motor movements needed to be controlled by the PID output. To accomplish this, the map function was used. The map function converted the value of the output to a motor speed that could then be read by the motor. Initially there were issues with this as the output would always compute 0 even at non-zero errors. It was found that if all the coefficients are 0, the output will also be zero. Once the proportion coefficient was set to a non-zero value the mapped function worked. The direction of the motors was determined by an if statement. When the error was greater than 0 the motors ran backward, and when the error was less than 0 the motors ran forward. The full logic for the code within the void loop ran as follows: 1. Measure the distance 2. Calculate the PID output (also calculates error) 3. Map the output value to the motor value 4. Check sign on error, determines which if statement runs 5. Motor runs speed determined by mapped PID output until loop repeats.

Once the code moved the car, it was important to refine the code to more finely control the movements of the car. This proved difficult. Changing the values of the PID coefficients would change the output value at a given error, changing the speed the robot moved and the amount it would overshoot. The range of values for the output value was also unknown, which was altered within the map function. Initially, the output range was mapped as -255 to 255. This led to the robot always moving quickly and overshooting. After many adjustments to all three coefficients the function could not be balanced, and the robot would not stop oscillating over the set distance value. The output range was therefore changed to 130-255. This resulted in a fast backward speed but very slow forward speed. After adjusting the coefficients, most notably increasing the Kp value, the robot would stop on the correct designated distance and completed the task well enough to be determined adequate by Dr. Jarro. To see the fully completed code with the final coefficient settings, see Figure 2 in Results.


## Results

Below is the Arduino IDE sketch used to implement PID with the RC Car

~~~ cpp
#include <PID_v2.h>

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

// Define the pins that Trig and Echo are connected to.
const int trigPin = 6;  
const int echoPin = 7; 

//Define PID
double setpoint = 0.0;   // Desired value
double measurement = 0.0; // Current value from sensor
double output = 0.0;      // Output value from the PID controller

double Kp = 10;  // Proportional gain
double Ki = 0.5;  // Integral gain
double Kd = 0;  // Derivative gain
double error = 0;
float speed = 0;

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);

// Declare duration and distance floats
float duration, distanceRead;  


const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
// String speed;                  // the speed the robot will drive 
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  // Declare the Trig pin as an output, the Echo pin as an input, and start Serial communications. 

	pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT);  

  Serial.begin(9600);           //begin serial communication with the computer

  myPID.SetTunings(Kp, Ki, Kd);
  myPID.SetMode(AUTOMATIC);

  //prompt the user to enter a command
  Serial.println("Enter a direction, followed by a speed, followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 200 50");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);  
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW);

  //Store return time
  duration = pulseIn(echoPin, HIGH);  


  //Calculate distance
  distanceRead = (duration*.0343)/2; 
  measurement = distanceRead;
  setpoint = 20;
  

  myPID.Compute();
  // Print values to Serial Monitor
  Serial.print("Setpoint: ");
  Serial.print(setpoint);
  Serial.print("  Measurement: ");
  Serial.print(measurement);
  Serial.print("  Output: ");
  Serial.println(output); // println() moves to a new line

  error = setpoint-measurement;

  speed = map(output, 0, 255, 150, 255);

  delay(10); // Wait for 1 second before next update  

  Serial.print("Distance: ");  
	Serial.println(distanceRead);  
	delay(100);  


    if (error < 0)
    {
      rightMotor(speed);
      leftMotor(speed);
    }
    if (error > 0)
    {
      rightMotor(-speed);
      leftMotor(-speed);
    }



}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed

}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

~~~
Figure 2: C++ code in Arduino IDE controlling the motors

## Discussion

This lab proved to be quite difficult for us, as a robust, consistent PID controller was never fully attained. There are a few reasons we may have had difficulty, but the primary obstacle was tuning the PID.  We believe a better understanding of the theory would have been useful for tuning. While we understood the meaning of each term, and the calculus associated with them, applying the principles and considering the interactions between the terms was not as intuitive as anticipated, and no particular algorithm was followed to determine the interaction. All the constant values—Kp, Ki, and Kd—were first set to 1. From there, these were randomly adjusted one at a time, but we were not sure what the appropriate range for these values should have been (ex. 1 < K < 10 or 20 < K < 200). To approach tuning the correct way, the PID Lecture PowerPoint should have been referenced---particularly Slide 24, shown below in Table 1. 

![image](https://github.com/user-attachments/assets/550c7672-bde4-47b5-8dd8-7691e8bfb7b1)

Table 1: Constant relations for manual PID tuning

Another obstacle we faced was the mapping function. As mentioned in the procedures, we experimented with a wide range of values, originally mapping from –255 to 255, and eventually ending with 130-255. This function was not well understood, but finding the proper range for output operation would perhaps have allowed for a better balance between aggressive and fine movements. 

 

Finally, issues with the ultrasonic sensor may have led to error as well. While the sensor is relatively consistent, any abnormal fluctuation in its behavior may have led to error in the PID response. The increase in sensor refresh rate may have increased the rate of error.  

## Conclusion

In summary, we were able to set up a PID system meeting the lab’s criteria for success, but relative to perfection, it had considerable error due to inefficient tuning methodology. This was displayed by inconsistent responses when the robot moved forward vs. backward, and an overshoot that was never fully fixed. Regardless, we gained a better understanding of how PID works and how it is implemented throughout this process. This is a high-yield concept, as it is a way to model how humans think and respond in a system application. It will likely be implemented in future projects, such as senior design projects. 