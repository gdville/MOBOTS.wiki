#Host software
Only Repetier has been tested (with both Cura and Slic3r). 

#Firmware 
This implementation uses G-Code as the arm control protocol and assumes that the arm is set up for one degree per mm. Any 3D printer firmware should work, but only Repetier has been tested.

##Configuring the Repetier firmware
- Download the [Arduino](https://www.arduino.cc/) IDE if you don't already have it.
- Download the latest version of the [repetier firmware](http://www.repetier.com/documentation/repetier-firmware/).
- Open Repetier/Repetier.ino in Arduino
- Open configuration.h and overwrite it with the contents of dobot/Configuration.h
- Compile and program the arduino mega
- Open Repetier host and confirm that all the arm functions are working. Servos can be adjusted using [M340](http://reprap.org/wiki/Gcode#M340:_Control_the_servos)

## Forward kinematics
The forward kinematics uses a series of Denavit-Hartenberg matrices with parameters specified by the arm being controlled. For now this is the Dobot arm parameters but could be any arm. The parameter values are located in [DobotDhKinematicChain.cs](https://github.com/gdville/MOBOTS/blob/master/ArmControl/Kinematics/Dobot/DobotDhKinematicChain.cs).

## Inverse kinematics
The inverse kinematics uses a hill climbing algorithm to identify the correct set of joint variables, with a randomized restart when a local maxima is reached. 
