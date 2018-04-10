# Part A. Writing to the Serial Monitor
###  a. Based on the readings from the serial monitor, what is the range of the analog values being read?
0-1023
###  b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have
10

# Part B. Voltage Varying Sensors
## 1. IR Distance Sensor
### a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the data sheet?
Please see the graph below. The X axis is the time, and I tried to keep the distance increasing in a fixed rate. There might be some error。
![X:time     Y: output](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/Screen%20Shot%202018-03-15%20at%202.02.19%20PM.png?raw=true)
It not totally match the data sheet. As the distance increase, there appear two peeks. A small one at a near distance and a big one which just matches the data sheet.

## 2. Accelerometer
### a. Include your accelerometer read-out code in your write-up.
```
#include <LiquidCrystal.h>
#include <Time.h>
#include <pitches.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);


#define ENC_A 9 //these need to be digital input pins 
#define ENC_B 10

int sensorPin = A0;
int ledPin = 13; 
int sensorValue = 0;
const int groundpin = 18;             // analog input pin 4 -- ground
const int powerpin = 19;              // analog input pin 5 -- voltage
const int xpin = A3;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A1;                  // z-axis (only on 3-axis models)



void setup() {
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);  
  Serial.begin (9600); 
  Serial.println("Start"); 
  lcd.begin(16, 2);   
}


void loop() {
  // delay before next reading:
  delay(100);
	lcd.noDisplay();
	lcd.clear();
	lcd.setCursor(0,0);
	delay(100);
	lcd.display();
	lcd.print(analogRead(xpin));
	lcd.print("\t");
	lcd.print(analogRead(ypin));
	lcd.print("\t");
	lcd.print(analogRead(zpin));
	lcd.println();
	delay(100);	

}

```
# Part C. Count/Time-Based Sensors
## 1. Rotary Encoder
Faster I rotate the encode, the smaller the logged data (volt) is.

# Part D. Logging values to the EEPROM and reading them back
## 1. Design your logger
### a. Turn in a copy of your final state diagram.
![Time to Flight Sensor +  Light Sensor = Pet Camera](https://wx4.sinaimg.cn/mw690/7094e76dgy1fpm9xbt6eij215d0qoq6p.jpg)

## 2. Reading and writing values to the Arduino EEPROM
### a. How many byte-sized data samples can you store on the Atmega328? 
1024 bit
### b. How would you get your analog data from the ADC to be byte-sized?
Devided by 4

## 3. Reading and writing values to the Raspberry Pi
![Data Logged ](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/Screen%20Shot%202018-04-09%20at%205.00.41%20PM.png?raw=true)
## 4. Create your data logger!
![Final Gram](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/1011523328369_.pic_hd.jpg?raw=true)
![Light Condition](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/Screen%20Shot%202018-04-09%20at%2010.24.57%20PM.png?raw=true)

[Light Data Logger for PetCam (Video)](https://drive.google.com/file/d/1USvzKxjpAfsyjv4GzRm03FveAta-tNmm/view?usp=sharing)
