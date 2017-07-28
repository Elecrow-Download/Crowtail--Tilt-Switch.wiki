The Crowtail- Tilt Switch is the equivalent of a button, and is used as a digital input. Inside the tilt switch is a pair of balls that make contact with the pins when the case is upright. Tilt the case over and the balls don't touch, thus not making a connection.

![](https://www.elecrow.com/wiki/images/thumb/3/3d/Crowtail-_Tilt_Switch.JPG/400px-Crowtail-_Tilt_Switch.JPG)

Feature:

Crowtail Interface;

Easy to use.


Specification:

Item	Min	Typical	Max	Unit

Voltage	4.75	5.0	5.25	V

Connect angle	10° ~170°	-

Disconnect angle 190° ~350°	-

Electrical life	 100000	      cycles

Usage

1. Hardware connection

![](https://www.elecrow.com/wiki/images/thumb/f/f4/Tiltswitch.jpg/600px-Tiltswitch.jpg)

2. Copy and paste code below to a new Arduino sketch.

void setup()

{
  
 pinMode(4, INPUT); //connect to Crowtail- Tilt Switch  
  
 pinMode(5, OUTPUT);//connect to Crowtail- LED

}

void loop()

{ 

 if (digitalRead(4)==HIGH)

 {
  
 digitalWrite(1, HIGH);
   
delay(100);
  
 digitalWrite(5, HIGH);

 }
 
else

{
  
 digitalWrite(5, LOW);
 
} 

}

3. Test result:

![](https://www.elecrow.com/wiki/images/thumb/d/d5/Tilt_Switch_result1.jpg/500px-Tilt_Switch_result1.jpg)

![](https://www.elecrow.com/wiki/images/thumb/2/21/Tilt_Switch_result2.jpg/500px-Tilt_Switch_result2.jpg)
