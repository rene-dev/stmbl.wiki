### conf Pins ###
#### Motor ####
[Here is a quick tutorial to measure AC servo parameters](https://github.com/rene-dev/stmbl/wiki/motor-parameters)

* conf0.r phase-neutral resistance (ohm)
* conf0.l phase-neutral inductance (henry)
* conf0.j inertia (kg*m^2)
* conf0.psi torque constant (Nm/A)
* conf0.polecount number of pole pairs
* conf0.max_vel max velocity (rad/s)
* conf0.max_acc max acceleration (rad/s^2)
* conf0.max_force max torque (Nm)
* conf0.max_ac_cur max AC current (A)
* conf0.max_dc_cur max DC current (A)
* conf0.mot_type 0 = ac async, 1 = DC

#### Feedback, up to v4 ####
##### conf0.fb_type #####
1 = Encoder  
2 = Resolver  
3 = sin/cos 1vpp  
8 = Mitsubishi absolute encoder  
9 = Yaskawa absolute encoder  
10 = Sick Hyperface  
11 = Sanyo Denki absolute encoder  

##### conf0.fb_offset #####
offset feedback to magnetic field (rad)

##### conf0.autophase #####
Autophasing for feedback offset. <br>
Set conf0.autophase to 1, enable drive (reset), the controller will determine the feedback offset.
* conf0.phase_time time used for autophasing
* conf0.phase_cur current used for autophasing

##### conf0.fb_rev #####
feedback reverse
##### conf0.fb_res #####
feedback resolution (1/rev)
##### conf0.sin_offset conf0.cos_offset conf0.sin_gain conf0.cos_gain#####
Offsets and gains for analog input. Only needed for sin/cos or if high precision with resolvers is required.

#### Feedback, from v4-new-hal ####

TODO

#### PID ####

In all modes:
* conf0.cur_p pid current proportional gain
* conf0.cur_i pid current integral gain
* conf0.cur_ff pid current ff0 gain

When driven in velocity mode (default)
* conf0.pos_p pid velocity proportional gain (1/s)
* conf0.acc_p pid acceleration proportional gain (1/s)
* conf0.acc_pi pid acceleration integral gain (1/s)

When driven in position mode (e.g. via serial link to LinuxCNC)
* conf0.pos_p pid position proportional gain (1/s)
* conf0.vel_p pid velocity proportional gain (1/s)
* conf0.vel_i pid velocity integral gain (1/s)
* FIXME: conf0.vel_g pid velocity
* FIXME: conf0.g pid


#### Command ####
* conf0.cmd_rev command reverse
* conf0.cmd_res command resolution (1/rev)

#### Limits ####
Exceeding a limit results in an action.
* conf0.max_dc_volt voltage limit (V)
  * disable drive
* conf0.high_dc_volt brake resistor limit (V)
  * activate brake resistor
* conf0.low_dc_volt voltage limit (V)
  * disable drive
* conf0.max_temp temperature limit (°C)
  * disable drive
* conf0.high_temp temperature limit (°C)
  * reduce max current
* conf0.fan_temp temperature limit (°C)
  * activate fan
* conf0.max_pos_error max positon error (rad)
  * disable drive
* conf0.max_sat max saturation time (s)
  * disable drive

#### Misc and Deprecated ####
* conf0.out_rev output reverse
* conf0.cmd_unit unit of command, current, velocity or position mode. not implemented.
* conf0.en_condition how the drive is enabled. not implemented.
* conf0.error_out how the drive reports errors. not implemented.
* conf0.pos_static keep position after error. not implemented, will be removed.
