_by Maria-Alexandra Barbu_

_Read Time: 8-10 minutes_

## Table of Contents
1. [Key Features and General Information](#Key-Features-and-General-Information)<br>
   1.1 [Main Features and Use Cases](#Main-Features-and-Use-Cases)<br>
   1.2 [Tinkercad overview](#Tinkercad-overview)
2. [Hardware Design Details](#Hardware-Design-Details)<br>
   2.1 [Core Components](#Core-Components)<br>
   2.2 [Electronic Design](#Electronic-Design)
2. [Architectural Details](#Architectural-Details)

### Key Features and General Information
#### Main Features and Use Cases
This project creates a **real-time clock** that also functions as a **timer with alarm** - a kitchen object useful to measure cooking time and always have an accurate time perception. As long as the _**Turn_On**_/_**Reset**_ button of the timer is not pressed, the _**LCD**_ displays the hour, minute, second, day, month and year in real time.<br><br>
The timer function is started by pressing a button. The timer is built using a _**7-segment 4-digit display**_, so it can measure the passage of up to 9999 seconds, or almost 3 hours (enough to perform its kitchen timer functionality). It can be adjusted to count as many seconds as desired using the two "plus" and "minus" buttons (in default mode, it counts 60 seconds).<br><br>
Once the time has elapsed, the _**buzzer**_ will play an alarm melody and an animated message will be displayed on the LCD to let the user know that the cooker can be turned off. The timer can be **reset** any number of times by pressing a button. 

#### Tinkercad overview
Below you can see the circuit design made in [Tinkercad](https://www.tinkercad.com/).

![Circuit design](https://github.com/Maria56461/Technical-Writing-Portfolio/blob/main/Kitchen%20Timer%20and%20Real%20Time%20Clock.png)

### Hardware Design Details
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
#### Electronic Design
![Electronic Design](

### Architectural Details
The following picture shows the architectural diagram of the project.<br><br>Directly to the **Arduino board** I connected a **Breadboard**, an **LCD** and a battery powered **Real Time Clock** (RTC) module. This module, once correctly set at the first use, can keep the correct time at the next uses even if the Arduino board is disconnected from the PC. Both the RTC module and the LCD use the **I2C protocol**, which makes connection to the board much easier and brings the advantage of pin saving.<br><br>To the Breadboard I connected 4 **buttons**, a **piezo buzzer** and a **4-digit 7-segment display** that shows the countdown when the timer function is activated. This display has 12 pins (one of the pins is unused, pins A-G are for each of the 7 segments of a digit, and pins D1-D4 are for indicating the status of each of the 4 digits- if that digit displays something, the corresponding pin will be set on _LOW_, otherwise it will be set on _HIGH_).
