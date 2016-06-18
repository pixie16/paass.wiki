#Introduction
Here we will document errors and (hopefully) solutions for error messages seen in the Pixie16msg.txt. boot or poll2 automatically generate this file during their normal operation. List of errors:

1. [[Could not open PXI system initialization file | Pixie16msg-Errors#Could not open PXI system initialization file]]
2. [[Failed to open DSPParFile | Pixie16msg-Errors#failed to open DSPParFile]]
3. [[Failed to open SPFPGAConfigFile | Pixie16msg-Errors#failed to open SPFPGAConfigFile]]

#Could not open PXI system initialization file

    *ERROR* (Pixie_InitSystem): Could not open PXI system initialization file /opt/xia/currenta/test/pxisys.ini for reading
    *ERROR* (Pixie16InitSystem): failed to initialize system, retval=-2

###Cause
Most commonly caused by the PixieBaseDir or CrateConfig being incorrectly defined in pixie.cfg.
###Solution
Correct the path to the proper pxisys.ini file.

#Failed to open DSPParFile

    *ERROR* (Pixie16BootModule): failed to open DSPParFile

###Cause
Most commonly caused by the DspWorkingSetFile parameter in pixie.cfg not pointing to an existing setfile. 
###Solution
Set the path to an existing setfile

#failed to open SPFPGAConfigFile

    *ERROR* (Pixie16BootModule): failed to open SPFPGAConfigFile /opt/xia/current/firmware/fippixie16_revfgeneral_12b250m_r31437.bina

###Cause
SpFpgaFile in pixie.cfg is invalid. 
###Solution
Point the variable to a valid fippixie16 file. **Note:** The value of PixieBaseDir is automatically prepended to this path. 
