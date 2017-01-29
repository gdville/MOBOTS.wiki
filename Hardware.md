The current approach is using a modified [Dobot Magician](http://www.dobot.cc). Extension of joints and alternative mounting configuration (inverted gantry and 90 degree bulkhead mounting) are also being explored.


#Dobot
The Dobot Magician is similar to the Dobot V1. Both are a 3 axis 4DOF arm configured as follows (R values in cm are approximate):

![Axis Labeling](https://github.com/gdville/MOBOTS/blob/master/documentation/DoBotKinematics.png)


#Hardware -Electrical
Dobot never made their system open source, so modifications are nearly impossible to the stock firmware and electronics.  Following other projects to make the Dobot system usable, the Dobot approach must upgrade to an Arduino MEGA 2560 with a RAMPS 1.4 driver board.

Here is a picture of the RAMPS board wired up to the Dobot outputs.

![ramps wiring](https://github.com/gdville/MOBOTS/blob/master/documentation/ramps-wiring.jpg)

To wire up the arm start by putting 3 jumpers across all 3 microstepping switches beneath each controller - this will set controllers to 16 times microstepping.

Then put the A4988 stepper drivers into the slots shown in the image and connect the stepper cables.

You'll need a 12V power supply for the RAMPS board, connected to the green connector in the image above. I used the one that came with the Dobot by chopping the jack off the end and wiring it in.

Also put a jumper across the middle and inner pins next to the servo connectors to power join the VCC to the servo VCC.

###Endstops
For some reason the people who made the Dobot decided not to implement any kind of end stop on the arm. I assume they intended to use the 2 axis angle sensors that are mounted on each segment. I couldn't find any code that would allow me to hook into these sensors so I opted for the simple route and put some physical end stops in. I'm also not sure how they intended to get over the gyroscope drift issue.

####Y and Z
![end-stops](https://github.com/gdville/MOBOTS/blob/master/documentation/end-stop-block.jpg)

The switch mounting block can be 3D printed from the stl file in dobot/HomeSwitchBlock.stl.

####X axis
The X is mounted to the bottom plate and uses a small roller wheel micro switch. The mount can be 3D printed from dobot/ArmXEndStop.stl

![end-stops](https://github.com/gdville/MOBOTS/blob/master/documentation/x-end-stop.jpg)

This mounting reduces the range of the X axis to about 250&deg; but it's worth it for a usable X end stop.