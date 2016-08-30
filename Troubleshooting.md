#Troubleshooting
When encountering issues the following information should help to guide you to a resolution. If the issue can not be resolved using the information in this wiki search the previously reported [issues](https://github.com/pixie16/paass/issues) and finally if unsuccessful please file a [new issue](https://github.com/pixie16/paass/issues/new).

#Booting
The booting procedure occurs when attempting to start communications with the crate. Two programs, `boot` and `poll2`, will go through this process. A log file from the XIA API is generated during this process and contains useful debugging information. If an error is encountered at this stage please refer to the [pixie16msg troubleshooting](Troubleshooting-Pixie16msg) page for more information.

#Installation
## Could NOT find PLX
```
CMake Error at /usr/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:108 (message):
  Could NOT find PLX (missing: PLX_LIBRARY_DIR)
Call Stack (most recent call first):
  /usr/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:315 (_FPHSA_FAILURE_MESSAGE)
  cmake/modules/FindPLX.cmake:18 (FIND_PACKAGE_HANDLE_STANDARD_ARGS)
  CMakeLists.txt:126 (find_package)
```
### Cause
The PLX library is has either not been built or the symbolic link to `PlxApi.a` has not been created.

### Solution
Check if the symbolic link `/opt/plx/current` exists and points to the correct PLX API. For more information on installing the PLX API see our [PLX installaion information](Installation#plx-sdk). If the PLX API has been installed and the symbolic link is valid, check that a symbolic link `/opt/plx/current/PlxApi/Library/libPlxApi.a` exists and points to `PlxApi.a`. For more information about this symbolic link refer to the [symbolic link installation notes](Installation#plx-api-library-symbolic-link).

## CXX compiler: "CMAKE_CXX_COMPILER-NOTFOUND" was not found.
```
-- The CXX compiler identification is unknown
CMake Error: your CXX compiler: "CMAKE_CXX_COMPILER-NOTFOUND" was not found.   Please set CMAKE_CXX_COMPILER to a valid compiler path or name.
```
### Cause 
No valid C++ compiler was found on your system.
### Solution
Install a C++ compiler such as the suggested [gcc-c++](Third-Party-Packages#gnu-compiler-collection-gcc-c).

## Could NOT find Curses
```
CMake Error at /usr/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:108 (message):
  Could NOT find Curses (missing: CURSES_LIBRARY CURSES_INCLUDE_PATH)
Call Stack (most recent call first):
  /usr/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:315 (_FPHSA_FAILURE_MESSAGE)
  /usr/share/cmake/Modules/FindCurses.cmake:159 (FIND_PACKAGE_HANDLE_STANDARD_ARGS)
  CMakeLists.txt:94 (find_package)
```
### Cause
The NCurses development package was not found.
### Solution
Install the [NCurses development package](Third-Party-Packages#new-curses-ncurses-devel).