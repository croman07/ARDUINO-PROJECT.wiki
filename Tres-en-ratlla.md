```arduino 

// Function to create a "tres en ratlla":

void tresenratlla (int turn, int p, int temps, boolean dir){
// We define "turn" to turn degrees left or right: true = right & false = left
// We define "p" as long as we want it to be the straight line 
// We define "temps" as time waiting for the car to perform an action behind another
// We define "dir" to turn 90 degrees left or right: true = right & false = lef
  straight(p*3,dir); //front 1 (A - B)
  delay (temps);

  rotation(turn,!dir);  //rotationB
  delay(temps);

  straight(p*3,dir); //front 2 (B - C)
  delay (temps);

  rotation(turn,!dir);  //rotationC
  delay(temps);

  straight(p*3,dir); //front 3 (C - D)
  delay (temps);

  rotation(turn,!dir);  //rotationD
  delay(temps);

  straight(p*3,dir); //front 4 (D - A)
  delay (temps);

  rotation(turn,!dir);  //rotationA
  delay(temps);

  straight(p,dir); //front 5 (A - E)
  delay (temps);

  rotation(turn,!dir);  //rotationE
  delay(temps);

  straight(p*3,dir); //front 6 (E - F)
  delay (temps);

  rotation(turn,dir);  // rotationF
  delay(temps);

  straight(p,dir); //front 7 (F - G)
  delay (temps);

  rotation(turn, dir);  // rotationG
  delay(temps);

  straight(p*3,dir); //front 8 (G - H)
  delay (temps);

  rotation(turn,!dir);  //rotationH
  delay(temps);

  straight(p,dir); //front 9 (H - B2)
  delay (temps);

  rotation(turn,!dir);  //rotationB2
  delay(temps);

  straight(p,dir); //front 10 (B2 - I)
  delay (temps);

  rotation(turn,!dir);  //rotationI
  delay(temps);

  straight(p*3,dir); //front 11 (I - J)
  delay (temps);

  rotation(turn,dir);  // rotationJ
  delay(temps);

  straight(p,dir); //front 12 (J - K)
  delay (temps);

  rotation(turn,dir);  // rotationK
  delay(temps);

  straight(p*3,dir); //front 13 (K - L)
  delay (temps);

 }
```