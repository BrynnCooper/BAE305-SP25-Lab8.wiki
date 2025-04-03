# BAE305-SP25-Lab8
Elizabeth’s and Brynns Lab 8 Report
# Laboratory Report for Lab 8 of BAE305 Spring 2024
# Lab 8 – App Development
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: April 2nd, 2025

# Summary

The goal of this lab is to learn how to create an app for mobile devices by making a remote control for a previously made Sparkfun Robot car. We used the App Inventor 2 Web-based tool using blocks based on our original code. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials

1. Sparkfun Robot Car (Created in Lab 5/6)
2. 2 Wheels
3. Velcro Strips
4. Motor Driver
5. Battery Pack w/ Double A Batteries
6. Adaptor connecting Smartphone to Redboard
7. An HC-05 Bluetooth UART Module
8. Binder Clip

# Assembly Procedures

**Part 1-Assemble and test your robot**

1. We first velco-striped the motors on either side of the RedBoard. We attached the wheels to the robot we created in Lab 5 and 6 by pushing them into the motors, making sure there was enough room for the wheels to move. Then, we velcro-striped the battery pack onto the bottom middle of the robot, putting a binder clip on the front end. A picture of the robot is given below.

![IMG_1154](https://github.com/user-attachments/assets/7d102606-e43b-4593-9b01-e41fe8f48641)

_Figure 0: Assembled Robot Car_

2. We then used code given by Carlos Jarro to verify that the robot could move all directions based on a command given in the serial port. The original code is below:

```c++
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

  Modified by:
  Carlos Jarro for University of Kentucky's BAE305 Lab 6
  02/28/2024
*/
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
//const int RED = 5;
//const int GREEN = 4;


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

int counter = 0;

/********************************************************************************/
void setup()
{
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);


 // pinMode(RED,OUTPUT);
  //pinMode(GREEN,OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  counter = counter + 1;
  if (counter%200 == 0) 
  {
    mySerial.print("Distance: ");
    mySerial.println(distance);
    Serial.print("Distance: ");
    Serial.println(distance);
    delayMicroseconds(100);
  }

  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.print(botDirection);
    Serial.print(" ");
    Serial.println(motorSpeedStr);
  }

  recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
  }

  if (distance > 10)
  {                                                     //if the switch is in the ON position
    if (botDirection == "f")                         //if the entered direction is forward
    {
      rightMotor(motorSpeed);                                //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "b")                    //if the entered direction is backward
    {
      rightMotor(-motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "r")                     //if the entered direction is right
    {
      rightMotor(-motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "l")                   //if the entered direction is left
    {
      rightMotor(motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "s")
    {
      rightMotor(0);
      leftMotor(0);
//      digitalWrite(GREEN,LOW);
//      digitalWrite(RED,HIGH);
    }
  }
  else if (distance < 10)
  {
    if (botDirection == "b")
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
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

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
```
**Part 2 – Develop the App**

3. We then opened the App Inventor 2 Website and created a new project. We then made sure we were in the Designer environment. Beneath the user interface section we added:
* A Serial component from the Connectivity section
* A Clock component from the Sensors section
* A Start Button
* 4 Movement Buttons: Forward, Backward, Right, Left
* A Slider to control speed

4. We then switched to the Blocks environment and added the blocks seen in Figure 1 below, provided by the Lab 8 Manual. We used the block "call serialObject.WriteSerial.data" and a "text" block to send commands to the RedBoard. 

![image](https://github.com/user-attachments/assets/279410cd-27bb-4044-9898-f21daecf9f2b)

_Figure 1: App Inventor blocks needed to control the serial communications_

5. Next, we created our own blocks so the user could use the app to make the car move forwards, backwards, left, and right at a specific speed. The blocks we created for the car to move backward, left, right, and to stop are shown below: 

![image](https://github.com/user-attachments/assets/2946d982-0140-4cf8-bae3-a859185b54c6)

_Figure 2: Blocks Created for Robot Movement_

6. Once we had built all of our blocks, we built our app by selecting Build>Android App (.apk) and used the QR code to install it on Dr. Jarro's phone to test it. It was important to ensure that Dr. Jarro's phone and the laptop we used were connected to the same wifi network. 

**Part 3 - Wireless Remote**

7. For our next task, we wired the HC-05 module onto an unused area of our breadboard as shown in the figure below. Pins 2 and 3 were used for Rx and Tx, and a 1k-2k ohm voltage divider was used. 

![image](https://github.com/user-attachments/assets/9f821b66-8726-4a92-a115-7337d25b1347)

_Figure 3: Circuit Given For Wireless Remote_

8. For the next few steps of this lab, we were asked to add lines of code to our robot sketch to setup the robot for the bluetooth connection. These lines of code were shown below. However, this code was already included in Dr. Jarro's original code, so we just ensured that it was the same as the code in the figures. 

![image](https://github.com/user-attachments/assets/0e667e39-7f68-4c76-aaec-d50117d95f13)

_Figure 4: Given Code For Serial Connection_

![image](https://github.com/user-attachments/assets/d16e5354-cf8c-4c53-828d-69bc1cfdb728)

_Figure 5: Given Code For Serial Connection_

![image](https://github.com/user-attachments/assets/ea1f112b-d1b2-46ff-af52-4bc91375700f)

_Figure 6: Given Code For Serial Connection_

![image](https://github.com/user-attachments/assets/7593b2bf-0bbc-4bd1-86cd-e2f7b6adfc57)

_Figure 7: Given Code For Serial Connection_

9. Next we saved a copy of our previous app and went back to the designer environment on App Inventor 2. From the connectivity section, we added the BluetoothClient object. This allowe dour app to send data through bluetooth. 

10. Next, we added a list picker object from the User Interface section to let us select the bluetooth-paired device that we need to send data to. 

11. Next, we added a Label object from the User Interface section to show the status of the bluetooth connection. 

12. Then, we downloaded the GetApiLevel file from Dr. Jarro's GitHub account and imported it as an extension in the extension section. 

13. We added a TinyDB object from the storage section. 

14. Next, we added the blocks that are shown in the figure below to our app. 

![image](https://github.com/user-attachments/assets/d8d72efe-d916-4249-8e35-442f61037d79)

_Figure 8: Blocks for Bluetooth Connection_

15. Finally, we changed our blocks for our buttons to be compatible with the new Bluetooth settings. We replaced the "call serialobject.WriteSerial" block with a "callBluetoothClient.SendText" block. We also initialized a speed variable. Our new blocks for each of our buttons are shown below: 

![image](https://github.com/user-attachments/assets/39606030-6690-4b79-8196-95776090b735)

_Figure 9: Updated Blocks for Bluetooth Direction_

![image](https://github.com/user-attachments/assets/ba8295ee-ea03-4606-bdd7-b06c70ff8131)

_Figure 10: Updated Blocks for Bluetooth Direction_

# Test Equipment

1. A Computer running Arduino IDE and Chrome Browser
2. A smartphone running an Android OS with the MIT AI2 Companion app installed
3. Arduino Cable

# Test Procedures

1. To test our app, we built the app using the commands Build>Android App (.apk). 

2. A QR code popped up, and Dr. Jarro scanned it with his phone and connected his phone to the redboard using the arduino cable. 

3. Dr. Jarro tested each of our buttons to ensure that the robot was following the commands on the app. 

4. These steps were repeated to test both Part 2 and Part 3, but part 3 didn't need to be connected with a wire because it involved a bluetooth connection. 

# Test Results

Our app worked for both parts 2 and 3 of this lab. Each of the buttons successfully moved the robot as they were programmed to. When we first tested our app from part 2 of this lab, we didn't have a way to stop the robot because we forgot to add a stop button. After Dr. Jarro gave us this feedback, we added a stop button, setting the speed to 0. When we originally tested part 3 of this lab, our buttons were too small, so we adjusted our button sizes to make the app easier to use. 

# Discussion

**Part 1-Assemble and test your robot**

**1. In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?**

The minimum speed that will move the complete car is 38. The minimum speed to move the car is not 0 because the wheels have static friction and inertia placed on them. The speed 38 is the minimum speed that the torque from the motor overcomes this friction to move. 

One design decision that had an impact on the results was adding a slider to control the speed of the Robot Car. Although other groups used buttons to control both movement and speed, we believed it would be more convenient for the user to use a slider to control it. To do this, we added the speed>thumb position block. 

Another design decision that our group did not initially think of was how to stop the Robot Car. This is arguably the most important part of the App. In case anything goes wrong, the user needs to be able to stop the vehicle. Knowing this, we created a stop button. Also, user usability is important to keep in mind. We made all our text, buttons, and slider bigger with clear names so the user could easily navigate the car controls.

# Conclusion

In summary, we learned how to create blocks in App Inventor 2 related to the code to create a remote control and, therefore, run a RedBoard Robot Car. We also learned how to add components to the app screen to create a Bluetooth connection. We believed that App Inventor 2 was a very learnable platform that we could use in the future to control various projects.