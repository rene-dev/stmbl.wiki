STMBL supports Mesa Smartserial to communicate with linuxcnc. http://linuxcnc.org/docs/html/man/man9/sserial.9.html



## Example config for Mesa Smart Serial & STMBL: ##

    setp lin2rev.0.scale 5
    net xenable axis.0.amp-enable-out => hm2_5i25.0.stbl.0.0.enable-00
    net xfault hm2_5i25.0.stbl.0.0.fault-00 => axis.0.amp-fault-in
    net xposcmd axis.0.motor-pos-cmd => lin2rev.0.cmd-in
    net xmposcmd lin2rev.0.cmd-out => hm2_5i25.0.stbl.0.0.pos_cmd
    net xposfb hm2_5i25.0.stbl.0.0.pos_fb => lin2rev.0.fb-in
    net xmposfb lin2rev.0.fb-out => axis.0.motor-pos-fb
