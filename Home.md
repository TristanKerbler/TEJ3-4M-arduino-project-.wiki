
****Tristan And Sacha’s Arduino Traffic Light:****


**Step 1:** unpack arduino and pull up tutorial
Sacha grabbed our arduino because I am to short


![IMG_4987](https://user-images.githubusercontent.com/131679783/234016070-ecf63d51-17f2-42c3-bf3e-70c2522dfe6a.jpeg)


**Step 2:** gather parts needed for traffic light
Sacha and I gathered the parts from our box
In total we needed: a breadboard, red yellow and green LED’s, connecting wires, one 10k ohm resistor, one push button switch, six 220 ohm resistors.


![IMG_4988](https://user-images.githubusercontent.com/131679783/234020011-db2aad74-f8ab-408d-b766-c9bf6a820ffa.jpeg)
 

**Step 3:** put together traffic light with parts gathered
Sacha and I took turns attaching parts to the arduino from the tutoria.


![IMG_4989](https://user-images.githubusercontent.com/131679783/234017171-22986f27-606f-4fc1-b2bd-b0664d8754c0.jpeg)


**Step 4:** use provided code program the arduino 
Sacha used the school computer to transfer the code to the arduino through the arduino app.


![IMG_4991](https://user-images.githubusercontent.com/131679783/234017341-2fbd5b61-1bcd-49d2-bef2-0997d4a19344.jpeg)


**Step 5:** run the code 
Our code wouldn't run so we messed around with it for a while 
There was some unicode in the code on the website. Basically there were spaces in the code we had to remove.
Unfortunately that wasn't the only problem.


**Code for Arduino traffic light **

````
int red = 10;
int yellow = 9;
int green = 8;

void setup(){
    pinMode(red, OUTPUT);
    pinMode(yellow, OUTPUT);
    pinMode(green, OUTPUT);
}

void loop(){
    changeLights();
    delay(15000);
}

void changeLights(){
    // green off, yellow on for 3 seconds
    digitalWrite(green, LOW);
    digitalWrite(yellow, HIGH);
    delay(3000);

    // turn off yellow, then turn red on for 5 seconds
    digitalWrite(yellow, LOW);
    digitalWrite(red, HIGH);
    delay(5000);

    // red and yellow on for 2 seconds (red is already on though)
    digitalWrite(yellow, HIGH);
    delay(2000);

    // turn off red and yellow, then turn on green
    digitalWrite(yellow, LOW);
    digitalWrite(red, LOW);
    digitalWrite(green, HIGH);
    delay(3000);
}

````
**Tue April 25 **

**Extra step**

Sacha and I rewired the arduino because of the trouble we were having, in the end it started to work but was missing a delay and both the red and yellow light interlaced 
so we will fix i.

**Update**

we put back the original code and it works now.
its funny because we thought we messed it up but it turns out that both yellow and red are supposed to turn on at the same time when transitioning from red to green 


![IMG_5038](https://user-images.githubusercontent.com/131679783/234294381-72949689-4240-42a3-8016-4e3dface08e8.jpeg)


**Step 6:** add button 

after setting up the board we added a button to turn our system on and off, this consisted of adding a 10K resistor, a button and wiring it all into our board 


![IMG_5040](https://user-images.githubusercontent.com/131679783/234299305-b0e92a38-07ea-4252-896a-fbb61246de81.jpeg)


**code for system;**

````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12; // button is on pin 12
void setup(){
pinMode(red, OUTPUT);
pinMode(yellow, OUTPUT);
pinMode(green, OUTPUT);
pinMode(button, INPUT);
digitalWrite(green, HIGH);
}

void loop() {
if (digitalRead(button) == HIGH){
delay(15); // software debounce
if (digitalRead(button) == HIGH) {
// if the switch is HIGH, ie. pushed down - change the lights!
changeLights();
delay(5000); // wait for 5 seconds
}
}
}

void changeLights(){
// green off, yellow on for 2 seconds
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(2000);

// turn off yellow, then turn red on for 4 seconds
digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
delay(4000);

//red and yellow on for 2 seconds (red is already on though)
digitalWrite(yellow, HIGH);
delay(2000);

//turn off red and yellow, then turn on green
digitalWrite(yellow, LOW);
digitalWrite(red, LOW);
digitalWrite(green, HIGH);
delay(2000);}
````


**Wed April 26 **

**Step 7:** the buzzer 

Today Sacha and I added a buzzer to our system that turns on when the green light is enabled 
I decided to see if i could use my minimal knowledge of breadboards and circuits to make it work and it did! I wired a yellow jumper cable before the resistor to take power from when the green light is enabled, I then ran it over to 13,J socket when i put the buzzer crossing from 13,G to 16,G I then ran a jumper from 16,J back to Ground on the arduino. 

![IMG_5053](https://user-images.githubusercontent.com/131679783/234606046-3e784318-5761-4dbb-8c7a-017751957706.jpeg)

**Monday May 1**

**Step 7:** the sequel of the buzzer: the buzzed 

Sacha and I wanted to know if our wiring worked and Mr Wang said we should be able to make it beep and such, meaning we have to connect it to our code. 

Sacha and I have had many struggles connecting it to pin 11 and actually getting our arduino to recognise it.

Our problem for today is that the buzzer code messes up the button code and vice versa 

**Tuesday May 2**

the buzzer finally works! (with code) today Sacha and I rewired the buzzer and button, we also fixed our code by getting rid of some random button delay

**this source helped us understand the button a little better:**

https://roboticsbackend.com/arduino-push-button-tutorial/#:~:text=Plug%20the%20push%20button%20in,right%20legs%20are%20connected%20together.

**Step 8:** Add buzzer weeooowewooo noise

Sacha made a new strand of code that turns the buzzer on and off to make a cross guard noise!
the problem is that the new buzzing code is not a loop and stops turning off and on after about 4 seconds so we will fix our problem next class.

**Wednesday May 3**

Still working on looping the buzzer on and off sound 

While Sacha is working on the code for that while I work of **Step 9:** Connect LCD screen 

At first the LCD screen isnt working because i was missing a piece but then I found a tutorial that included all the parts we already have
here it is: 

https://howtomechatronics.com/tutorials/arduino/lcd-tutorial/

![IMG_0179](https://user-images.githubusercontent.com/131679783/235935200-0f939679-f8c5-46ea-8c9a-7a2daf1775da.jpeg)

I was able to connect the LCD screen and it turns on! Next all we need to do is add the code for it.



 **Tuesday May 9 **

the buzzer beeping works and the LCD turns on, unfortunately we didn't have enough time to code the LCD but at leased the circuit works 

**Thursday May 11**

We are finished the assignment so here is a finished copy of all of our code:

````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12;
int buzzer = 11;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  pinMode(buzzer,OUTPUT);
  digitalWrite(green,HIGH); 
}
void loop() {
if (digitalRead(button) == HIGH) {
changeLights();
delay(2000); 
if (digitalRead(red) == HIGH)
changeLights();
}
}

void changeLights(){

  digitalWrite(green, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(buzzer, LOW);
  digitalWrite(red,HIGH);
  delay(1000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, HIGH);
  delay(2000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(1000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  buzzerm();
  delay(2000);
  
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer, LOW);
  delay(2000);
   
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(1000);
  
}

void buzzerm(){
if (digitalRead(green) == HIGH) {

  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(900);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  
}
}
````








