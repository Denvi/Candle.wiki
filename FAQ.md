**i got the error "$H < error: Setting disabled" when I press the Home Button why?**

You probably did not configure the Homing sequence in your Arduino GRBL parameter.
Take a look at the GRBL site [Homing Cycle](https://github.com/grbl/grbl/wiki/Configuring-Grbl-v0.9#22---homing-cycle-bool)

**I got the error "G38.2Z-1F10 < error: Alarm lock" when i click on the Probe Button why?**

You probably did not configure the probe input in your Arduino GRBL parameter.

**Is it normal that the LED TX and RX Always Flash on the Arduino even if there is no command send and the program is in IDLE State?**

Yes the grblControl always issue a '?' command to inquire about feedback from the Arduino/GRBL in fact it is good news if thoses two LED Flashe

