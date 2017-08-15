1. Build a [PCB](https://github.com/rene-dev/stmbl/wiki/PCB), populate all the parts, connect 24V to both the high voltage and low voltage sides as a first test.
2. The bare micro controllers need a firmware. [Flash it](https://github.com/rene-dev/stmbl/wiki/Development).
3. Build a suitable [cable](https://github.com/rene-dev/stmbl/wiki/Pinouts) for your servo motor and your command input.
4. Set the [feedback](https://github.com/rene-dev/stmbl/wiki/fb) parameters according to your feedback system attached to the servo motor.
5. Input the [motor parameters](https://github.com/rene-dev/stmbl/wiki/motor-parameters). You may have to take some measurements.
6. Set motor [limits](https://github.com/rene-dev/stmbl/wiki/conf#motor)
7. If you have an encoder attached and no other commutation input, enable [autophasing](https://github.com/rene-dev/stmbl/wiki/autophase)
8. [Test your motor](https://github.com/rene-dev/stmbl/wiki/sim)
9. Set the [command](https://github.com/rene-dev/stmbl/wiki/cmd) input up.
10. [In case of errors](https://github.com/rene-dev/stmbl/wiki/troubleshoot)