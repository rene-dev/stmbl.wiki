STMBL supports Mesa Smartserial to communicate with linuxcnc. http://linuxcnc.org/docs/html/man/man9/sserial.9.html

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
# Example LinuxCNC HAL config for Position mode with Position feedback ##
install lin2rev: https://github.com/rene-dev/stmbl/blob/newstuff-v4/hw/kicad/bob/firmware/lin2rev.comp

    setp lin2rev.0.scale 5
    net xenable axis.0.amp-enable-out => hm2_5i25.0.stbl.0.0.enable-00
    net xfault hm2_5i25.0.stbl.0.0.fault-00 => axis.0.amp-fault-in
    net xposcmd axis.0.motor-pos-cmd => lin2rev.0.cmd-in
    net xmposcmd lin2rev.0.cmd-out => hm2_5i25.0.stbl.0.0.pos_cmd
    net xposfb hm2_5i25.0.stbl.0.0.pos_fb => lin2rev.0.fb-in
    net xmposfb lin2rev.0.fb-out => axis.0.motor-pos-fb

# STMBL config
conf0.cmd_type = 12