**Stepper motor**

A Stepper motor is a motor that divides the full rotation in different steps, so it lets you decide the angle of rotation you want it to turn. It can rotate 15º, 30º, 45º… depending on the magnets that are aligned, because it works with an electromagnetic system. 
Stepper motors require an external control circuit or micro controller as an Arduino to energise each electromagnet and make the motor turn. 



**DC motor**

The DC Motors are continuous rotation motors. When you supply power to the motor, it starts spinning until the power is removed. The speed can be controlled by a PWM.



**Servo**

A Servo Motor is a motor which its position can be controlled more precisely than a DC motor. The rotation is defined in angles and it is limited to 180º.



**Summary**

To sum up, the DC Motors are fast and continuous rotation motors, used for anything that needs to spin at a high RPM; the Servo Motors are fast and have an accurate rotation within a limited angle; and a Stepper Motor is slow, it has a precise rotation and an easy set up and control.

So, for our printer, we need a Stepper motor because we want to control the movement precisely and it has to move slowly to print accurately.

**Referents**

[Motors] (https://github.com/pratipo/physical_comp/wiki/motors)