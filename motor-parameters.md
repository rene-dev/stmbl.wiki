### resistance conf0.r ###
1. measure line-to-line resistance R
2. convert to phase resistance conf0.r = R/2

### inductance conf0.l ###
1. measure line-to-line inductance L
2. convert to phase inductance conf0.l = L/2

### torque constant conf0.psi ###
1. drive motor at constant speed (lathe, power drill, ...)
2. measure frequency F (Hz) and peak-to-peak, line-to-line voltage U0 (V)
3. convert to line-to-neutral voltage U1 = U0/sqrt(3)
3. convert to amplitude U2 = U1/2
3. convert to torque constant conf0.psi = U2/F/2.0/PI
