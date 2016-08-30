# Required Packages
Some standard packages that are not installed by default but that are required include the following:
* [gcc](#gnu-compiler-collection-gcc)
* [gcc-c++](#gnu-compiler-collection-gcc-c)
* [kernel-devel](#kernel-development-package-kernel-devel)
* [git](#git-version control-git)
* [cmake](#cmake-cmake)
* [ncurses-devel](#new-curses-ncurses-devel)

These can be installed with any of the package managers (`apt-get`, `yum`, `dnf`, ...). We have used `yum` in the examples below as it is the default manager in CentOS 7. You can install all of the required packages at once with the following command:
```
yum install gcc gcc-c++ kernel-devel git cmake ncurses-devel
```
If you opted for the mass install above skip ahead to the section about [highly recommended packages](#highly-recommended-packages).

## GNU Compiler Collection (gcc)
This package provides the standard C compiler.
```
yum install gcc
```

## GNU Compiler Collection (gcc-c++)
This package provides the standard C++ compiler.
```
yum install gcc-c++
```

## Kernel Development Package (kernel-devel)
This package allows the PLX SDK to build the driver matching the kernel installed on the computer.
```
yum install kernel-devel
```
**NOTE** This package is called `linux-headers-general` on Debian systems such as Ubuntu.

## git Version Control (git)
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

## CMake (cmake)
This package is a cross-platform software managing the a compiler independent build environment. It is used to build the paass software.
```
yum install cmake
```

## New Curses (ncurses-devel)
This package provides the underlying support for the terminal-like UI used in PAASS.
```
yum install ncurses-devel
```
**NOTE** This package is called `libncurses-dev` on Debian systems such as Ubuntu.

# Highly Recommended Packages
These are packages that are not explicitly necessary to build and run PAASS, but provided a significant reduction in difficulty or provide enhanced features.
* [ccmake](#cmake-curses-interface-ccmake)
* [root](#cern-root-root)
* [environment-modules](#environment-modules-environment-modules)

As for the required packages, these recommended packages can be installed with any of the package managers (`apt-get`, `yum`, `dnf`, ...). We have used `yum` in the examples below as it is the default manager in CentOS 7. You can install all of the required packages at once with the following command:
```
yum install git ccmake root root-physics root-multiproc environment-modules
```
If you opted for the mass install or decided to skip these recommended packages move ahead to the section about [package configuration](#package-configuration).

## CMake curses interface (ccmake)
The CMake curses interface is a GUI which simplifies the use of [cmake](#cmake-cmake) by indicating chosen options and giving descriptions. 
```
yum install ccmake
``` 

## Cern ROOT (root)
This package provides many physics libraries that are useful for data analysis. Although this package is not explicitly required it is highly recommended as many of the useful utilities and analysis packages are built around it. At the time of writing the root package root-config utility lists the physics and multiproc libraries as required, but are not provided. The additional root-physics and root-multiproc packages must be installed.
```
yum install root root-physics root-multiproc
``` 

## Environment Modules (environment-modules)
This package provides a modular way to load various packages into and out of the current working environment. This is not a necessary package, but it does provide a simple way to load paass into the environment and switch with other development versions.
```
yum install environment-modules
``` 

# Package Configuration
In addition, some of the packages installed by default are not necessarily configured as one would like for a DAQ computer. 
* [sshd](#ssh-server-sshd)

## ssh Server (sshd)
The sshd is installed by default, but is inactive. The respective commands to start the sshd and enable on boot are below.
```
systemctl enable sshd
systemctl start sshd
```
