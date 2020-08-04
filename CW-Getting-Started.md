### Overview

In this quick tutorial we will explain how to use the Hall Switch library together with the Cypress WICED SDK, compile the provided example, and execute it for the TLE4964-3M Shield 2Go and the CYW943907AEVAL1F Evaluation Kit. 

### Required Hardware

Name         | Picture |
---          |---      |
[TLE4964-3M Shield 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go_hall_tle4964-3m/) | <img src="https://github.com/infineon/hall-switch/wiki/img/tle4964-pcb-front-small.jpg" width=100> |
[CYW943907AEVAL1F Evaluation Kit](https://www.cypress.com/documentation/development-kitsboards/cyw943907aeval1f-evaluation-kit) |<img src="img/CYW943907AEVAL1F-eval-kit.jpg" height="80px"> |
Magnet (included with the Shield 2Go) |
Pin headers (included with the boards) |
Jumple cables |
Micro-USB to USB A cable |

### Required Software

* Windows 10 (or WICED supported Linux ditributions)
* [WICED Studio](https://community.cypress.com/community/software-forums/wiced-wifi/wiced-wifi-documentation)
* [Hall Switch Library](https://github.com/Infineon/hall-switch/releases) (v2.0.0 or higher)
* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) Serial Terminal 

### Tutorial

#### Software Installation

0. **Install WICED Studio**. Download the software and follow the instructions in the following [website](https://community.cypress.com/community/software-forums/wiced-wifi/wiced-wifi-documentation). Registration is required.

1. **Install PuTTY**. Downloadable from the official [website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. **Install the Hall Switch lib**. Follow the steps in the [WICED Lib Installation](CW-Lib-Installation) section. 


#### Hardware Setup

Connect the Shield 2Go and the CYW943907AEVAL1F Eval Kit as show in the picture:

<img src="img/cw-tle4964-3m-connectivity-diag.png" width=450>

Silk screen marking: 
S2Go Pin | CYW943907AEVAL1F Pin |
---      | ---                  |
GND      | GND                  |
3V3      | 3.3V                 |
INT/GPIO3| 2                    |


Then, simply connect the Eval Kit to the computer with the USB cable. 

:warning: **The CYW943907AEVAL1F Eval Kit is not compatible with the [MyIOT adapter](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/)**. Although the board complies with the Arduino UNO hardware connector form factor, not some of its electrical signals. In this case, the 5V signal is not allocated to the correspondin pin, thus power cannot be provided to the sensor shield.

#### Ready To Go!

With the hardware connected, the software installed, and the several [bugs fixing](CW-Troubleshooting-Guide) changes made to the SDK, the example can be finally built and run:

1. Open the snip example (*apps/snip/hall_switch*) and enable interrupt or polling mode.

   ```
   #define EXAMPLE_POLLING_ENABLED    0       /**< Polling mode example */
   #define EXAMPLE_INTERRUPT_ENABLED  1       /**< Interrupt mode example */
   ```

2. Open the PuTTY serial terminal with 115200 baud, 8-N-1, and the appropriate COM port (or *tty* device).

   <img src="img/putty-conf.png" height="380px">

3. Create target *"snip.hall_switch-CYW943907AEVAL1F download run"* and click on it. 

    <img src="img/make-target.png" height="300px">

    The terminal will soon prompt the *Hall Switch* ready message.
    Just use the magnet to try the sensor out :) 

   <img src="img/putty-example.gif" height="360px">


