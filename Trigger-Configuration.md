#Introduction
This page will outline information that is obtained with the 
`VANDLE_Pixie16_System_SetupGuide_1.3.pdf`. This document was produced at 
XIA, LLC. by Hui Tan. All of the figures on this page come from the 
aforementioned document. 

Nearly all credit for information on this page should go to Hui. 

#Terminology
* System Director Module - The module 0 in Crate 1, Slot 2.
* TrigConfigX - DSP parameters that control the specific setup of the 
triggering logic. 

#Detector Connection Restrictions
1. Always connect VANDLE modules to consecutive Pixie-16 channels, e.g. 0/1, 
2/3, etc
2. Always connect beta/valid/neutron detectors to the System Director Module
3. When pairwise coincidence is needed for the beta detectors, the signals 
should be connected to consecutive Pixie-16 channels, e.g. 0/1, 2/3, etc.

![Allowed-Types-In-Modules](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/dettype-by-module.png)
**Note:** Valid detector types are only allowed in Module 0.

#Logic Signal Generation
Each module first makes its local VANDLE pairwise coincidence triggers (maximum 
8 pairwise coincidence triggers if all of its 16 channels are connected to 
VANDLE detectors). It then makes an OR of all of those local VANDLE pairwise 
coincidence triggers. To output such VANDLE OR trigger to the backplane so 
that the crate Master module can see such information, set bits 16 to 28 of 
user module parameter TrigConfig3 (DSP parameter TrigConfig[3]) accordingly. 
NOTE: Each module should set one and ONLY one bit of bits 16 to 28 of 
TrigConfig3 to 1, i.e. only select one backplane line to output its OR of 8 
VANDLE pairwise coincidence triggers.

After collecting such VANDLE OR triggers from all modules in the crate, the 
crate Master module then makes an OR of all of those VANDLE OR triggers. We 
call such OR trigger as the crate level VANDLE_PWA_OR trigger (i.e. VANDLE 
pairwise AND OR). In a multi-crate system, such VANDLE_PWA_OR trigger is sent
from the slave crates to the master crate through the trigger cards, and the
System Director Module in the master crate makes a global OR of all the 
VANDLE_PWA_OR triggers. In the System Director Module to which the beta 
detectors are connected, the following triggers are also made:
1) OR of Beta pairwise coincidence triggers (BETA_PWA_TRIG_OR)
2) OR of Beta (timing detectors) single triggers
3) OR of Valid single triggers
4) AND of (OR of Beta single triggers) and (OR of Valid single triggers)
5) OR of Neutron detector single triggers

Based on the selection of the source for the beta validation trigger 
(BETA_VALIDATION_TRIG) by the user, the System Director Module generates the 
global validation trigger (GLOBAL_TRIG) by first making an OR of the 
VANDLE_PWA_OR triggers and the OR of Neutron detector single triggers, and 
then making an AND of such ORed trigger with the beta validation trigger, and
outputs such global trigger to all the modules in the system so that they 
can use it to validate its local data acquisition. 
 
The setup of trigger parameters TrigConfig[2] and TrigConfig[3] largely 
depends on how the VANDLE and beta detectors are connected to the Pixie-16 
modules. However, for bits [28:16] of TrigConfig[3] we must set only one bit 
to 1 while keeping all other bits at 0 for modules in either a single crate 
system or multi-crate system.

##Signal Generation on the FPGA
![Signal generation on the FPGA](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/RevF-250m_FiPPI_SignalFlow_with_parameters_annotation.jpg)

##Logic Diagrams
It should be noted that for each of the configurations listed below one can 
omit the Single Channel Fast Trigger if none are present in the system. In 
these cases, this part of the logic diagram can be removed and only VANDLE 
contributes to the VANDLE_PWA_OR.

###Type A
This type is an OR of beta detectors that are in coincidence with a VANDLE 
module OR a single ended neutron detector (e.g. 6Li Glass). This triggering 
mode was used at the ORNL 2016 VANDLE experiment. 
![LogicTypeA](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigger-type-a.png)

###Type B
This trigger type uses an OR of single ended betas in coincidence with an OR of 
Valid triggers that are in coincidence an OR of VANDLE modules and an OR of 
neutron detector triggers. This setup was used for the VANDLE-MONA-LISA 
experiment e11027 at the NSCL.
![LogicTypeB](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigger-type-b.png)

#Trigger Configurations
Gamma-ray detectors do not contribute to the global validation trigger. To 
tell the system what type of detector is connected to the module you will 
need to set the appropriate bits of TrigConfig1, TrigConfig2 and TrigConfig3.
The user sets these DSP parameters on a per module basis. 

Other bits of these parameters are used to control the output of VANDLE and 
Beta triggers to the backplane, select test signal output, or choose beta 
validation trigger source. 

##Designating Detector Types
The following chart demonstrates how to set the bits of TrigConfig1,2,3 
appropriately for the desired detector type. Remember that the remaining bits
 of these configurations are either reserved, or used for other purposes.
![Detector type by trigger configuration](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/dettype-by-trigcfg.png)

##TrigConfig3
The bits [30:29] of TrigConfig3 control the trigger logic. For example, to 
enable Type B logic you should set bit 29 to 1 and bit 30 to 0. It should be 
noted that options 00 and 11 are identical, and 00 is suggested for 
simplicity's sake. 
 
Bit 31 controls what signals can be read out of the front panel of the module
. You may read more about this in a [dedicated section](front-panel-output).

![Trig Config 3](https://github.com/pixie16/paass/wiki/pics/vandle-setup/1.3/trigcfg3.png)

