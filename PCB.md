### Bill of material ###
Parts are about 70€

[BOM on google docs](https://docs.google.com/spreadsheets/d/1OWq0bFBBQmDOhbg0TamvKm7LvYaPHRf1l9Nc3Xb0f-A/edit?usp=sharing)

[html bom](https://github.com/rene-dev/rene-dev.github.io/raw/master/stmbl33bom.html)

[csv bom](https://github.com/rene-dev/rene-dev.github.io/raw/master/stmbl33bom.csv)

[txt bom](https://github.com/rene-dev/rene-dev.github.io/raw/master/stmbl33bom.txt)

### Board files as PDF ###

[bottom place](https://github.com/rene-dev/rene-dev.github.io/raw/master/IRAMX-drv-v3.3bot.pdf)

[board](https://github.com/rene-dev/rene-dev.github.io/raw/master/IRAMX-drv-v3.3brd.pdf)

[schematic](https://github.com/rene-dev/rene-dev.github.io/raw/master/IRAMX-drv-v3.3sch.pdf)

### Errata ###
* Do not populate R7
* Fan Tacho support broken, do not populate R38 and R51
* 5v encoders will fry the f4, voltage divider needs adjustment
* hw version 3.2: drain and source swapped on Q1 and Q3
* hw version 3.3: jp6 24v jumper setting is 5v

### Jumpers ###
#### SJ1 ####
Close for resolvers with a 1:1 transmission ratio
#### JP4 ####
Fan supply voltage, 12V or 24V
#### JP5 ####
Feedback supply voltage, 5V or 12V
#### JP6 ####
Command supply voltage, 5V or 12V
#### JP9 ####
enable feed for resolver excitation coil, connect 1-2, 3-4