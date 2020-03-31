
### Supported Sensor Boards

#### <a name="tle49643ms2go"></a> TLE4964-3M Shields2Go

<img src="img/tle4964-pcb-front-small.jpg" width="200px">


<details>
    <summary> More info about the <b>TLE4964-3M</b> sensor</summary>

* [Product website]()
* [Datasheet]()
* [Shield2Go Quick Start Guide](https://www.infineon.com/dgdl/Infineon-Getting%20Started%20TLE4964-3M-GettingStarted-v01_00-EN.pdf?fileId=5546d4626c1f3dc3016c247703c10dfa) (Arduino)

</details>

#### <a name="tle4922kit2go"></a> TLE4922 Speed Sensor Kit 2Go

<img src="img/speed-2go-kit.png" width="200px">

<details>
    <summary> More info about the <b>TLE4922 speed sensor</b></summary>

* [Product website]()
* [Datasheet]()

</details>

#### <a name="otherHalls"></a> Other Hall sensors

This firmware library can be configured to operate any **single output open collector hall switch** of the Infineon family.

In fact, this library can be used with any generic active-low single output binary sensor ;)

Find out more about particular hall switches and their features on the link to the Infineon hall switches [product website]().

### Verified MCU Eval Platforms

The library examples have been built and successfully executed on the following hardware platforms:

MCU Platforms |
---           |
[XMC 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) | 
[XMC1100 Boot Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc11_boot_001/#ispnTab1) |
[XMC4700 Relax Kit for 5V Shields](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc47_relax_5v_ad_v1/) |
[Arduino Uno Rev3](https://store.arduino.cc/arduino-uno-rev3) | 
<!-- [asdf](dfdf) -->  


<details>
  <summary>Shield 2Go Adapter for Uno Boards</summary>
The Shield2Go form factor is designed to be stacked directly into the XCM 2Go microcontroller board. The [MyIoT Adapter Shield](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/) can be used to attach the Shield2Go with any Arduino UNO hardware compatible boards. 

<img src="docs/img/xmc2go.jpg" height="70px"><img src="https://www.infineon.com/export/sites/default/media/products/Microcontrollers/devel_tools_SW/XMC1100_Boot-Kit.jpg_620533323.jpg" height="120px">

The firmware pin allocation is configured for the usage of **Socket 2/3** of the MyIoT Adapter Shield. The **Socket 1 configuration is not available**.

<img src="https://www.infineon.com/export/sites/default/_images/product/evaluation-boards/Shield2Go_Adapter_board_top_view.jpg_1889680109.jpg" width="150px">

Check the [Quick Start Guide](https://www.infineon.com/dgdl/Infineon-quick_starter_guide-Shield2Go_MY_IoT_Adapter-GS-v01_00-EN.pdf?fileId=5546d462677d0f460167bbdbd8521af9) for the complete information and pinout diagram of the MyIoT adapter.
</details>

<details>
  <summary>Other platforms</summary>
</details>

#### Additional hardware platforms 

The library is meant to be directly compatible with any other Arduino UNO platforms. Any new validated hardware platform will be added to the MCU Platforms list above.

For any other custom configuration, please check the specific PCB documentation. The information about the IC component can be found in the respective TLE4964-3M [datasheet](https://www.infineon.com/dgdl/Infineon-TLE4964_3M-DS-v01_00-en.pdf?fileId=db3a30433cabdd35013cc94b7c0f64f9).

