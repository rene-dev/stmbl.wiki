1. Enable autophasing "conf0.autophase = 1"
2. Set phasing current "conf0.phase_cur = 2" (about the rated motor current in A)
3. Set the phasing time "conf0.phase_time = 1" (in s)
4. For absolute feedback systems (resolvers, ...) you can save the feedback offset after the first time
4.1. Get the found offset "cauto0.moffset" (in rad)
4.2. Set the offset "conf0.fb_offset = xyz" (in rad)
4.3. Disable autophasing "conf0.autophase = 0"
5. Save the config "save"