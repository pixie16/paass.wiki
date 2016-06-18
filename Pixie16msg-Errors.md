#Introduction
Here we will document errors and (hopefully) solutions for error messages seen in the Pixie16msg.txt. boot or poll2 automatically generate this file during their normal operation. List of errors:

* [[Could not open PXI system initialization file | Pixie16msg-Errors#could-not-open-pxi-system-initialization-file]]
* [[Failed to open DSPParFile | Pixie16msg-Errors#failed to open DSPParFile]]
* [[Failed to open SPFPGAConfigFile | Pixie16msg-Errors#Failed to open SPFPGAConfigFile]]
* [[Failed to open ComFPGAConfigFile | Pixie16msg-Errors#Failed to open ComFPGAConfigFile ]]
* [[Failed to open DSPCodeFile | Pixie16msg-Errors#Failed to open DSPCodeFile ]]
* [[DSP var file cannot be opened | Pixie16msg-Errors#DSP var file cannot be opened ]]
* [[Cannot Find PLX Devices | Pixie16msg-Errors#Cannot Find PLX Devices ]]
* [[ | Pixie16msg-Errors# ]]
* [[ | Pixie16msg-Errors# ]]

#Could not open PXI system initialization file

    *ERROR* (Pixie_InitSystem): Could not open PXI system initialization file /opt/xia/currenta/test/pxisys.ini for reading
    *ERROR* (Pixie16InitSystem): failed to initialize system, retval=-2

###Cause
Most commonly caused by the PixieBaseDir or CrateConfig being incorrectly defined in pixie.cfg.
###Solution
Correct the path to the proper pxisys.ini file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 

#Failed to open DSPParFile

    *ERROR* (Pixie16BootModule): failed to open DSPParFile

###Cause
Most commonly caused by the DspWorkingSetFile parameter in pixie.cfg not pointing to an existing setfile. 
###Solution
Set the path to an existing setfile

#Failed to open SPFPGAConfigFile

    *ERROR* (Pixie16BootModule): failed to open SPFPGAConfigFile

###Cause
SpFpgaFile in pixie.cfg is invalid. 
###Solution
Point the variable to a valid fippixie16 file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 

#Failed to open ComFPGAConfigFile

    *ERROR* (Pixie16BootModule): failed to open ComFPGAConfigFile 
###Cause
ComFpgaFile in pixie.cfg is invalid. 
###Solution
Point the variable to a valid syspixie16 file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 

#Failed to open DSPCodeFile

    *ERROR* (Pixie16BootModule): failed to open DSPCodeFile

###Cause
DspConfFile in pixie.cfg is invalid. 
###Solution
Point the variable to a valid ldr file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 

#DSP var file cannot be opened

    *ERROR* (Pixie_Init_DSPVarAddress): DSP .var file can't be opened
    *ERROR* (Pixie16BootModule): can't initialize DSP variable indices for module 0

###Cause
DspVarFile in pixie.cfg is invalid. 
###Solution
Point the variable to a valid var file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 

#Cannot Find PLX Devices 
    
    *ERROR* (Pixie_InitSystem): Can't find any PLX devices, PlxPci_DeviceFind rc=516
    *ERROR* (Pixie16InitSystem): failed to initialize system, retval=-3

###Cause 
The PLX driver was not loaded properly. You should refer to the [[PLX]] page for more information. 
###Solution
Load the appropriate PLX driver.