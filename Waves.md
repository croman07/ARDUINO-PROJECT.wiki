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
int turn60 = 4050;    // Turns you have to make the car to rotate 60 degrees
int p2 = 0;           // the number of multiplier that tells us how fast one engine is more than another
int l = 0;            // defined the lastcurrent of the button 1
int l1 = 0;           // defined the lastcurrent of the button 2
int l2 = 0;           // defined the lastcurrent of the button 3
int c = 0;            // defined the current number of the button 1
int c1 = 0;           // defined the current number of the button 2
int c2 = 0;           // defined the current number of the button 3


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

archleft(volta,5,true);
archright(volta,5,true);
archleft(volta,5,true);
archright(volta,5,true);
archleft(volta,5,true);
archright(volta,5,true);
archleft(volta,5,true);
archright(volta,5,true);
archleft(volta,5,true);
archright(volta,5,true);

}
// Function to create a left arch:

void archleft (int p, int p2, boolean dir) {
  // We define "p" as long as we want it to turn
  // We define "p2" that is the number of multiplier that tells us how fast one engine is more than another
  // We define "dir" to go left or right: true = left (forward) & false = right (backward)
  digitalWrite(direction1, dir);      // the motor 1 goes forward
  digitalWrite(direction2, !dir);     // the motor 2 goes backward, or the opposite

  for (int i = 0; i < p; i++) { 
    digitalWrite(steps1, LOW);
    delayMicroseconds(Velocity);  
    digitalWrite(steps1, HIGH);
    delayMicroseconds(Velocity);

    for (int j = 0; j < p2; j++) {
      digitalWrite(steps2, LOW);
      delayMicroseconds(Velocity);
      digitalWrite(steps2, HIGH);
      delayMicroseconds(Velocity);
    }

  }
}

// Function to create a right arch:

void archright (int p, int p2, boolean dir) {
  // We define "p" as long as we want it to turn
  // We define "p2" that is the number of multiplier that tells us how fast one engine is more than another
  // We define "dir" to go left or right: true = right (forword) & false = left (backward)
  digitalWrite(direction1, dir);
  digitalWrite(direction2, !dir);


  for (int i = 0; i < p; i++) {
    digitalWrite(steps2, LOW);  
    delayMicroseconds(Velocity);
    digitalWrite(steps2, HIGH);  
    delayMicroseconds(Velocity);

    for (int j = 0; j < p2; j++) {
      digitalWrite(steps1, LOW);
      delayMicroseconds(Velocity);
      digitalWrite(steps1, HIGH);
      delayMicroseconds(Velocity);
    }

  }
}
```

![] (https://github.com/croman07/ARDUINO-PROJECT/blob/master/Waves.jpeg)