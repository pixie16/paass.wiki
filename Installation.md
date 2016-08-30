The following page provides information about how to install PAASS on a new system. This guide will cover installation of the PLX SDK, XIA Pixie API, and the PAASS software itself. The system has been tested with CentOS 7 as the recommended operating system. Both the PLX SDK, simply called PLX from here onward, and the XIA Pixie API, simply called XIA from here onward, need to be provided as they are proprietary software. UT group members can find the PLX software at `kqxhc:/opt/plx` and the XIA software at `kqxhc:/opt/xia/firmwares`.

The installation is broken down into multiple sections
* [Third Party Package Configuration](#third-party-package-configuration)
 * [Required Packages](#required-packages)
 * [Highly Recommended Packages](#highly-recommended-packages)
* [PLX API](#plx-api)
* [XIA Pixie16 API](#xia-pixie16-api)
* [PAASS](#paass)

The following commands expect to be in the super user environment. Start by typing the following command to log in as the root user.
```
su
```

# Third-Party Package Configuration
## Required Packages
Some standard packages that are not installed by default but that are required include the following:
* [gcc](#gnu-compiler-collection-gcc)
* [gcc-c++](#gnu-compiler-collection-gcc-c)
* [kernel-devel](#kernel-development-package-kernel-devel)
* [cmake](#cmake-cmake)
* [git](#git-version control-git)

These can be installed with any of the package managers (`apt-get`, `yum`, `dnf`, ...). We have used `yum` in the examples below as it is the default manager in CentOS 7. You can install all of the required packages at once with the following command:
```
yum install gcc gcc-c++ kernel-devel cmake
```
If you opted for the mass install above skip ahead to the section about [highly recommended packages](#highly-recommended-packages).

### GNU Compiler Collection (gcc)
This package provides the standard C compiler.
```
yum install gcc
```

### GNU Compiler Collection (gcc-c++)
This package provides the standard C++ compiler.
```
yum install gcc-c++
```

### Kernel Development Package (kernel-devel)
This package allows the PLX SDK to build the driver matching the kernel installed on the computer.
```
yum install kernel-devel
```
**NOTE** This package is called `linux-headers-general` on Debian systems such as Ubuntu.

### CMake (cmake)
This package is a cross-platform software managing the a compiler independent build environment. It is used to build the paass software.
```
yum install cmake
```

### git Version Control (git)
The version control tool git is used to manage development of PAASS. Those users updating their PAASS distribution or those who modifying or extending functionality will want to use git. The following command will install the package:
```
yum install git
```

A couple configurations are suggested following git installation. By using the `--global` flag we set these configuration options computer wide. To change these options on a repository basis simply change to those directories and repeat the command without the `--global`` flag. 

First, enabling the color UI clarifies the messages and increases productivity.
```
git config --global color.ui true
```
Secondly, if you would like to commit your changes to a repository for others to use you need to set the author information.
```
git config --global user.name "Your Name"
git config --global user.email "YourName@email.com"
```

## Highly Recommended Packages
These are packages that are not explicitly necessary to build and run PAASS, but provided a significant reduction in difficulty or provide enhanced features.
* [ccmake](#cmake-curses-interface-ccmake)
* [root](#cern-root)

As for the required packages, these recommended packages can be installed with any of the package managers (`apt-get`, `yum`, `dnf`, ...). We have used `yum` in the examples below as it is the default manager in CentOS 7. You can install all of the required packages at once with the following command:
```
yum install git ccmake root
```
If you opted for the mass install or decided to skip these recommended packages move ahead to the section about [package configuration](#package-configuration).



### CMake curses interface (ccmake)
The CMake curses interface is a GUI which simplifies the use of [cmake](#cmake-cmake) by indicating chosen options and giving descriptions. 
```
yum install ccmake
``` 

### Cern ROOT (root)
This package provides many physics libraries that are useful for data analysis. Although this package is not explicitly required it is highly recommended as many of the useful utilities and analysis packages are built around it.


## Package Configuration
In addition, some of the packages installed by default are not necessarily configured as one would like for a DAQ computer. 
* [sshd](#ssh-server-sshd)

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
ln -s 7.1.1 /opt/plx/current
cd /opt/plx/7.1.1
unzip PLX_SDK_Linux_v7_11_final_2014-03-04.zip
tar xf PlxSdk.tar
```

We then need to compile and build the sdk.
```bash
cd PlxSdk
export PLX_SDK_DIR=$PWD
make all
```

### PLX API Library Symbolic Link
A symbolic link to the library will need to be created using the following command.
```
ln -s PlxApi.a PlxApi/Library/libPlxApi.a
```

### PLX 9054 Chip Set Driver
We need a specific driver for the PLX 9054 chip set. We can now build the driver with the following commands.
```
cd Driver
./builddriver 9054
```

### Load / Unloading the PLX Driver.
The following section describes how to load or unload the PLX driver. This does not need to be done during installation, but is required prior to attempting to communicate with a Pixie16 system. Instead of performing the following procedure we suggest you setup a [startup service](#startup-service) which will handle loading the driver at boot time as described in the next section.

The PLX driver can be loaded / unloaded by using the `Bin/Plx_load` or `Bin/Plx_unload` commands. The `PLX_SDK_DIR` environment variable must be set. We can use the following command to set the variable for one time use and run the command.
```
PLX_SDK_DIR=/opt/plx/current/PlxSdk /opt/plx/current/PlxSdk/Bin/Plx_load 9054
```

### Startup Service
It is suggested that loading of the driver is installed as a service that runs at boot. There are two options for a boot time installation, init.d and systemd, only one is necessary. We currently support ither, but recommend systemd.
**Note:** Be aware that the crate needs to be connected to the computer and powered on prior to booting the computer to guarantee proper communication.
#### systemd
We have provided a short boot time [systemd script](https://raw.githubusercontent.com/pixie16/paass/master/share/plx/systemd/plx.service). To use this script simply follow the steps below to install the file to `/etc/systemd/system` and enable it for use at boot.
```
cd /etc/systemd/system
wget https://raw.githubusercontent.com/pixie16/paass/master/share/plx/systemd/plx.service
systemctl enable plx
```

#### init.d
We have provided a short boot time [init.d script](https://raw.githubusercontent.com/pixie16/paass/master/share/plx/init.d/plxload). To use this script simply follow the steps below to install the file to `/etc/init.d` and enable it for use at boot.
```
cd /etc/init.d
wget https://raw.githubusercontent.com/pixie16/paass/master/share/plx/init.d/plxload
ln -s /etc/init.d/plxload /etc/rc5.d/S91plx
```

## XIA Pixi16 API
The XIA Pixie16 API software and firmware typically comes packaged in a gzipped tarball (extension tgz) name with the following format: `YYYY-MM-DD-BBbMMMm-*.tgz`. Where YYYY is the year, MM is the month and DD is the date of release. The BB and MMM signify the intended module's ADC resolution in bits and the frequency respectively. Finally, the wild card * is a description of the feature set in that firmware version, for example vandle or general. Once this file has been obtained the following set of commands will extract the files to the typical destination of `/opt/xia`.
```
mkdir /opt/xia
cd /opt/xia
tar xzf *-*-*-*b*m-*.tgz
ln -s *-*-*-*b*m-*.tgz current
```

The software can now be built using the following:
```
cd current/software
make
```

## PAASS
Finally, we can construct the PAASS package. We typically make a clone of this git-repository and store it in `/root/paass`. THis is the lcoation of the source ode and build files.
```
git clone https://github.com/pixie16/paass /root/paass
```

### Build Environment
We first need to make a build directory to keep the build files separate from the source code.
```
mkdir /root/paass/build
cd /root/paass/build
```

### PAASS CMake
PAASS Can be configured in a number of different ways using various [CMake options](Cmake-Flags). There are two choices for cmake interface either the standard command line `cmake` or the [optional curses cmake gui](#cmake-curses-interface-ccmake) `ccmake`. We recommend the optional `ccmake` package as it reduces the chance of making mistakes. Choose the appropriate section below to compile PAASS with [cmake](#cmake) or [ccmake](#ccmake).

#### cmake
CMake requires that all chosen options be typed following a '-D' then an '=' followed by the value of the option. For example the typical install location would read `-DCMAKE_INSTALL_PREFIX=/opt/paass`. For a full list of these options see the [Cmake Flags page](Cmake-Flags). For a standard compilation one would type the following in the `build` directory.
```
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass
```

#### ccmake
Alternatively, one can use `ccmake` as a GUI front end which indicates the chosen values for all options and provides description about those options. This is an optional package as described [above](#cmake-curses-interface-ccmake). Using CCMake we can simply invoke it with `ccmake ..` from the `build` directory, but we prefer the following command which sets the install prefix.
```
ccmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass
```

### Compiling PAASS
After CMake has completed generating the make file used for compilation we simply need to compile the package using the command `make`. To speed things up we can specify to use multiple threads for compilation with the optional argument `-j [numberOfThreads]`. We indicate that we would like to install the package to the specified install prefix by adding the option `install`.
```
make install
```

### Autoconfigure PAASS
Finally, the CMake files are capable of producing a guess at the configuration files need to run the `poll2` and associated programs. This can be created by typing the following in the `paass/build` directory.
```
make config
```