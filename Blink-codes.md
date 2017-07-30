#### V4 LED Description ####

1. Normal Operation
 * No Error (Green LED on top illuminated. Good!)
 * Drive disabled (Yellow LED on top. Drive ready to go but disabled.)
 * Autophasing (Green and Yellow)
2. Errors
 * Soft fault, resettable (Red LED blinks according to the list below)
 * Hard fault, bad! (All LEDs on top blink.)

#### V4 Blink Code ####

The Red LED will blink according to this list:

1. Command Error
2. FB0 Error
3. FB1 Error
4. Position Error
5. Saturation Error
6. Inverter Error
7. Inverter Overtemperature Error 
8. Inverter Under/Overvoltage Error
9. Motor Overtemperature Error or Error from Driver Module (HV side)

#### Legacy Blink codes ####
1. Overvoltage
2. Overtemperature
3. Position Error
4. Overcurrent
5. Saturation Error
6. Feedback Error