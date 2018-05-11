# Design 
   When cat steps on the pressure sensor, timer begins to count down 3s and light sensor detect the light condition. At the same time, speaker plays sounds to attract cat’s attention. If the light is good and cat is facing to the camera, camera will take picture for it. 
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/1231525800963_.pic.jpg?raw=true)
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/1181525726675_.pic_hd.jpg?raw=true)
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/1201525726679_.pic_hd.jpg?raw=true)


# Verplank Diagram
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/new%20doc%202018-05-08%2017.09.08_1.jpg?raw=true)


# State Diagrams
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/IMG_1232.PNG?raw=true)

# Lasercut File
[CAT](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/Cat.svg)
[BOTTOM](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/CameraButtonStand.svg)

# Circuit
![](https://github.com/yl89757jj/Developing-and-Designing-Interactive-Devices/blob/master/circuit.jpg?raw=true)

# Project Code
## Arduino
```#include "pitches.h"
#include "Adafruit_VL53L0X.h"

void(* resetFunc) (void) = 0;
int redPin= 12;
int greenPin = 11;
int bluePin = 10;

int redPin2= 7;
int greenPin2 = 6;
int bluePin2 = 5;

int singlePin = 3;
int lightPin = A2; 
const int buttonPin = 2;



int buttonState;
int lightValue = 0; 
int count;
bool triggerOn;

char inChar;


//Speaker
int melody[] = {
  NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4
};

int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};


//Distance
//Adafruit_VL53L0X lox = Adafruit_VL53L0X();


void setup() {
//  inChar = 'H';
  Serial.begin(9600);
//  setColor2(225,225,0);
//  setColor(0,225,225);
  
//BUTTON
  pinMode(buttonPin,INPUT);
  pinMode(lightPin,INPUT);
  
//  RGB LED
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);

  pinMode(redPin2, OUTPUT);
  pinMode(greenPin2, OUTPUT);
  pinMode(bluePin2, OUTPUT);

  pinMode(singlePin, OUTPUT);

  triggerOn = false;
  count=0;

// distance
//  // wait until serial port opens for native USB devices
//  while (! Serial) {
//    delay(1);
//  }
//  
////  Serial.println("Adafruit VL53L0X test");
//  if (!lox.begin()) {
////    Serial.println(F("Failed to boot VL53L0X"));
//    while(1);
//  }
//  // power 
////  Serial.println(F("VL53L0X API Simple Ranging example\n\n")); 

}


void loop(){
// trigger  
  if(Serial.available()) {
    inChar = (char)Serial.read();
  }


  // if we get a 'H', turn the LED on, else turn it off
  if(inChar == 'H'){
    triggerOn = true;
    if(count==0){
      playSound();
      count = 1;
    }
  }
  else{
    triggerOn=false;
    if(count>0){
      resetFunc();
    }
  }

 
  //light
  if(triggerOn){
    analogWrite(singlePin,225);
    lightValue = analogRead(lightPin)/10;
    if(lightValue < 80){
      setColor(225,225,225);
      setColor2(225,225,225);      
//      Serial.println("light");
    }else{
      setColor(0, 0, 0);
      setColor2(0, 0, 0);
//      Serial.println("dark");    
    } 


    int newState = digitalRead(buttonPin);
    if (buttonState != newState) {
      buttonState = newState;
      if(buttonState == HIGH){
        Serial.println("trigger1");
      }else{
        delay(3000);
        Serial.println("trigger2");
      }
    }

//sound + distance
//    VL53L0X_RangingMeasurementData_t measure;    
//    Serial.print("Reading a measurement... ");
//    lox.rangingTest(&measure, false); // pass in 'true' to get debug data printout!
//    if (measure.RangeStatus != 4) {  // phase failures have incorrect data
//      Serial.print("Distance (mm): "); Serial.println(measure.RangeMilliMeter-40);
//    } else {
//      playSound();
//      noTone(8);
//    }  
  }
  //end loop()
}
  




//RGB LED`
void ledLoop() {
  setColor(255, 0, 0);
  setColor2(255, 0, 0);// Red Color
  delay(500);
  setColor(0, 255, 0);
  setColor2(0, 255, 0);// Green Color
  delay(500);
  setColor(0, 0, 255);
  setColor2(0, 0, 255);// Blue Color
  delay(500);
  setColor(255, 255, 255);
  setColor2(255, 255, 255);// White Color
  delay(500);
  setColor(170, 0, 255);
  setColor2(170, 0, 255);// Purple Color
  delay(500);
}

void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin, redValue);
  analogWrite(greenPin, greenValue);
  analogWrite(bluePin, blueValue);
}

