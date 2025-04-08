# Lab 9: Take Control: The PID Feedback Controller

Written by Jake Miller and Charlie Eisner

Turned in on

## Introduction

## Materials

## Methods

### Assembly Procedures

### Test Materials

### Test Procedures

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



## Conclusion

