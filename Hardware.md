The current approach is using a modified [Dobot Magician](http://www.dobot.cc). Extension of joints and alternative mounting configuration (inverted gantry and 90 degree bulkhead mounting) are also being explored, but are not currently implemented. Current implementation requires the upgrade of the control electronics, sensors, and some of the structure.

#Dobot
The Dobot Magician is similar to the Dobot V1. Both are a 3 axis 4DOF arm configured as follows (R values in cm are approximate):

![Axis Labeling](https://github.com/gdville/MOBOTS/blob/master/documentation/DoBotKinematics.png)


#Hardware -Electrical
Dobot never made their system open source, so modifications are nearly impossible with the stock firmware and electronics.  Following other projects to make the Dobot system usable, the MOBOTS approach also upgrades to an Arduino MEGA 2560 with a RAMPS 1.4 driver board.

Here is a picture of the RAMPS board wired up to the Dobot outputs.

![ramps wiring](https://github.com/gdville/MOBOTS/blob/master/documentation/ramps-wiring.jpg)

To wire up the arm start by putting 3 jumpers across all 3 microstepping switches beneath each controller - this will set controllers to 16 times microstepping.

Then put the A4988 stepper drivers into the slots shown in the image and connect the stepper cables.

You'll need a 12V power supply for the RAMPS board, connected to the green connector in the image above. You can take the one that came with the Dobot by chopping the jack off the end and wiring it in.

Also put a jumper across the middle and inner pins next to the servo connectors to power join the VCC to the servo VCC.

###Endstops
Dobot comes stock with some kind of angle sensors (unclear whether they are the same between V1 and Magician). In the spirit most other 3D printers, we've decided to use end stops for the time being to define positioning. For better precision and flexibility optical endstops are being implemented on MOBOTS. 

####J2 (Y on Arduino) and J3 (Z on Arduino)


####J1 (X on Arduino)

![end-stops](https://github.com/gdville/MOBOTS/blob/master/documentation/x-end-stop.jpg)
