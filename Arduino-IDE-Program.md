#include<Servo.h>

Servo servo1;

Servo servo2;

const int sensorData=4;

const int s0=5;

const int s1=6;

const int s2=7;

const int s3=8;

// Stores the red,green and blue colors

int redColor = 0;

int greenColor = 0;

int blueColor = 0;

void setup() {

  servo1.attach(9);

  servo2.attach(10);

  servo2.write(0);

  // Setting the outputs

  pinMode(s0, OUTPUT);

  pinMode(s1, OUTPUT);

  pinMode(s2, OUTPUT);

  pinMode(s3, OUTPUT);
  
  // Setting the sensorOut as an input

  pinMode(sensorData, INPUT);
  
  // Setting frequency scaling to max

  digitalWrite(s0,HIGH);

  digitalWrite(s1,LOW);
  
  // Begins serial communication

  Serial.begin(9600);
}

void loop() {

  servo1.write(90);

  delay(20);

  servo2.write(90);

  delay(20);

  digitalWrite(s2,LOW);

  digitalWrite(s3,LOW);

  redColor = pulseIn(sensorData, LOW);

  digitalWrite(s2,LOW);

  digitalWrite(s3,HIGH);

  greenColor = pulseIn(sensorData, LOW);  

  digitalWrite(s2,HIGH);

  digitalWrite(s3,HIGH);

  blueColor = pulseIn(sensorData, LOW);

  if (redColor > 35 && redColor < 50   &&  greenColor >35  && greenColor < 45    &&  blueColor > 50 && blueColor < 60)

  {

    servo1.write(0);

    delay(15);

  }

  else if (redColor > 45 && redColor < 60   &&  greenColor > 40 && greenColor < 50    &&  blueColor > 50 && blueColor < 65)

  {

    servo2.write(0);

    delay(15);

    servo1.write(0); 

    delay(15);

  }

  else if (redColor > 40 && redColor < 50  &&  greenColor > 30 && greenColor < 40   &&  blueColor > 45 && blueColor < 55) 

  {

    servo2.write(180);

    delay(15);

    servo1.write(0);

    delay(15);

  }

  else

  {

    servo2.write(45);

    delay(15);

    servo1.write(0);

    delay(15);

  }

}