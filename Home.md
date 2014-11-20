# OpenSC GUI
OpenSC GUI is a GUI-extension for the well known [OpenSC](https://github.com/OpenSC/OpenSC/wiki) project.
It was initiated by the [Autonomous Province of Bolzano, South Tyrol](http://www.provincia.bz.it/informatica/) in collaboration with the [TIS-innovation-park](https://tis.bz.it/open). OpenSC-GUI was developed in C++ with the [Qt-Framework](http://qt-project.org) in collaboration with KMS-Mechatronics.

OpenSC-GUI provides an easy way to manage the PIN for different smart-cards. It provides an easy to use GUI-interface developed for the end-user.

# Information about configuring Internet Explorer to use the OpenSC drivers

https://github.com/OpenSC/OpenSC/wiki/SmartCardHSM

# Translations

We will translate using http://qt-project.org/doc/qt-4.8/linguist-manager.html

# Compiling

On GNU/Linux for GNU/Linux

Install dependencies 


    build-essential g++ cmake libssl0.9.8 libsslcommon2 libsslcommon2-dev libssl-dev zlibc zlib1g zlib1g-dev     qt4-default kernel-package pkg-config libncurses5 libncurses5-dev qt4-dev-tools libqt4-dev 


Execute commands to compile the project

$ cd [OpenSC GUI SRC DIR]

$ mkdir build

$ cd build

$ cmake .. && make



