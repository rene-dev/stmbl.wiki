This is the old wx based servoterm. Currently we suggest using the browser based servoterm. https://github.com/STMBL/Servoterm-app
####Building Servoterm
##### Requirements
* cmake >= 2.8
* gcc >= 4.8 or clang
* wxwidgets >= 3.0
* libserialport http://sigrok.org/wiki/Libserialport

If you don't know how to get these on Ubuntu/Debian see continuous integration config: https://github.com/rene-dev/stmbl/blob/master/.travis.yml

###### OSX
* install Xcode
* install home-brew http://brew.sh
* brew install cmake wxwidgets pkg-config
* brew tap rene-dev/sigrok
* brew install --HEAD libserialport


##### Compiling

    cd term/
    mkdir build/
    cd build/
    cmake ../
    make


####Using Servoterm
##### Testing HAL
HAL can be tested without any hardware connected to the STM32F4discovery.
* Flash STM32F4discovery(STlink and USB OTG must be connected)
* Launch Servoterm, Click refresh, and connecto to STM32 Virtual ComPort

entering 'list' prints a list of hal pins.
The current default config is for a 4 pole AC permanent magnet motor with resolver feedback, using an encoder for command.

> net0.fb <= res0.pos = 0.000000

net0.fb is driven by res0.pos, and its current value is 0. Pins can be connected to other pins, or fixed values.

This example connects the sine wave generator to wave view 0.
Offset and gain can be controlled with the sliders below Channel 1(black).
```
term0.wave0 = sim0.sin
sim0.amp = 10
sim0.freq = 5
```
To disconnect a pin, connect it to itself
```
term0.wave0 = term0.wave0
```
