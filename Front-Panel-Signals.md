
#TrigConfig3
Bit 31 of TrigConfig3 controls the signals that can be output to the front 
panel of the module. 
![Front Panel Pins](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigcfg3.png)
##Definitions of Signals
###Bit Set to 0
* **FTRIG_DELAY -** The delayed local fast trigger for channel 0
* **FTRIG_VAL -** The fast trigger value for channel 0
* **GLBETRIG_CE -** 
* **CHANETRIG_CE -** 
* **VANDLE_PWA[0] -** The VANDLE pairwise coincidence for VANDLE module 0
* **GLOBAL_TRIG -** The global validation trigger
###Bit Set to 1
* **FT[0] -** Fast trigger for channel 0
* **FT[1] -** Fast trigger for channel 1
* **FT[2] -** Fast trigger for channel 2
* **VANDLE_PWA_OR -** - The result of the OR of all the VANDLE pairwise 
triggers
* **BETA_PWA_TRIG_OR -** - The result of the OR of all the beta pairwise 
triggers
* **BETA_VALIDATION_TRIG -** - The validation signal used to generate the 
global validation trigger
#Front Panel Test Pins
![Front Panel Pins](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/front-panel-test-pins.png)
