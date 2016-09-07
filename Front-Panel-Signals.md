#Front Panel Test Pins
![Front Panel Pins](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/front-panel-test-pins.png)

#TrigConfig0
Bit 15 of TrigConfig0 controls output of signals to the front panel of the 
module. 
![TrigConfig 0 Bit 15](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigcfg0-bit15.png)

#TrigConfig3
Bit 31 of TrigConfig3 controls the signals output to the front panel of the 
module. 
![TrigConfig3 Bit 31](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigcfg3.png)
##Definitions of Signals
###Bit Set to 0
* **FTRIG_DELAY -** The delayed local fast trigger for channel 0
* **FTRIG_VAL -** Validated, delayed local fast trigger of channel 0
* **GLBETRIG_CE -** Stretched external global validation trigger of channel 0
* **CHANETRIG_CE -** Stretched channel validation trigger (i.e. parwise 
                     coincidence trigger) of channel 0 
* **VANDLE_PWA[0] -** The VANDLE pairwise coincidence for channel 0/1
* **GLOBAL_TRIG -** The global validation trigger

###Bit Set to 1
* **FT[0] -** Fast trigger for channel 0
* **FT[1] -** Fast trigger for channel 1
* **FT[2] -** Fast trigger for channel 2
* **VANDLE_PWA_OR -** - Crate level OR of VANDLE pairwise coincidence triggers
* **BETA_PWA_TRIG_OR -** - OR of Beta pairwise coincidence triggers
* **BETA_VALIDATION_TRIG -** - Validation trigger of all Beta triggers

#Sample Output from Front Panel
##Simple Setup
It shows a sample timing diagram of an event validated by validation 
triggers, including both the global validation trigger and channel 
coincidence trigger. This event’s local fast trigger (signal #2) was 
validated by the presence of both validation triggers (signal #4 and signal 
D0), as shown by the signal #3, i.e. the validated local fast trigger. Signal
D1 shows the VANDLE pairwise coincidence trigger, whereas signal D2 shows the 
global validation trigger.
**Note:** Signal #3 is only present when a data run is in progress.

![Simple Pulser Setup](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/sample-timing.png)

##VANDLE Setup
![VANDLE Setup](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/sample-timing-vandle.png)
