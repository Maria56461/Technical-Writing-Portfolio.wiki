_by Maria-Alexandra Barbu_

_Read Time: 8-10 minutes_

## Table of Contents
1. [General Information and Key Features](#General-Information-and-Key-Features)<br>
   1.1 [Introductory Information](#Introductory-Information)<br>
   1.2 [Main Features](#Main-Features)<br>
   1.3 [Tinkercad overview](#Tinkercad-overview)<br>
   1.4 [Architectural Diagram](#Architectural-Diagram)
2. [Make the Hardware Design](#Make-the-Hardware-Design)<br>
   2.1 [Core Components](#Core-Components)<br>
   2.2 [Steps](#Steps)<br>
   2.3 [Result after Hardware Design](#Result-after-Hardware-Design)
3. [Make the Software Design](#Make-the-Software-Design)<br>
   3.1 [Prerequisites](#Prerequisites)<br>
   3.2 [Steps](#Steps)<br>
   3.3 [Result after Software Design](#Result-after-Software-Design)<br>
   3.4 [Example](#Example)
4. [Additional Scheme and Online Materials](#Additional-Scheme-and-Online-Materials)<br>
   4.1 [Electronic Design](#Electronic-Design)<br>
   4.2 [Recommended Online Materials](#Recommended-Online-Materials)

### General Information and Key Features
#### Introductory Information
You will learn how to create your own **real-time clock** that also functions as a **timer with alarm** - a kitchen object useful to measure cooking time and always have an accurate time perception.<br><br> Project **difficulty**: _**Intermediate**_ - requires familiarity with [**Arduino**](https://www.arduino.cc/en/software) electronic platform, [**Tinkercad**](https://www.tinkercad.com/), [**Eagle**](https://www.autodesk.com/products/eagle/overview?term=1-YEAR&tab=subscription) (preferred but not mandatory), **C++** programming skills and basic **electronics** knowledge.  
#### Main Features
1. As long as the _**Turn_On**_/_**Reset**_ button of the timer is not pressed, the _**LCD**_ displays the hour, minute, second, day, month and year in real time.
2. The timer function is started by pressing a button. The timer is built using a _**7-segment 4-digit display**_, so it can measure the passage of up to 9999 seconds, or almost 3 hours (enough to perform its kitchen timer functionality). It can be adjusted to count as many seconds as desired using the two "plus" and "minus" buttons (in default mode, it counts 60 seconds).
3. Once the time has elapsed, the _**buzzer**_ will play an alarm melody and an animated message will be displayed on the LCD to let the user know that the cooker can be turned off. The timer can be **reset** any number of times by pressing a button. 

#### Tinkercad overview
Below you can see the circuit design made in [Tinkercad](https://www.tinkercad.com/).

![Circuit design](https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Kitchen%20Timer%20and%20Real%20Time%20Clock.png)
#### Architectural Diagram
This diagram made with [diagrams.net](https://app.diagrams.net/) shows the main connections in the architectural design:
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Architectural%20Diagram.png" width="600" height="400">
### Make the Hardware Design
#### Core Components
Essential components for **hardware design**:

* Arduino Uno (microcontroller board)
* Breadboard
* 16×2 LCD (with I2C)
* DS3231 RTC module
* 4-digit 7-segment Display
* Buzzer
* 4 push buttons
* 22 male-to-male wires to connect timer display, buzzer and buttons
* 8 female-to-male wires for connecting the RTC module and LCD
#### Steps
1. Directly to the **Arduino board** connect:
     * a **Breadboard**
     * an **LCD**
     * a battery powered **Real Time Clock** (RTC) module
> This module, once correctly set at the first use, can keep the correct time at the next uses even if the Arduino board is disconnected from the PC.
<br> Both the RTC module and the LCD use the **I2C protocol**, which makes connection to the board much easier and brings the advantage of pin saving.
2. To the Breadboard connect:
     * 4 **buttons**
     * a **piezo buzzer**
     * a **4-digit 7-segment display** that shows the countdown when the timer function is activated
> This display has 12 pins - one of the pins is unused, pins A-G are for each of the 7 segments of a digit, and pins D1-D4 are for indicating the status of each of the 4 digits (if that digit displays something, the corresponding pin will be set on _LOW_, otherwise it will be set on _HIGH_).

#### Result after Hardware Design
This is how your project should look like after the hardware design is done.<br><br> 
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Hardware-result-1.jpeg" width="400" height="266">
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Hardware-result-2.jpeg" width="400" height="266">
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Hardware-result-3.jpeg" width="300" height="400">

### Make the Software Design
#### Prerequisites
To build the software design and run the code, you will need:
   * [**Arduino IDE**](https://www.arduino.cc/en/software)
   * [**Tinkercad**](https://www.tinkercad.com/) account

You also need the following libraries:
* _**LiquidCrystal_I2C**_ –> library containing functions for using the LCD
* _**DS3232RTC**_–> library containing functions for using the RTC module
#### Steps
#### Result after Software Design
This is how your project should look like after both the hardware and software design are done.<br><br> 
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/software-design-1.jpeg" width="400" height="266">
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/software-design-2.jpeg" width="400" height="266"><br>
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/software-design-3.jpeg" width="300" height="400">
<img src="https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/software-design-4.jpeg" width="300" height="400"><br><br>
After the hardware and software implementation, I got an **extremely accurate clock** that can be used in the kitchen mainly due to its **timer** functionality - my clock can count any number of seconds up to almost 3 hours and can trigger an alarm at the end of the time, which warns the cook that the baking time is over and the oven must be turned off. I tried to give the timer an interface as friendly as possible with the **animated drawings** on the **LCD**.
<br><br>The clock and timer functions are **not** available simultaneously, but instead the timer can be reset to measure any number of seconds of your choice, and the clock will always keep the time accurate no matter if I disconnect the Arduino board from the computer for a while.
> When the RTC module is used for the first time, it must be set to the correct hour, minute, second, day, month and year. It must be set using the instructions:<br>
`setTime(oră, minut, secundă, zi, lună, an)`<br>
`myRTC.set(now())`

Improvements ideas:
   * make the clock and timer functions available simultaneously
   * add a temperature sensor to also display the temperature on the LCD

#### Example
[Here](https://github.com/Maria56461/Arduino-Real-Time-Clock-and-Kitchen-Alarm-Timer/blob/main/Real_Time_Clock_and_Kitchen_Alarm_Timer.ino) is an example of software implementation, but I strongly recommend trying to do it by yourself first. 
### Additional Scheme and Online Materials
#### Electronic Design
For a better understanding of the project architecture, take a look at the electronic design as it can be made with [Eagle](https://www.autodesk.com/products/eagle/overview?term=1-YEAR&tab=subscription).
![Electronic Design](https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Electronic%20Design.png)
#### Recommended Online Resources
For additional information, please check the following online materials:
* [How to work with RTC (Real Time Clock) module](https://www.youtube.com/watch?v=E6wkvTG2Ofs&t=91s)
* [Use the LCD with I2C protocol](https://www.youtube.com/watch?v=EAeuxjtkumM)
* [Display custom characters on LCD](https://www.youtube.com/watch?v=bjblQqfjdWM&t=304s)
* [More about displaying custom characters on LCD](https://maxpromer.github.io/LCD-Character-Creator/)
* [Use the 4-digit 7-segment display - how the 12 pins work](https://www.youtube.com/watch?v=iZI1GjCvIiw&t=490s)
* [Useful library for the RTC module - instructions](https://github.com/JChristensen/DS3232RTC)
* [Instructions for using the _**LiquidCrystal_I2C**_ library](https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library)
* [Musical notes of the Nokia song played by the Buzzer](https://github.com/robsoncouto/arduino-songs/blob/master/nokia/nokia.ino)
* [Another example of Arduino timer](https://www.youtube.com/watch?v=nLfRUNcb0ZQ)
