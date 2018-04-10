#  Part A. Revisiting Blink# 
_Luna Yang: ly354_
***


## 1. Blinking LEDs with Arduino
[Blinking Vedio 1](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)
### a. What line(s) of code do you need to change to make the LED blink (like, at all)? 
Based on the Blink file, I made the following modification:
* Set ledPin as 9
* Change out put to ledPin

### b. What line(s) of code do you need to change to change the rate of blinking?
Modify the delay(1000) to a smaller delay time.

### c. What circuit element would you want to add to protect the board and external LED?
A resistance

### Code
```
const int ledPin =  9;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(ledPin, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(ledPin, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);                       // wait for a second
  digitalWrite(ledPin, LOW);    // turn the LED off by making the voltage LOW
  delay(200);                       // wait for a second
}
```

***
## 2. Digitally toggle LEDs on and off using the Arduino

[Blinking Video 2](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)

### a. Which lines do you need to modify to correspond with your button and LED pins?
Based on the button file, I made the following modification:
* Set ledPin as 9
* Set butttonPin as 2

### b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.
Based on the button file, I made the following modification:
* Change the if statement in loop as "if (buttonState == LOW)"

### Code
```
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  9;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == LOW) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}
```

***

## 3. Fading LEDs on and off using Arduino
[Fading Video 1](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)
### a. Which line(s) of code do you need to modify to correspond with your LED pin?
Nothing need to be changed.

### b. How would you change the rate of fading?
If we want to make it fading faster, we can both increase the fadeValue or decrease the delay time for each for-loop.
For example, in order to make it fade in faster but fade out slower, I could increase fadeValue of fade-in for-loop and increase the delay time in fade-out for-loop.
```
void loop() {
  // fade in from min to max in increments of 5 points:
  for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 8) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 30 milliseconds to see the dimming effect
    delay(30);
  }

  // fade out from max to min in increments of 5 points:
  for (int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 5) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 30 milliseconds to see the dimming effect
    delay(100);
  }
}
```

### c. (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?
The relation between LED brightness and voltage is as below.

![](https://i.stack.imgur.com/jwHV9.png)

So in order to fade in linearly, we could set a relatively big fadeValue at the beginning, and decrease fadeValue after each loop. 

***


# Lab 4: Part B. Advanced Inputs
## 1. Potentiometer
[Potentiometer Vedio](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)
### a. Post a copy of your new code in your lab write-up.
```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on

  digitalWrite(ledPin,sensorValue/4) ;
}
```

***

## 2. Force Sensitive Sensor
[Force Sensor Vedio](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)
### a. What resistance values do you see from your force sensor?
Theoretically 0~1031 ohm. In practice, the maximum value would be smaller.

### b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)
logarithmic

### c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?
1023/255 = 4
So I divide the sensorValue by 4 to get the proper input.
Code is the same as 3a.


***

#Part C. Writing to the LCD

[LCD Video 1](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)

[LCD Video 2](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)

### a. What voltage level do you need to power your display? b. What voltage level do you need to power the display backlight?
display： 5V
backlight：3V

### b. What was one mistake you made when wiring up the display? How did you fix it?
The values were continually printed out in whole screen
-Add "lcd.clear();" in for loop before print out new value.

### c. What line of code do you need to change to make it flash your name instead of "Hello World"? 
“lcd.print("hello, Lu!")”

### d. Include a copy of your Lowly Multimeter code in your lab write-up.
```
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
int sensorPin = A0;
void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("0");
}

void loop() {
  int outputValue = analogRead(sensorPin);

  if (outputValue >= 10 && outputValue < 1031) {
    lcd.setCursor(0, 0);
    lcd.print(outputValue);
  }else{
    lcd.setCursor(0, 0);
    lcd.print(0);
  }
}
```


### e. Include a copy of your FSR thumb wrestling code in your lab write-up.
```
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
int sensorPinL = A0;
int sensorPinR = A1;
void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Begin");
}

void loop() {
  int outputValue1 = analogRead(sensorPinL);
  int outputValue2 = analogRead(sensorPinR);

  if (outputValue1 >= 10 && outputValue1 < 1031) {
    lcd.setCursor(0, 0);
    lcd.print(outputValue1);
  }else{
    lcd.setCursor(0, 0);
    lcd.print(0);
  }

    if (outputValue2 >= 10 && outputValue2 < 1031) {
    lcd.setCursor(0, 1);
    lcd.print(outputValue2);
  }else{
    lcd.setCursor(0, 1);
    lcd.print(0);
  }
}
```


***
# Lab 4: Part D. Timer

## Make a short video showing how your timer works, and what happens when time is up!
[Timer](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj)
This timer allows you to reset or begin the timer anytime by push the pressure sensor,even when it already began. 
When it is counting down, the number of left seconds or "Time is Up" will show on the LCD. 
The LED light will be also turned on to indicate that the time is up.

```
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
int sensorPin = A0;
int ledPin = 9; 
int startT = 0;
bool timing = false;
void setup() {
  // set up the LCD's number of columns and rows:
    lcd.begin(16, 2);
  pinMode(ledPin, OUTPUT);
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Press to Begin");
}

void loop() {
  int dur = millis()-startT;

  int outputValue = analogRead(sensorPin);
  if (outputValue >= 50 && outputValue < 1031) {
      timing=true;
      startT = millis(); 
      lcd.setCursor(0, 1);
      lcd.print("               ");  
      }
    
  if(timing){
      digitalWrite(ledPin, LOW);    
      if(dur<10000 && dur>=0){
      
        lcd.setCursor(0, 1);    
        lcd.print(10-dur/ 1000);
        lcd.print(" ");
        }else{
          lcd.setCursor(0, 1);
          lcd.print("Times Up!");       
          timing = false;                  
        }
    }else {
        digitalWrite(ledPin, HIGH);
    }
}
```
[Video Folder](https://drive.google.com/drive/folders/1HnkQvW5udwnpdylzm78570i-bei5yGFj?usp=sharing)