void setColor2(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin2, redValue);
  analogWrite(greenPin2, greenValue);
  analogWrite(bluePin2, blueValue);
}

//SPEAKER
void playSound(){
    for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second divided by the note type.
    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(8, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(8);
  }
}
//
//void distance(){
//  VL53L0X_RangingMeasurementData_t measure;    
//  Serial.print("Reading a measurement... ");
//  lox.rangingTest(&measure, false); // pass in 'true' to get debug data printout!
//  if (measure.RangeStatus != 4) {  // phase failures have incorrect data
//    Serial.print("Distance (mm): "); Serial.println(measure.RangeMilliMeter-40);
//  } else {
//    playSound();
//  }    
//  delay(100);
//}
```

## Server
```/*
server.js

Authors:David Goedicke (da.goedicke@gmail.com) & Nikolas Martelaro (nmartelaro@gmail.com)

This code is heavily based on Nikolas Martelaroes interaction-engine code (hence his authorship).
The  original purpose was:
This is the server that runs the web application and the serial
communication with the micro controller. Messaging to the micro controller is done
using serial. Messaging to the webapp is done using WebSocket.

//-- Additions:
This was extended by adding webcam functionality that takes images remotely.

Usage: node server.js SERIAL_PORT (Ex: node server.js /dev/ttyUSB0)

Notes: You will need to specify what port you would like the webapp to be
served from. You will also need to include the serial port address as a command
line input.
*/
var looksSame = require('looks-same');
var easyimg = require('easyimage');
var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var SerialPort = require('serialport'); // serial library
var Readline = SerialPort.parsers.Readline; // read serial data as lines
//-- Addition:
var NodeWebcam = require( "node-webcam" );// load the webcam module
var img1;
var img2;
//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory

// check to make sure that the user provides the serial port for the Arduino
// when running the server
if (!process.argv[2]) {
  console.error('Usage: node ' + process.argv[1] + ' SERIAL_PORT');
  process.exit(1);
}

// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//--Additions:
//----------------------------WEBCAM SETUP------------------------------------//
//Default options
var opts = { //These Options define how the webcam is operated.
    //Picture related
    width: 1280, //size
    height: 720,
    quality: 100,
    //Delay to take shot
    delay: 0,
    //Save shots in memory
    saveShots: true,
    // [jpeg, png] support varies
    // Webcam.OutputTypes
    output: "jpeg",
    //Which camera to use
    //Use Webcam.list() for results
    //false for default device
    device: false,
    // [location, buffer, base64]
    // Webcam.CallbackReturnTypes
    callbackReturn: "location",
    //Logging
    verbose: false
};
var Webcam = NodeWebcam.create( opts ); //starting up the webcam

//---------------------- SERIAL COMMUNICATION (Arduino) ----------------------//
// start the serial port connection and read on newlines

