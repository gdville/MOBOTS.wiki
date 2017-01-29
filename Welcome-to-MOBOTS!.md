#Mars or Bust- Off the Shelf (robotic arm design and control for 3D Printing) 
This project originated to develop a 3D printing robotic arm for [NASA's 3D-Printed Habitat Challenge] (http://bradley.edu/challenge/). Baseline hardware utilizes the DoBot Magician. The software is forked from the [Paul Morris Hill's Armour code](https://github.com/paulmorrishill/armour), designed to be a replacement for the software provided with the Dobot robotic arm.

[Firmware]
This implementation uses G-Code as the arm control protocol and assumes that the arm is set up for one degree per mm.
Repetier firmware works pretty well, but any 3D printer firmware *should* work (but is not tested).

[Host software]
Use [Repetier Host](http://www.repetier.com/download-now/).



##Configuring the repetier firmware
- Download the [Arduino](https://www.arduino.cc/) IDE if you don't already have it.
- Download the latest version of the [repetier firmware](http://www.repetier.com/documentation/repetier-firmware/).
- Open Repetier/Repetier.ino in Arduino
- Open configuration.h and overwrite it with the contents of dobot/Configuration.h
- Compile and program the arduino mega
- Open Repetier host and confirm that all the arm functions are working. Servos can be adjusted using [M340](http://reprap.org/wiki/Gcode#M340:_Control_the_servos)

# Running/Development
*To run this project you'll need visual studio. Set the start up project to "ConsoleArmControl". That is the main entry point at this stage.
Currently set up with

![app](documentation/screenshot.png)

*When adding to the project where possible develop with TDD.

## Forward kinematics
The forward kinematics uses a series of Denavit-Hartenberg matrices with parameters specified by the arm being controlled. For now this is the Dobot arm parameters but could be any arm.

## Inverse kinematics
The inverse kinematics uses a hill climbing algorithm to identify the correct set of joint variables, with a randomized restart when a local maxima is reached. 
