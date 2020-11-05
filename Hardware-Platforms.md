### Summary - Quick Links

<table>
    <tr>
        <th><a href="#supported-sensor-boards">Supported Sensors</a></th>
        <th><a href="#supported-mcu-platforms">Supported MCU Platforms</a></td>
    </tr>
    <tr>
        <td><a href="#tle4964-3m-shield-2go">TLE4964-3M S2Go</a></td>
        <td><a href="#verified-mcu-boards">Verified MCU Boards</a></td>
    </tr>    
    <tr>
        <td><a href="#tle4922-speed-sensor-kit-2go">TLE4922 K2Go</a></td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#other-hall-sensors">Other sensors</a></td>
        <td><a href="#other-mcu-platforms">Other MCU Platforms</a></td>
    </tr>
</table>

### Supported Sensor Boards

#### TLE4964-3M Shield 2Go

<img src="img/TLE4964-3M_Shield_2Go_V01-00-00.png" width="600px">

<details>
    <summary><a name="tle4922kit2go"></a> More information about the TLE4964-3M </summary>

<br>

* [Getting Started](Ino-Getting-Started). Check this Arduino getting started tutorial using this Shield 2Go.
* [Quick Start Guide S2Go](https://www.infineon.com/dgdl/Infineon-Getting%20Started%20TLE4964-3M-GettingStarted-v01_00-EN.pdf?fileId=5546d4626c1f3dc3016c247703c10dfa) (Arduino)
* [Product website](https://www.infineon.com/cms/en/product/evaluation-boards/s2go_hall_tle4964-3m)
* [TLE4964-3M Datasheet](https://www.infineon.com/dgdl/Infineon-TLE4964_3M-DS-v01_00-en.pdf?fileId=db3a30433cabdd35013cc94b7c0f64f9)

</details>

#### TLE4922 Speed Sensor Kit 2Go 

<img src="img/speed-2go-kit.png" width="400px">

The following kit includes the an XMC1100 microcontroller onboard. To be used with the [Hall Speed API](Library-Details#hall-speed-api).

<details>
    <summary>More information about the TLE4922</summary>

<br>

* [Product website](https://www.infineon.com/cms/en/product/promopages/sensors-2go/#Speed-2GO)
* [User Manual](https://www.infineon.com/dgdl/Infineon-TLE4922_user_manual-UM-v01_00-EN.pdf?fileId=5546d4625b62cd8a015b90ac37152d5d)
* **Note**. This library does not include SICI configuration interface support.

</details>

#### Other Hall sensors

This firmware library can be configured to operate any **single output open collector hall switch** of the Infineon family.
And additional GPIO output is supported for microcontroller switch controlled power.

<img src="img/generic-hall-switch-diagram.png" width=500px>

In fact, this library can be used with any generic active-low single output binary sensor ;)

Find out more hall switches on the Infineon magnetic sensors [website](https://www.infineon.com/cms/en/product/sensor/magnetic-sensors/).

### Supported MCU Platforms

#### Verified MCU Boards

The library examples have been built and successfully executed on the following hardware platforms:

MCU Platforms |
---           |
[XMC 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) | 
[XMC1100 Boot Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc11_boot_001/#ispnTab1) |
[XMC4700 Relax Kit for 5V Shields](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc47_relax_5v_ad_v1/) |
[Arduino Uno Rev3](https://store.arduino.cc/arduino-uno-rev3) | 
[Cypress CYW943907AEVAL1F Evaluation Kit](https://www.cypress.com/documentation/development-kitsboards/cyw943907aeval1f-evaluation-kit) |
[Raspberry Pi 1 B+ or newer](https://www.raspberrypi.org/products/) |

<br>
<details>
  <summary>Shield 2Go Adapter for Uno Boards</summary>

<br>

The Shield2Go form factor is designed to be stacked directly into the XCM 2Go microcontroller board. The [MyIoT Adapter Shield](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/) can be used to attach the Shield2Go with any Arduino UNO hardware compatible boards. 

<img src="img/xmc2go.jpg" height="70px"><img src="https://www.infineon.com/export/sites/default/media/products/Microcontrollers/devel_tools_SW/XMC1100_Boot-Kit.jpg_620533323.jpg" height="120px">

<img src="https://www.infineon.com/export/sites/default/_images/product/evaluation-boards/Shield2Go_Adapter_board_top_view.jpg_1889680109.jpg" width="150px">

Check the [Quick Start Guide](https://www.infineon.com/dgdl/Infineon-quick_starter_guide-Shield2Go_MY_IoT_Adapter-GS-v01_00-EN.pdf?fileId=5546d462677d0f460167bbdbd8521af9) for the complete information and pinout diagram of the MyIoT adapter.
</details>

#### Other MCU platforms 

The library is developed for easy portability to any general purpose microcontroller platform including a one digital input. And optionally, an additional digital output. 
Check the circuit [diagram](#other-hall-sensors) above.

The supported software frameworks already allow the usage of multiple microcontroller evaluation boards. 

If still not supported, please check the [Porting Guide](Porting-Guide) to integrate the library in your custom software framework and hardware platform.


