# Make an Etch-a-Sketch!

## Part A. Node Canvas
### 1. Where in this code does the drawing occur?
In occurs in the client.js file in the public folder. It happens when it receives a message through socket.

### 2.What are the inputs to the drawing function?
It takes in x and y coordinate values in order to draw. 

### 3.How can the screen be cleared?
On io.emit('reset'); it commands to reset the board. 

## Part B. Etch a Sketch
### 1. Describe which sensors you are using as inputs and why.
I am using a joystick for navigation of the cursor. The joystick also has a press function which I am using for reset. I am also using two buttons for random width size and color. 

### 2. In what format does the server expect the X & Y values from the Arduino?
The arduino sends the x coordinate and y coordinate in a string value separated by comma: (398, 900)

### 3. What else does the Arduino need to do? The sensorCode folder has an almost working example.
The arduino needs to send reset, color and width message to the server when an action occurs so the server knows what to do next. 

### 4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?
The range would depend on the size of the screen/ viewport. It is better to map the values in the client side because we can easily get the viewport size from the client along with position of the cursor. 

### 5. How often do you need to be sending data from the Arduino?
The rate depends on the baud rate defined. Earlier it was set to 115200 bits per second and I changed it to 9600 to match with the different parts I am using. 

### 6.Include a copy of the Arduino code, and a copy of your Server and client side code
**client**
```var COLOR =  '#505050';  // This is the drawing color
var radius = 3;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value


//https://stackoverflow.com/questions/1484506/random-color-generator
function getRandomColor() {
    var letters = '0123456789ABCDEF';
    var color = '#';
    for (var i = 0; i < 6; i++) {
        color += letters[Math.floor(Math.random() * 16)];
    }
    return color;
}


    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });


    socket.on('width', function() {
        radius = Math.floor(Math.random()*10+1);
        console.log( 'width clicked' )
    });


    socket.on('color', function() {
        COLOR = getRandomColor();
        console.log( 'color clicked' )
    });

socket.on('new-pos', function(newPosition) { // handling new sensor values
  if (newPosition[0] <= ctx.width && newPosition[1] <= ctx.height) {
      console.log( 'new position' )
      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }
      else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOR;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); //from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
      }
   }
});
```

**Server**
```var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines
//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory
// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//
//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/ttyUSB0', {
//  baudRate:115200
 baudRate:9600
});
const parser = new readLine({
  delimiter: '\r\n'
});
// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }
  if(data=='width') {
    io.emit('width');
  }
  if(data=='color') {
    io.emit('color');
  }
  else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
  }
});
//----------------------------------------------------------------------------//
//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean
// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});
```

**Arduino**
```#define X A0 // x axis
#define Y A1 // y axis
#define BUTTON 12 // reset pin
#define WIDTH 7 // random width pin
#define COLOR 2 // random color pin
unsigned long targetTime=0;
const unsigned long interval=500; 
void setup(){
//   Serial.begin(115200);
  Serial.begin(9600);
  pinMode(X, INPUT);
  pinMode(Y, INPUT);
  pinMode(BUTTON, INPUT);
  pinMode(WIDTH, INPUT);
  pinMode(COLOR, INPUT);
}
void loop(){
  if(digitalRead(BUTTON)) {
    Serial.println("rst");
  }
  if(digitalRead(WIDTH)) {
    Serial.println("width");
  }
  if(digitalRead(COLOR)) {
    Serial.println("color");
  }
  if(millis()>=targetTime){
    targetTime= millis()+interval;
    Serial.println(String(analogRead(X))+","+String(analogRead(Y)));
  }
}
```

## Part C. Make it yours
### Upload video of your Etch-a-Sketch in action, being used by someone else in the class!
[Video](https://drive.google.com/file/d/1AQbxB57B30OSail0dIksbqlxzIHBKusO/view?usp=sharing)