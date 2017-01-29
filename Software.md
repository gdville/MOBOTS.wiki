#Host software
Only Repetier has been tested (with both Cura and Slic3r). 

#Firmware 
This implementation uses G-Code as the arm control protocol and assumes that the arm is set up for one degree per mm. Any 3D printer firmware should work, but only Repetier has been tested.

## Forward kinematics
The forward kinematics uses a series of Denavit-Hartenberg matrices with parameters specified by the arm being controlled. For now this is the Dobot arm parameters but could be any arm.

## Inverse kinematics
The inverse kinematics uses a hill climbing algorithm to identify the correct set of joint variables, with a randomized restart when a local maxima is reached. 
