**Control panel**

![](https://github.com/Denvi/grblControl/blob/master/wiki/images/Control.png)

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/search_for_home2.png" height="20">
<b>Home button</b>

Starts the [homing cycle](https://github.com/gnea/grbl/wiki/Set-up-the-Homing-Cycle) procedure with "[$H](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#h---run-homing-cycle)" command

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/search_for_z.png" height="20">
<b>Z-probe</b>

Starts the zero Z-axis search procedure using the command specified in the settings ("Z-probe commands" box).

Example command:
~~~
G91G21; G38.2Z-30F100; G0Z1; G38.2Z-1F10
~~~ 

Z-probe should be connected at GRBL control board at pin [A5](https://github.com/gnea/grbl/wiki/Connecting-Grbl#grbls-pins) and GND. For probes that engage contact when tool touches probe make sure to set [$6=0](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#6----probe-pin-invert-boolean).

When tool touches top of Z-probe and stops, it is not located at zero height. Zero height is at bottom of Z-probe. To set coordinate system for new Z0 you have to set coordinate offset for probe thickness. 

This means expanding Z-probe command with G92Zn where 'n' is thickness of your Z-probe. For example if your probe is 5 mm thick "Z-probe commands" box should contain:

~~~
G91G21; G38.2Z-30F100; G0Z1; G38.2Z-1F10; G92Z5
~~~ 

Now after zeroing Z-axis you may type in command G90 G0 Z0 and tool would move right at the top surface of material (remove Z-probe before doing that to avoid damage).

For more info about G-Code commands, see [LinuxCNC G-Code Reference](http://linuxcnc.org/docs/html/gcode.html).

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/axis_zero.png" height="20">
<b>Zero XY</b>

Zeroes the "X" and "Y" coordinates in the local coordinate system by sending "G92X0Y0".

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/zero_z.png" height="20">
<b>Zero Z</b>

Zeroes the "Z" coordinate in the local coordinate system by sending "G92Z0".

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/axis_return.png" height="20">
<b>Restore XYZ (Restore origin)</b>

Restores local system coordinates with "G92" command. May also move the tool based on the settings ("[ ] "Restore origin" moves tool in: Plane|Space").

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/safe_z.png" height="20">
<b>Safe Z</b>

Moves tool by "Z"-axis to safe position. Position coordinate can be specified in the "Safe Z" setting.

Position must be specified in ___machine___ coordinates.

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/restart.png" height="20">
<b>Reset</b>

Resets CNC with "[CTRL+X](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#ascii-realtime-command-descriptions)" command.

<img src="https://github.com/Denvi/grblControl/blob/master/src/images/unlock.png" height="20">
<b>Unlock</b>

Unlocks CNC with "[$X](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#x---kill-alarm-lock)" command.