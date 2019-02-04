# Pertinent Information About Sorting Bots


## Introduction

A sorting bot is a robot or a machine which sorts items of any kind based on some criteria without human help. There is a need for sorting bots in every sector. This is mainly because sorting is a tedious process and humans are slow. So to increase the speed and efficiency of the process, robots are used.

The solution to the need statement is to create a robot which has a basic intelligence of sorting things based on any criteria, and the optimal solution is to build such a robot which functions the desired way with minimal usage of money and resources.



## Information Sources

The information sources for the need statement are: YouTube videos, patents, online sites and there are many existing prototypes available in the internet.

There are many existing solutions in the internet and the websites visited are mentioned below:

### 1.Wikipedia:
**Source**: https://en.wikipedia.org/wiki/Colour_sorter

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2a/Color_Sorter.jpg/220px-Color_Sorter.jpg)

**Fig 1.1:Industrial Colour Sorting Bot**



### 2.YouTube:
**1.** **Cube Sorting Bot**

 **Source**: https://www.youtube.com/watch?v=yv3tO82haj4

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRWrqIOqh5DSynA45KvDA2lOoLriAMxM9xM9Fc62SA3kE2Z51RO) 

**Description**: Cube sorting Bot works by the help of colour sorting technique with the use of colour senors where each cubes of different colours are detected and placed into the different containers with this bot we can easily seperate different colours of Cubes easily where stepper motors and arduino and They have used The EV3 Core Set to make this robot and it basically uses a colour sensor which scans a colour and recognises it and organises it and with some other electronic components are used for more information check out here:
For more instructions and the program about the bot check out here - http://ev3inspire.weebly.com/


**2.** **Automatic Ball Sorting Bot**

 **Source**: https://www.youtube.com/watch?v=g-Q3o6UMN28

![](https://i.ytimg.com/vi/g-Q3o6UMN28/hqdefault.jpg)

**Description:**: Automatic Ball Sorting Bot works by the help of size sorting technique where each ball or marbels of different size are detected and placed into different sections of containers with this bort we can easily seperate  different sizes of balls or marbels easily where the project uses electromagnet, a retroreflective light sensor and a Mitsubishi PLC.



### 3.Journals and Books:

**1.Home Robotics**

**Author:** **Daniel Knox**

![](https://s3-ap-southeast-2.amazonaws.com/assets.allenandunwin.com/images/small/9781781317006.jpg)



###  4.Internet References:

Some other references and websites which we referred for existing solutions in the internet are mentioned at the end.


### Components:

The components that we may require are mentioned below:

* Arduino or any other micro-controller
* Stepper motors
* DC motors
* Sensors
* An adapter
* Resistors
* Capacitors
* Servo motors



### Components And Working Principles:

|SL.No|Electrical Components|Mechanical Components|Working Principle|Links|
|-----|---------------------|---------------------|-----------------|-----|
|  1  |Arduino,  TCS230 TCS3200 Colohttps://howtomechatronics.com/projects/arduino-colour-sorter-project/ur sensors|servo motors|Gravity, controlling the fall of the beads into the respective containers|https://howtomechatronics.com/projects/arduino-colour-sorter-project/|
|  2  |Arduino, Colour sensors|stepper motors|Controlling the angle at which the base turns|https://www.youtube.com/watch?v=i_jzjkulmjA|



### Available Prototypes:

**1. Arduino colour sorter**
This is a sorting bot project which sorts beads of different colours using colour sensors.
All we need for this arduino project is one colour sensor (TCS3200) and two hobbyist servo motors, which makes this project quite simple but yet very fun to build it. In the first place, using the Solidworks 3D modelling software the design is made of the colour sorter.

![](https://user-images.githubusercontent.com/46927221/52176214-91413d80-27d5-11e9-863c-1f18fa7c8476.jpg)

 **Fig 1. Design of the colour sorter**

![](https://user-images.githubusercontent.com/46927221/52176257-38be7000-27d6-11e9-9def-3bc8028aad47.png)

 **Fig 2. Circuit Diagram**



### Mechanism its working principle:

* Initially, the coloured skittles which are held in the charger drop into the platform attached on the top servo motor.

* Then the servo motor rotates and brings the skittle to the colour sensor which detects its colour.

* After that the bottom servo motor rotates to the particular position and then the top servo motor rotates again till the skittle drops into the guide rail.



### Final Prototype:

![](https://user-images.githubusercontent.com/46927221/52177166-1e3ec380-27e3-11e9-8da0-af7507101c97.png)

**Fig 3. The final prototype**


**2.** **Automatic Ball Sorting Bot**
Automatic Ball Sorting Bot works by the help of size sorting technique where each ball or marbels of different size are detected and placed into different sections of containers with this bort we can easily seperate  different sizes of balls or marbels easily where the project uses electromagnet, a retroreflective light sensor and a Mitsubishi PLC.

![](https://user-images.githubusercontent.com/46927221/52189608-84692c00-285f-11e9-8e3b-1828b356a065.png)

**2.Design Of Automatic Ball Sorting Bot**


### Here’s its working principle:

This is how the machine accomplishes the target:
* Splitting between ball diameters is the first task achieved by a funnel in the bottom of the first rail.ping-pongs continues straight,marbles go down the shute onto other rail.

* Every rail guides the corresponding balls to a binary gate-the same kind of mechanism used by physical binary calculator (search Youtube for "Binary calculator matthias wandel").

* This gate insures only one ball goes into every socket on the final carriage before exiting the machine.

* Timing is achieved via an Arduino controlling a servo which holds a full water bottle from pulling the carriage out of the machine.There is a microswitch on the first rail which the light ping-pong ball haven't got enough mass to press it but the heavy ping-pong does have the amount of mass (light weighs 2 grams,heavy 33 grams). Once the microswitch pressed,the amount of time waited before the servo retracts the copper pin from the knot on the string connecting the carriage and the water bottle is determined by the position of a potentiometer- the Arduino converts the relative voltage drop on the potentiometer to a range of 5 to 15 seconds and after that time,activates the servo.


### Involved Mechanism

* The goal of the machine is to sort the balls in the following order: marble,marble,light ping-pong ball,heavy ping-pong ball.

* Once the first ball enters the machine,there will be no interaction with the machine except inserting new balls.

* The order in which the balls are inserted to the machine is unknown,except for the fact that the last one entering the machine is the heavy ping-pong ball.

* Score is given for the timing the first ball exits the machine in the following fashion: 100% is given if the first ball exits the machine exactly 15 seconds after the last ball has entered. 5 points deduced on every 0.5 second before or after the 15 second target. for example,timing of 14.32 will get a scoring of 95% because it is within the 2nd segment of 0.5 second below 15 seconds target (1st segments,below or above 15 seconds, are for 100%)

### Reference Sites:

* https://www.designboom.com/technology/mit-robot-picker-sorting-02-20-2018/

* https://howtomechatronics.com/projects/arduino-colour-sorter-project/

* https://patents.google.com/patent/WO2018098667A1/en

* https://patents.justia.com/patent/9981291

* https://www.youtube.com/watch?v=i_jzjkulmjA

* https://www.hackster.io/Nyceane/trash-and-recyclable-sorting-robot-arm-975282












