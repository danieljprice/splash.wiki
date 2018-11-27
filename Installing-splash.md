# Installing splash using your package manager

Macports (Mac OS):
```
sudo port install splash
```
Debian/Ubuntu (Linux):
```
sudo apt-get install splash
```

# Building splash from source

## Requirements
* Fortran and C compilers
* X-Windows
* cairo graphics library

## How do I get a Fortran compiler?
The most widely available Fortran compilers are:
gfortran, the free Gnu Fortran Compiler   
ifort, the most widely available commercial compiler, with (limited) free licence for Linux and for students  

## How to install X-Windows?
X-Windows is the native windowing system in most flavours of Linux. On Mac OS you need to install [XQuartz](https://www.xquartz.org)

## How to install cairo?
Cairo is a low-level system library and is already present on most unix/linux operating systems. On Mac OS it is distributed as part of XQuartz. To compile giza (the backend to splash) from source you may need to install the developer headers for cairo. Under linux this can be done via your package manager:

Debian/Ubuntu:
```
      sudo apt-get install libcairo2-dev
```
Fedora/Red Hat/CentOS:
```
      sudo yum install cairo-devel
```
OpenSUSE:
```
      zypper install cairo-devel
```
