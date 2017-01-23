#General Information
The Pixie Firmware files consists of four files:
* firmware/fippixie16...bin
* firmware/syspixie16...bin
* dsp/Pixie16DSP...var
* sdp/Pixie16DSP...ldr

These files are specific to a certain type of module (ADC resolution and clock speed). In addition, there are multiple types of triggering schemes. There is a general firmware as well as additional specialized firmware to do specific tasks, such as the VANDLE firmware.

#Currently Recognized DSP Firmware
* R17562 is valid from 12/15/2010 to 09/26/2011 (**ONLY Used with 100 MS/s**)
* R20466 is valid from 09/26/2011 to 06/11/2013 (**ONLY Used with 250 MS/s**)
* R27361 is valid from 06/11/2013 to 02/15/2014 (**ONLY Used with 250 MS/s**)
* R29432 is valid from 02/15/2014 to 07/28/2014
* R30474, R30980, R30981 is valid from 07/28/2014 to 03/08/2016
* R29432 is valid from 03/08/2016

**These dates do not imply that the particular data set being analyzed was taken with the expected firmware. These dates are meant only to help guide the user if they do not know the particular firmware that was used to obtain their data set.**

#Specific notes on Firmware
We should update this section to include some of the information contained in the 
##VANDLE Specific

* 2012-11-08
* 2014-10-09 - VANDLE v1.2 - Released for ATLAS 2014 - Added double ended Beta detectors.
* 2014-11-25 - VANDLE v1.2 - Released for 19F(a,n) at HRIBF - Extended timing windows to maximum memory sizes.
* 2016-02-02 - VANDLE v1.3 - Released for HRIBF 2016 - Added single ended neutron detectors and gamma ray trace rejection.


