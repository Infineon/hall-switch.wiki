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
[Shield2Go Adapter for Raspberry Pi](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-adapter-rasp-pi-iot) | <img src="img/rpi_adapter_front.jpg" width="100"> |
Raspberry Pi 1 B+ or newer |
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

#### Hardware Setup

The [TLE4964-3M Shield 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go_hall_tle4964-3m/) can be connected to the Raspberry Pi using the [Shield2Go Adapter for Raspberry Pi](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-adapter-rasp-pi-iot).

##### Stack the Shield2Go Adapter onto the Raspberry Pi.
<img src="img/rpi-stack-01.jpg" width="250">

##### Stack the Shield2Go onto the adapter.
<img src="img/rpi-stack-02.jpg" width="250">

##### The hardware system is ready for evaluation.
<img src="img/rpi-stack-03.jpg" width="250">

**Note** :warning: : If the pin headers provided are not press-fit you will need to solder them on the corresponding boards. Otherwise, use your preferred way of connecting the hardware. 

#### Raspberry Pi setup

Set up Raspberry Pi with Raspberry Pi OS or similar OS.
Check [this page](https://www.raspberrypi.org/downloads/) for instructions.

You can access your Raspberry Pi either using a monitor and a keyboard or using SSH in a headless setup as described [here](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md).

Now insert the microSD card into your Raspberry Pi and connect a 5V power supply to boot it up.

#### Software Installation

##### Install required packages.
```
sudo apt-get install git wiringpi build-essential
```

##### Clone this library from GitHub.
```
git clone https://github.com/Infineon/hall-switch.git
```

#### Ready To Go!

With everything ready, now we are going to run one of the library examples.

##### Change into the Raspberry Pi framework folder.
```
cd hall-switch/src/framework/raspberrypi
```

##### Compile the example code.
```
make examples/hall-polling
```

##### Run the example code.
```
../../../build/hall-polling
```

Finally, we can check the terminal output. Just move a magnet near the sensor and check the output field value changing from ON to OFF.