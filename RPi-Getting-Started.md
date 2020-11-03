:warning: **This section is work in progress and the described platform is not yet available in the master branch.** :warning:

### Overview

In this quick tutorial we will go through one of the C++ hall-switch examples available for the TLE4964-3M and the Raspberry Pi.

### Required experience

* Experience level: moderate
* Basic linux user level
* Basic programming skills (C/C++)
* Basic soldering skills (recommended)

### Required Hardware

Name         | Picture |
---          |---      |
[TLE4964-3M Shield 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go_hall_tle4964-3m/) | <img src="https://github.com/infineon/hall-switch/wiki/img/tle4964-pcb-front-small.jpg" width=100> |
[Shield2Go Adapter for Raspberry Pi](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-adapter-rasp-pi-iot) |
compatible Raspberry Pi |
8GB+ microSD card for Raspberry Pi |
Magnet (included with the Shield 2Go) |
Pin headers (included with the boards) |
Micro-USB to USB A cable |

### Required Software

* [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/) or similar
* git
* wiringpi
* build-essential
* This library

### Tutorial

#### Software Installation

##### Set up Raspberry Pi with Raspberry Pi OS or similar OS.
Check [this page](https://www.raspberrypi.org/downloads/) for instructions.

##### Install required packages.
```
sudo apt-get install git wiringpi build-essential
```

##### Clone this library from GitHub.
```
git clone https://github.com/Infineon/hall-switch.git
```

##### Compile example code.

```
cd hall-switch/src/framework/raspberrypi
```
```
make examples/hall-polling
```

#### Hardware Setup

The TLE4964-3M Shield 2Go just need to be stacked on the XMC 2Go microcontroller board. 

<img src="img/tle4964-xmc2go-small.jpg" width="250">

Then, simply connect it to the computer with the USB cable. 

**Note** :warning: : If the pin headers provided are not press-fit you will need to solder them on the corresponding boards. Otherwise, use your preferred way of connecting the hardware. 

#### Ready To Go!

With everything ready, now we are going to upload and run one of the library examples. 

1. **Select the board**. 

    Once installed, you can select the one of the supported board from the menu *Tools > Board:...* and configure its parameters.

    Then we simply need to install the library to use it in your project:

2. **Include it in your sketch**. With the library installed in the Arduino IDE, you can include it from the menu "Sketch > Include Library > Hall-Switch". The header ``` #include <hall-switch-ino.h> ``` will be added to your sketch. You can also open and test one of the examples provided in  *File > Examples > Hall-Switch*

    Open one of the examples: *File > Examples > Hall-Switch > lib-interrupt*. 

    After selecting the board (Tools > Board > XMC1100 2Go*), and the proper COM port ( *Tools > Port*), the example sketch can be verified <img src="img/ard-verify-button.png" width="17"> and uploaded to the target <img src="img/ard-upload-button.png" width="17">. 

    Finally, we can check the monitor output <img src="img/ard-serial-button.png" width="17">. Do not forget to select the proper baudrate. Just move a magnet near the sensor and check the output field value changing from ON to OFF. Also the  XMC2Go LED will turn on with the magnetic field presence :) 

   <img src="img/ard-monitor-example.gif" height="230px"> <img src="img/magnetled.gif" height="230px">

