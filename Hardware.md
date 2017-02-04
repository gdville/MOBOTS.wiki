The current approach is using a modified [Dobot Magician](http://www.dobot.cc). Extension of joints and alternative mounting configuration (inverted gantry and 90 degree bulkhead mounting) are also being explored, but are not currently implemented. Current implementation requires the upgrade of the control electronics, sensors, and some of the structure.

##Dobot
The Dobot Magician is similar to the Dobot V1. Both are a 3 axis 4DOF arm configured as follows (R values in cm are approximate):

![Axis Labeling](https://github.com/gdville/MOBOTS/blob/master/documentation/DoBotKinematics.png)

To access the electronics, remove the footpads from the bottom of the Magician and unscrew the four outer screws. The base plate is tightly wedged and/or glued at the edges. The adhesion can be broken by inserting a blade between the white plastic housing and the anodized aluminum base plate.
![Baseplate Removal](https://github.com/gdville/MOBOTS/blob/master/dobot/IMAG0002.jpg)

Once open, the other (inside) 4 screws can be unfastened to remove the Dobot controller board and make room for the Arduino hardware.
![Baseplate Removal](https://github.com/gdville/MOBOTS/blob/master/dobot/IMAG0003.jpg)


###Controller
Dobot never made their system open source, so modifications are nearly impossible with the stock firmware and electronics.  Following other projects to make the Dobot system usable, the MOBOTS approach also upgrades to an Arduino MEGA 2560 with a RAMPS 1.4 driver board.

After unconnecting the wiring from the Dobot board, connect up the the RAMPS board as shown .

![ramps wiring](https://github.com/gdville/MOBOTS/blob/master/documentation/ramps-wiring.jpg)

To wire up the arm start by putting 3 jumpers across all 3 microstepping switches beneath each controller - this will set controllers to 16 times microstepping.

Then put the A4988 stepper drivers into the slots shown in the image and connect the stepper cables.

You'll need a 12V power supply for the RAMPS board, connected to the green connector in the image above. You can take the one that came with the Dobot by chopping the jack off the end and wiring it in.

Also put a jumper across the middle and inner pins next to the servo connectors to power join the VCC to the servo VCC.

###Endstops
Dobot comes stock with some kind of angle sensors (unclear whether they are the same between V1 and Magician). For the sake of near term compatibility to standard 3D printing, we've decided to use end stops to define positioning. For better precision and flexibility _optical_ endstops are being implemented on MOBOTS. 

Future plans are to use fiducials for positioning, but this is not yet implemented.

####J2 (Y on RAMPS) and J3 (Z on RAMPS)


####J1 (X on RAMPS)


