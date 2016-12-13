```arduino

/*Motor speed controller: 
If the value is small, the engine turns fast. 
If the value is large, the engine turns slow. */
#define Velocity 400  

//Variable definitions:
// constants won't change. They're used here to
// set pin numbers

int steps1 = 2;       // the number of the steps pin by motor 1
int steps2 = 4;       // the number of the steps pin by motor 2
int direction1 = 3;   // the number of the direction pin by motor 1
int direction2 = 5;   // the number of the direction pin by motor 2
int passos = 200;     // the number of the steps that the motor makes in a turn
int reset1 = 9;       // the number of the reset pin by motor 1
int reset2 = 10;      // the number of the reset pin by motor 2
int button1 = 13;     // the number of the pushbutton pin 1
int button2 = 12;     // the number of the pushbutton pin 2
int button3 = 11;     // the number of the pushbutton pin 3
int volta = 1248;     // The number that makes the motor when does when I tell it to make a "volta"
int t = 100;          // Time waiting for the car to perform an action behind another
int turn90 = 3075;    // Turns you have to make the car to rotate 90 degrees




void setup() {
  // initialize the moviment motor pin as an output:
  pinMode(steps1, OUTPUT);
  pinMode(steps2, OUTPUT);
  pinMode(direction1, OUTPUT);
  pinMode(direction2, OUTPUT);
  pinMode(reset1, OUTPUT);
  pinMode(reset2, OUTPUT);

  // initialize the pushbutton pin as an input:
  pinMode(button1, INPUT_PULLUP);
  pinMode(button2, INPUT_PULLUP);
  pinMode(button3, INPUT_PULLUP);

  Serial.begin (9600);

}

void loop() {


// how to do a square
straight (p, dir);         // Make a straight (p = long & dir = forward)
rotation (turn90, !dir);    // rotate right 90 degrees
straight (p, dir);         // Make a straight (p = long & dir = forward)
rotation (turn90, !dir);    // rotate right 90 degrees
straight (p, dir);         // Make a straight (p = long & dir = forward)
rotation (turn90, !dir);    // rotate right 90 degrees
straight (p, dir);         // Make a straight (p = long & dir = forward)
}

// Function to create a straight line

void straight (int p, boolean dir) {       
  // We define "p" as long as we want it to be the straight line 
  // We define "dir" to go forward or backward: true = front & false = Back
  digitalWrite(direction1, !dir);     // if the motor 1 goes forward
  digitalWrite(direction2, !dir);     // the motor 2 goes forward, or the opposite

  for (int i = 0; i < p; i++) {       //While "i" is smaller than "p", which I saw repeating it by adding one. 
                                      //It is equivalent to the number of turns (200 is 360 degrees) or micropas
    digitalWrite(steps1, LOW);        // This LOW to HIGH change is what creates the
    digitalWrite(steps2, LOW);        
    delayMicroseconds(Velocity);      // It regulates the speed, the lower the speed.
    digitalWrite(steps1, HIGH);       // to the A4988 (driver) to advance once per power pulse.
    digitalWrite(steps2, HIGH);       
    delayMicroseconds(Velocity);      // It regulates the speed, the lower the speed.
  }
}


// Function to create a rotation:

void rotation (int p, boolean dir) {
  // We define "p" as long as we want it to turn
  // We define "dir" to turn left or right: true = left & false = right
  digitalWrite(direction1, dir);      // the motor 1 goes forward
  digitalWrite(direction2, !dir);     // the motor 2 goes backward, or the opposite

  for (int i = 0; i < p; i++) {       // While "i" is smaller than "p", which I saw repeating it by adding one. 
                                      //It is equivalent to the number of turns (200 is 360 degrees) or micropas
    digitalWrite(steps1, LOW);        // This LOW to HIGH change is what creates the
    digitalWrite(steps2, LOW);        
    delayMicroseconds(Velocity);      // It regulates the speed, the lower the speed.
    digitalWrite(steps1, HIGH);       // to the A4988 (driver) to advance once per power pulse.
    digitalWrite(steps2, HIGH);       
    delayMicroseconds(Velocity);      // It regulates the speed, the lower the speed.
  }
}

```

Here you can see the final graphic loop draw: 

![] (https://github.com/croman07/ARDUINO-PROJECT/blob/master/Square.jpeg)
