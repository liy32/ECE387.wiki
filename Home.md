##ECE 387 Midterm Project Report

  "Embedded system is a computer system with a dedicated function within a larger mechanical or electrical system." 
In embedded system, many hardware and mechanical parts compose a completed devise and there is a microcontroller to 
control all components. For this midterm project, we design a simple embedded system: distance sensor alarm.


  This distance sensor alarm is used to detect objects and calculate specific distance value that can be displayed in a 
screen to let people know it clearly and directly. If distance value is smaller than 30cm, three LED lights will 
successively light and buzzer will produce sharper sound to remind people as distance become smaller. If distance is larger 
than 50cm, it will display “out of range”, lights and buzzer keeps state LOW. 

  The microcontroller I used is Arduino UNO and main chips and components I used in distance sensor alarm are an ultrasonic sensor: HC-SR04, three LED lights, a buzzer and a 1602 LCD liquid crystal screen. Through control Arudino UNO by software Arduino to further control these chips and components.

  The most important chip: ultrasonic sensor, is used to detect object by sending a 40kHz signal, if it receives a pulse signal back, which means there is a object in front of it. Since human can only hear sound frequency from 20Hz to 20kHz, this sensor has almost no noise while working. Its detection range is from 2cm to 4m and accuracy could reach to 3mm, which is very precise. Because ultrasonic sensor could record time from sending signal to receiving pulse signal back, we can calculate specific distance value by formula distance=(duration time * velocity of sound)/2. In HC-SR04, there are 4 pin for connection, VCC, GND, TRIG and ECHO, where Trig is input and Echo pin is output. (More parameter and information about HC-SR04 could be viewed in http://www.micropik.com/PDF/HCSR04.pdf). How this sensor work can be viewed in following diagram more clearly. 
![HC-SR04](http://microcontrollerelectronics.com/wp-content/uploads/2014/10/HCSR04.jpg)
![HC-SR04](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/167ad2/how-to-use-ultrasonic-sensor-hc-sr04-in-arduino/Images/HC-SR04.jpg)

  LCD1602 crystal liquid screen is used as chip interface, the specific distance value achieved by ultrasonic sensor display on it. LCD 1602 is a low power 16 characters by 2 lines liquid crystal display, with serial interface. There are 16 pin and when connect it, a 10k potential is essential, which is used to adjust contrast of screen. When I did this project, I didn’t use potential at first, the word displayed in LCD is not bright enough to read them. At the same time, the last two pin A,K is for backlight, so LCD 1602 can be viewed in darkness and adjustable contrast. (More information can be viewed in http://www.elecrow.com/download/LCD1602.pdf). The connection of LCD 1602 to Arduino is shown below. 

![LCD1602](http://yourduino.com/sunshop2/images/products/large_62_LCD-1602-2.jpg)
![LCD1602](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Schem.png)

  The last two main components are buzzer and LED lights, piezo buzzer I used is a small 12mm round speaker that operates around the audible 2kHz range. We change its sound by altering its frequency. The larger frequency is, the sound is sharper. Buzzer and light’s diagram are shown below. 

![LED light](http://a.pragprog.com/magazines/2010-07/images/leds__4z1zpv__.jpg)
![Buzzeer](http://www.futurlec.com/Pictures/PCB_Mount_Buzzer.jpg)

  In distance sensor alarm, we connect all chips and components as shown below:
![LCD connection](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)
![HC-SR04](http://cdn.instructables.com/FBN/QVIF/HJA2EJX2/FBNQVIFHJA2EJX2.MEDIUM.jpg)


**Three LED:**

positive————pin 8, 9, 10

negative————330Ω resistor————GND

**Buzzer:**

Positive-----13

Negative----330Ω resistor-----GND

**HC-SR04:**

VCC----VCC

GND----GND

Trig-----pin7

Echo----pin6

**LCD1602 Screen:**

VSS----GND

VDD----VCC

VO-----10k Potential----VCC/GND

RS-----pin12

RW----GND

E-------pin11

D4-----pin5

D5-----pin4

D6------pin3

D7-----pin2

A-----330Ω Resistor------VCC

K-----GND

  I write Arduino code to control these components. First of all, I define all pin number, and use LCD Arduino liarbry: "LiquidCrystal.h", which could use simple function in library to control LCD1602. I use function “lcd.print()” function to display my project name and distance value, function"lcd.clear()" to clear screen in order to display distance value next. 

`#define trigPin 7`

`#define echoPin 6`

`#define led 8`

`#define led2 9`

`#define led3 10`

`#define buzzer 13`

`#include <LiquidCrystal.h>`

`LiquidCrystal lcd(12, 11, 5, 4, 3, 2);`

`int sound = 250;`

`void setup() {`
  
`Serial.begin (9600);`
  
`pinMode(trigPin, OUTPUT);`

  `pinMode(echoPin, INPUT);`

  `pinMode(led, OUTPUT);`

  `pinMode(led2, OUTPUT);`

  `pinMode(led3, OUTPUT);`


  `pinMode(buzzer, OUTPUT);`

  `lcd.begin(16,2);`

  `lcd.print("electronics");`

  `lcd.setCursor(0,1);`

  `lcd.print("project.org");`

  `delay(2000);`

  `lcd.clear();`

  `lcd.print("Welcome To");`

  `lcd.setCursor(0,1);`

  `lcd.print("Distance Meter");`

  `delay(2000);`

  `lcd.clear();`

  `lcd.setCursor(0,1);`

  `lcd.print("ElectronicsProject");`
 
`}`

  In my code, “distance = (duration/2) *0.034049;” is used to calculate specific distance value where duration is time from sending signal to receiving pulse signal back, it is derived by function “pulseIn(echoPin, HIGH)”. I used formula mentioned above to calculate distance by duration times velocity of sound in cm/ms. This value could display on LCD 1602 directly. 
  
  As for buzzer and LED lights, I use if function to let them be HIGH state when distance is smaller than 30cm, and let buzzer produce sharper sound by changing its frequency from 250 to 270Hz in function “tone(buzzerpin, frequency);”. Thus, when distance is smaller than 5 cm finally, three LED would light and buzzer produces sharpest sound.

  This distance sensor alarm could also be used in reality. For instance, it could be parking sensor, when driver park car, this sensor would remind them to avoid collision. It can also help blind person to avoid obstacles in front of them by sound. 

###Demo Video

I recorded how this distance sensor alarm work and upload it in Youtube, here is the link of my video:
[Demo Video](https://youtu.be/M2E4H7XWJAI)

###Citation
http://www.instructables.com/id/Arduino-Distance-Detector-with-a-Buzzer-and-LEDs/

https://en.wikipedia.org/wiki/Embedded_system

https://www.arduino.cc/en/Tutorial/HelloWorld

https://www.arduino.cc/en/Reference/Tone

http://www.micropik.com/PDF/HCSR04.pdf

http://www.embeddedadventures.com/datasheets/LCD-1602_hw_v1_doc_v1.pdf