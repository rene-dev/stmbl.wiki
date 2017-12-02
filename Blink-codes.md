#### LED Description ####

1. Normal Operation
 * No Error (Green LED on top illuminated. Good!)
 * Drive disabled (Yellow LED on top. Drive ready to go but disabled.)
 * Autophasing (Green and Yellow)
2. Errors
 * Soft fault, resettable (Red LED blinks according to the list below)
 * Hard fault, bad! (All LEDs on top blink.)

#### Blink Code ####

The Red LED will blink according to this list:

1. Command error
2. Feedback error
3. Commutation feedback error
4.  Joint feedback error
5.  Position error
6.  Saturation error
7.  HV CRC error
8.  HV timeout error
9.  Overtemperature error
10. High/Low voltage error
11. HV fault
12.  Motor overtemperature
