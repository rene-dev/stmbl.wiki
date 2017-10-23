STMBL supports Mesa Smartserial to communicate with LinuxCNC. http://linuxcnc.org/docs/html/man/man9/sserial.9.html

https://www.youtube.com/watch?v=5CKMrOy0ZXk

# Version 3 #
Version 3 can connect via rj45 to our db25 bob: https://github.com/rene-dev/stmbl/tree/master/hw/kicad/bob/db25_bob

It plugs into any DB25 mesa card, and provides full isolation.

Supported are 5i25, 6i25, 7i92, 7i80DB, 7i76E.

To use stmbl with 7I74 or 7I44 you need to make a custom cable.

| Mesa               | STMBL              |
|--------------------|--------------------|
|  1 Orange stripe   | 2 Orange           |
| 2 Orange           | 1 Orange stripe    |
| 3 Green stripe     | 5 Blue stripe      |
| 6 Green            | 4 Blue             |

# Version 4 #
The same applys for version 4. additionally, version 4 can also plug directly into a 7I74 or 7I44.

# STMBL config
via servoterm, set

    conf0.cmd_type = 12

to make use of the smart serial link.

# Example: HAL config for Position mode with Position feedback ##

First, install lin2rev: https://github.com/rene-dev/stmbl/blob/newstuff-v4/hw/kicad/bob/firmware/lin2rev.comp

This is an example for one axis, Mesa 5i25 and one stmbl board, added to a .hal file in a machine config:

    # At the beginning of your STMBL config, load sserial:
    link sserial

    # set the scale
    linrev0.scale = 5

    # This is an example for position mode, position feedback for the x-axis:
    net xposcmd joint.0.motor-pos-cmd  => hm2_Issy.0.stbl.0.3.pos_cmd
    net xvelcmd joint.0.vel-cmd        => hm2_Issy.0.stbl.0.3.vel_cmd
    net xposfb  joint.0.motor-pos-fb  <=  hm2_Issy.0.stbl.0.3.pos_fb
    net xenable joint.0.amp-enable-out => hm2_Issy.0.stbl.0.3.enable
    net xfault  joint.0.amp-fault-in  <=  hm2_Issy.0.stbl.0.3.fault
    net xindex  joint.0.index-enable  <=> hm2_Issy.0.stbl.0.3.index_enable

# Example: Full Machine Config with STMBL boards, Mesa 7i80, Mesa 7i77, Analog Outputs, Encoder Inputs

See <https://github.com/aShure/cnc-configs/tree/master/justinbieber>