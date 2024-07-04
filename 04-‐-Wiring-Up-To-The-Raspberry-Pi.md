# Preparing the Raspberry Pi

Before wiring up to the Raspberry Pi, you should first make sure it is installed with a [fresh install of Raspberry Pi OS.](https://www.raspberrypi.com/software/)

We will properly set up the Raspberry Pi software later, but for now we want to get everything wired correctly. This process is a whole lot easier if we can fix the Raspberry Pi to one area of the wooden box. It doesn't need to be fixed, but if you want things looking a bit cleaner you can get a small Raspberry Pi enclosure and glue the bottom of it to the bottom of the wooden box, and then screw the Raspberry Pi into the bottom of this case (importantly leaving the GPIO pins and other connections accessible).


# Our End Goal
Our end goal is to as neatly as possible, wire all of the buttons up to the Raspberry Pi, like this:

![](https://github.com/jackdevonshire/Button-Box/blob/main/resources/img/production/box_interior_final.jpg)

Admittedly this isn't too neat, but I don't particularly care for my own build. You can tidy it up when doing yours if you want! As a side note, don't worry about the WIFI dongle in this picture, my Raspberry Pi WIFI chip is just broken and I didn't want to buy a new one.

# GPIO Layout

At this point we have all of the buttons prepared with the correct wires coming out, we will want to wire up the GPIO pins of the Raspberry Pi. In the image above you can see I have used breadboard wires to extend the length of the wire from the buttons to actually reach the Raspberry Pi, you may need to do this as-well.

You will want to connect the buttons and ground wires to the Raspberry Pi GPIO pins as follows
![](https://github.com/jackdevonshire/Button-Box/blob/main/resources/img/design/gpio_layout.png)

Make sure before you start wiring you know which orientation the pins are in, to avoid painfully rewiring them later! Another tip (from experience) is to wire the back row of GPIO pins first (so on the diagram the right side) so that you can actually access the front set of pins instead of fighting through a growing tangly mess of wires.