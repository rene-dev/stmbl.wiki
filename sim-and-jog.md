### Drive the motor with a sine wave ###
1. Connect it `rev0.in = sim0.msin`
2. Set amplitude `sim0.amp = 1` (in rad)
3. Set frequency `sim0.freq = 0.5` (in Hz)

### Or constant velocity ###
1. Connect it `rev0.in = sim0.vel`
2. Set frequency `sim0.freq = 0.5` (in Hz)

### Jogging from Servoterm ###
1. Connect it `rev0.in = term0.jogpos`
2. Click `Jog` in the toolbar, and jog using left and right arrow keys
3. Set velocity by changing `term0.jogvel` (in rad/s)

pressing esc at any time will disable the drive. to reenable, type `net0.enable = 1`