const serial = new SerialPort(process.argv[2], {});
const parser = new Readline({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) {
      /// First, we create a name for the new picture.
    /// The .replace() function removes all special characters from the date.
    /// This way we can use it as the filename.
  /*  if(data =="light"){
    
    
    var imageName = new Date().toString().replace(/[&\/\\#,+()$~%.'":*?<>{}\s-]/g, '');

    console.log('Cat is making a picture at'+ imageName); // Second, the name is logged to the console.

    //Third, the picture is  taken and saved to the `public/`` folder
    NodeWebcam.capture('public/'+imageName, opts, function( err, data ) {
    io.emit('newPicture1',(imageName+'.jpg')); ///Lastly, the new name is send to the client web browser.
    /// The browser will take this new name and load the picture from the public folder.
  });*/

  console.log('Data:', data);
  io.emit('server-msg', data);

});
//---------------------- WEBSOCKET COMMUNICATION (web browser)----------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  // if you get the 'ledOFF' msg, send an 'L' to the Arduino
  socket.on('ledOFF', function() {
    console.log('ledOFF');
    serial.write('L');
  });

  socket.on('ledON', function() {
    console.log('ledON');
    serial.write('H');
  });
  socket.on('takePicture1', function() {
  
    /// First, we create a name for the new picture.
    /// The .replace() function removes all special characters from the date.
    /// This way we can use it as the filename.
    var imageName = new Date().toString().replace(/[&\/\\#,+()$~%.'":*?<>{}\s-]/g, '');

    console.log('You are  making a picture at'+ imageName); // Second, the name is logged to the console.

    //Third, the picture is  taken and saved to the `public/`` folder
    NodeWebcam.capture('public/'+imageName, opts, function( err, data ) {
    io.emit('newPicture1',(imageName+'.jpg')); ///Lastly, the new name is send to the client web browser.
    });
});


  socket.on('takePicture2', function() {
  
    /// First, we create a name for the new picture.
    /// The .replace() function removes all special characters from the date.
    /// This way we can use it as the filename.
    var imageName = new Date().toString().replace(/[&\/\\#,+()$~%.'":*?<>{}\s-]/g, '');

    console.log('You are  making second picture at'+ imageName); // Second, the name is logged to the console.
    NodeWebcam.capture('public/'+imageName, opts, function( err, data ) {
    io.emit('newPicture2',(imageName+'.jpg')); ///Lastly, the new name is send to the client web browser.
   });
 
});

  // if you get the 'disconnect' message, say the user disconnected
  socket.on('disconnect', function() {
    console.log('user disconnected');
  });

});
```
## Client
```var socket = io();

// send out LedOn message over socket
function ledON() {
  socket.emit('ledON');
}

// send out ledOFF message over socket
function ledOFF() {
  socket.emit('ledOFF');
}

//-- Addition: Forward the `Take a picture` button-press to the webserver.
function takePicture1(){
  socket.emit('takePicture1');
}

function playSound(){
  socket.emit('sound');
}

function takePicture2(){
  socket.emit('takePicture2'); 
}

function endTaking(){
  socket.emit('end');
}

//-- Addition: This function receives the new image name and applies it to html element.

socket.on('newPicture1', function(msg) {
  document.getElementById('pictureContainer1').src=msg;
});

socket.on('newPicture2', function(msg) {
  document.getElementById('pictureContainer2').src=msg;
});
socket.on('server-msg', function(msg) {
  msg = msg.toString();
  console.log('msg:', msg);
  switch (msg) {
    case "trigger1":
      takePicture1();
    case "trigger2":
      takePicture2();           
    case "light":
      document.body.style.backgroundColor = "white";
      console.log("white");
      break;
    case "dark":
      document.body.style.backgroundColor = "black";
      console.log("black");
      break;
    default:
      //console.log("something else");
      break;
  }
});
```
## HTML
```<!doctype html>
<html>
    <head>
        <meta charset="utf8"/>
        <title>Interaction Engine - Hello You!</title>
        <script src="/socket.io/socket.io.js"></script>
    </head>
    <body>
        <body bgcolor="#000">
        <button onclick="ledON()">CAMERA ON</button>
        <button onclick="ledOFF()">CAMERA OFF</button>


      </br>
        <img src="" id= "pictureContainer1" alt="WebCam image  made by the webserver">
        <img src="" id= "pictureContainer2" alt="WebCam image  made by the webserver">
        <script src="client.js"></script>
    </body>
</html>
```
# Demo
[Vedio](https://drive.google.com/file/d/143WQ7I_39V3Xy40VJnqO70TrYDPFVdsX/view?usp=sharing)