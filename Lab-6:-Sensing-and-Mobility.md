# Laboratory 6 Report, BAE 305, Spring 2025

Written By: Jake Miller & Charlie Eisner

Turned in on 3/9/2025

## Intro

The primary goal of this lab was to experiment with the SparkFun ultrasonic sensor and understand it’s potential applications by integrating it into a program controlling two motors. To begin, the sensor circuit was set up and a provided code was used to test it. The sensor readings were compared to physical measurements with a ruler to test accuracy. The sensor was found to overestimate the difference by a small amount. Next, a circuit with a motor driver controlling two motors was constructed, and a provided code was used to test them. This code was then modified to allow for speed control and sensor integration. After extensive troubleshooting of the code, we found success in our final circuit. 

## Materials


•	Computer running Arduino IDE

•	SparkFun RedBoard (Arduino)

•	SparkFun Ultrasonic Sensor (HC-SR04)

•	SparkFun two motors

•	SparkFun motor driver


## Methods

### Assembly Procedures

This lab explored the capabilities of sensors using the ultrasonic sensor. To do so, two circuits were built, one to explore the sensor and the other to explore how the sensor interacts with robotic applications.  For both circuits, the Arduino acted as the microcontroller. The Arduino connected to the computer through a cable where it received and enacted the Arduino IDE code. The computer was used to see what signals the Arduino received. 

The first circuit consisted of the ultrasonic sensor and the Arduino. The sensor had four prongs which were connected into the breadboard. The outer prongs were connected to ground and 5V, each connecting first to the black and red rails respectively on the edge of the breadboard before connecting to the GND and 5V pins on the Arduino. The middle prongs connected to digital pins 9 and 10 on the Arduino. The prong closer to the 5V prong acts as the trigger pin and was connected to digital pin 10, where the middle prong closer to the ground acts as the echo pin and was connected to digital pin 9. During the test procedures, it was noticed that the reading was not what was expected. The trigger and echo pins were flipped to the 9 and 10 pins respectively. This resolved the issue. To see the completed circuit 1, see Figure 1. 

