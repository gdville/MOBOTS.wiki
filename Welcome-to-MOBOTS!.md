



# Running/Development
*To run this project you'll need visual studio. Set the start up project to "ConsoleArmControl". That is the main entry point at this stage.
Currently set up with

![app](documentation/screenshot.png)

*When adding to the project where possible develop with TDD.

## Forward kinematics
The forward kinematics uses a series of Denavit-Hartenberg matrices with parameters specified by the arm being controlled. For now this is the Dobot arm parameters but could be any arm.

## Inverse kinematics
The inverse kinematics uses a hill climbing algorithm to identify the correct set of joint variables, with a randomized restart when a local maxima is reached. 
