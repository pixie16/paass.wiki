The following page provides information about how to install PAASS on a new system. This guide will cover installation of the PLX SDK, XIA Pixie API, and the PAASS software itself. The system has been tested with CentOS 7 as the recommended operating system. Both the PLX SDK, simply called PLX from here onward, and the XIA Pixie API, simply called PXI from here onward, need to be provided as they are proprietary software. Contact the UT group for more information about obtaining these.

The following commands expect to be in the super user environment. Start by typing the following command to log in as the root user.
```
su
```

# Initial DAQ Configuration
## Required Packages
Some standard packages that are not installed by default but that are required include the following:
* gcc

## Optional packages
There are many packages that are not typically packaged with a clean install that will be useful for a DAQ computer. In addition, some of those installed by default are not necessarily configured as one would like for a DAQ computer. 
### ssh Server (sshd)
The sshd is installed by default, but is inactive. The respective commands to start the sshd and enable on boot are below.
```
systemctl enable sshd
systemctl start sshd
```

#PAASS Specific Configuration
## PLX SDK
The Pixie16 system makes use of PLX 9054 chips for communication. A driver and SDK need to be built and installed for PAASS implementation. The current version of the PLX SDK as of this writing is 7.1.1.

First we need to install the PlxSdk assuming that the `PLX_SDK_Linux_v7_11_final_2014-03-04.zip` has been provided.
```
mkdir -p /opt/plx/7.1.1
cd /opt/plx/7.1.1
ln -s 7.1.1 current
unzip PLX_SDK_Linux_v7_11_final_2014-03-04.zip
tar xf PlxSdk.tar
```

We then need to compile and build the sdk.
```
cd PlxSdk
export PLX_SDK_DIR=$PWD
make all
```
## XIA PXI API
## PAASS