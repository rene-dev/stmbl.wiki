### testing in Servoterm ###
Once motor parameters are determined, motor can be tested in Servoterm with [sim and jog](https://github.com/rene-dev/stmbl/wiki/sim-and-jog) HAL pins.

You can also test the motor without the PID-controller, using the following commands inside Servoterm:

    hv0.d_cmd = 1
    hv0.pos = 0
    hv0.en = 1
    hv0.pos = sim0.vel

This should make the motor turn around.