![BAE 305 Lab 6 Figure 1](https://github.com/user-attachments/assets/ff4a1fcc-514b-4263-a328-2ac6518dde76)
Figure 1: Wiring for Circuit 1

The second circuit incorporates two motors and a motor driver into circuit 1. Before adding these new components, the pin connections for the ultrasonic sensor were moved to make room for the motor driver. The trigger and echo pins were moved to digital pins 6 and 7 on the Arduino respectively. The motor driver was connected to the breadboard, then acted as the point of connection between the Arduino and the motors. The motor driver had a variety of different prongs, connecting to many different Arduino pins mediated through wires. First the VM prong connected directly to the Vin Arduino pin. The VCC and standby prongs on the motor driver connected to 5V through the red rails on both sides of the breadboard. Initially the motors did not run, which was corrected when the rails were connected by a wire to allow both to be connected to the 5V Arduino pin. The GND prong below VCC on the driver was connected to the black grounded rails, however the two lowermost GND prongs were left open. Motor driver prongs AI1, AI2, BI1, and BI2 were connected to digital pins 13, 12, 8, and 9 respectively and act as the input channels that determine direction for the two motors. PWMA and PWMB were connected from the motor driver to digital pins 11 and 10 on the Arduino and controlled the pulse with modulation (PWM), which is responsible for motor speed. The AO1, AO2, BO1, and BO2 motor driver prongs act as the outputs and connect to the motors. The A prongs connected to motor 1 and B prongs to motor two. The motors were wired with O2 as the negative end and O1 as the positive. The specifics to this wiring can be found on the SparkFun inventor’s kit experiment guide v4.0 (https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot). Note, the switch found in the SparkFun webpage wiring in not present in circuit 2. For the completed Circuit 2, see Figure 2. 

![BAE 305 Lab 6 Figure 2](https://github.com/user-attachments/assets/68d1e950-1dc2-4b8d-9ee2-0c08db2d5e10)
Figure 2: Wiring for Circuit 2

### Test Materials

•	Ruler

•	Rigid, flat material (to test distance)


### Test Procedures

For Part 1 of the lab, the sensor in Circuit 1 was tested for accuracy. After building the circuit described in the assembly procedures, the following code provided on the Arduino Project Hub (https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1) was used.

```cpp

/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 9;
const int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}

```

Figure 3: Base code for ultrasonic sensor

This code essentially converts the time the sound ultrasonic waves take to return to the sensor into a distance in centimeters. Measurements were automatically taken every 100 milliseconds. Once this code was uploaded to the Arduino, the serial monitor was displayed in order to see the distance output. To test the accuracy of the sensor, a ruler was aligned parallel to the sensor’s path, and the backside of a function generator was used as a rigid surface to test the distance. The surface was aligned with centimeter increments on the ruler, and the sensor value was compared to the actual value. 

The next part of the lab involving Circuit 2 experimented with the motor. To prepare for sensor integration for future parts of the lab, the ultrasonic sensor’s trigger and echo pins were relocated to 6 and 7, respectively. To begin using the motor, the following code was taken from SparkFun (https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot) to use as a template.

```cpp

/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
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


```

Figure 4: Base motor code

Essentially, this code allows user input to tell the motors to move a certain distance and direction (forward, backward, turn left, turn right). Before modifying this code, it was tested to ensure the motors were functioning as expected. After this, the code was modified so that different speed settings could be used for the motors rather than having a single speed option. To do this, a new string called “speed” was defined. This string was used to convert user input to an integer value to then be used as a serial input value to the motors. This value (Min 1, Max 255) is selected by the user when prompted by the code, along with the direction and distance prompts in the original code. The new speed input function was tested in all directions and confirmed to work.

After confirming the functionality of the speed control, the ultrasonic sensor was integrated into the code to prevent the motors from turning when an object is less than 10cm away. To do this, the initialization and setup variables from the sensor code for circuit 1 were copied into the motor code. The “switch” pin of the motor was changed to the sensor’s trigger pin. The distance reading of the sensor was defined as the variable “distanceRead”. This variable, which was continually updated as part of the loop, was used in the logic of the motor control. If distanceRead was less than 10, the code, and thus the function of the motor, was terminated. The position of this logic statement was experimented with, as it was relocated throughout the code in several iterations. In the final code, the logic statement is found in the initial if/else statement to begin running the motor—it’s almost as if we should have never moved it. The primary challenge was ensuring the sensor read continuously throughout motor operation. To solve this problem, the delay in the loop of the original code, which served to tell the motor how long to move, was commented out. This allowed the motor to continue moving until the sensor read a distance within termination proximity.




## Results

```cpp

/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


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
String speed;                  // the speed the robot will drive 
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

  Serial.print("Distance: ");  
	Serial.println(distanceRead);  
	delay(100);  

  if (distanceRead > 10)
  {
                                                 //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' ');              //read the characters in the command until you reach the second space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the third space
      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.print(speed.toInt());
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(speed.toInt());                                //drive the right wheel forward
        leftMotor(speed.toInt());                                 //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-speed.toInt());                               //drive the right wheel forward
        leftMotor(-speed.toInt());                                //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-speed.toInt()+0.2*speed.toInt());                               //drive the right wheel forward
        leftMotor(speed.toInt());                                 //drive the left wheel forward
        //delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
       // rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(speed.toInt());                                //drive the right wheel forward
        leftMotor(-speed.toInt()+0.2*speed.toInt());                                //drive the left wheel forward
        //delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else 
  {
   rightMotor(0);                                  //turn the right motor off
   leftMotor(0);                                   //turn the left motor off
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


```
Figure 5: Modified code for motor speed control and sensor integration

## Discussion

The ultrasonic sensor provided in the SparkFun inventors kit is the HC-SR04. Like all sensors, the HC-SR04 comes with limitations inherent in its hardware. Resolution is one such limitation. Resolution, although often thought of in the context of an image, can be defined in terms of sensor measurement as the minimum change that can be perceived by a sensor. In this case, resolution is the specificity of the measurement. For this lab, the resolution of the HC-SR04 was found to be 0.01 cm, or 1 hundredth of a centimeter. The HC-SR04 sensor is likely limited to this resolution due to its hardware constraints. A relatively cheap sensor, the HC-SR04 is limited by the quality of its materials and its frequency, as higher frequencies allow for more data input. 

The lab also tested the accuracy of the sensor by comparing a ruler measured value of an object’s distance from the sensor to the sensor reading. It was found that the sensor reading was consistently farther than the measured reading by about 5mm. There could be multiple reasons as to why the sensor was not reading the same value as the measured, as there are many factors that can affect the signal. Noise in the room is a potential disruptor in sensor reading. Fans, heater, and other room factors can create additional signals that could affect a sensor reading. The angle of reflection is also important, as the object distance is determined by the length of time it takes a signal to return. If the signal deflects off the object at an angle rather than reflecting directly back to the sensor, it may take longer than a direct reflection. This is a possibility for this lab as the target object used was an iPad case. This case, when stood up directly, sits at a slight angle.  Lastly, a potential non sensor related reason could be inaccuracy in ruler measurement. Where exactly the sensor took the read from could have been misjudged leading to a systematic error in measurement.  

The motors found in the second circuit could be controlled for speed using PWM. This pulsing allows for differences in speed by changing the amount of time voltage is supplied over a set period. The percentage of the period the voltage is applied, called the duty cycle, determines the speed by applying a unique average voltage to the motor. The motor then translates this voltage to a mechanical output. The magnitude of this mechanical output determines speed. In an idealized scenario, each different duty cycle would cause a different speed. In practice, however, this is not the case. There is a greater than 0% duty cycle required to make the motor spin. For this lab, the input values were characterized by motor speed ranging from 0 – 255 rather than duty cycle, however these values were converted to a duty cycle to run the motors through the Arduino. The minimum motor speed was found to be 26. The reason for this non-zero minimum is friction. The motor is a non-ideal mechanical component and therefore has a friction factor between the static and rotational components. If the power generated by the PWM average voltage is lower than the power needed to generate a force greater than the friction, the motor will remain in static equilibrium and will not spin. 

Sensor resolution background information reference: https://sensorpartners.com/en/knowledge-base/sensors-resolution-precision-and-accuracy/  

Sensor read inaccuracy reference: https://www.renkeer.com/what-is-ultrasonic-sensor/  

## Conclusion

In summary, we were able to test the accuracy of the ultrasonic sensor and incorporate its function into the motor-controlling circuits. The sensor was found to overestimate distance by ~5mm, which can be negligible, depending on the application. In our RC car project, this error can easily be accounted for if the ultrasonic sensor is used. Troubleshooting the speed control code was a great problem-solving exercise, as we had to recognize and apply patterns in a somewhat unfamiliar coding environment. Ultimately, this lab was good experience for us, as our project will likely incorporate all of this.