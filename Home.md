# ROS-Copter Wiki

Here is where I'll put some information about using this firmware.

## This firmware is still in development!!!

I can't promise really anything about this firmware.  I have used it and can get it working on my setup, but I don't have the resources to test it on anyone else's setup.  I'm willing to help if you'll send me a PM.

## Known Bugs

When the firmware is initially flashed, the receiver often wigs out and won't register anything.  The primary symptom is that AUX channels 1-4 won't register at all.  My solution is first to reboot the board, (by going to the CLI, then going back to the receiver tab in the configurator).  At this point the AUX channels should register.  If you then run the ROS node, then RC will be read properly.  After running the ROS node at least once, then the RC will be visible in the cleanflight configurator.

I'm sorry about this bug, I haven't had time to track down the issue so far,  As soon as I have a solution I'll fix it.

## Firmware.

I have linked the compiled firmware for the current state of the code here (as of 1/28/2015)


