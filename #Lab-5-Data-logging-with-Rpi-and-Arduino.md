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


# Part C. Count/Time-Based Sensors
## 1. Rotary Encoder

# Part D. Logging values to the EEPROM and reading them back
## 1. Design your logger
### a. Turn in a copy of your final state diagram.
![Time to Flight Sensor + Light Sensor = Pet Selfie camera](https://wx4.sinaimg.cn/mw690/7094e76dgy1fpm9xbt6eij215d0qoq6p.jpg)


## 2. Reading and writing values to the Arduino EEPROM
### a. How many byte-sized data samples can you store on the Atmega328? b. How would you get your analog data from the ADC to be byte-sized?