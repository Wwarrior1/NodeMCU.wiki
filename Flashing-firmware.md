# **Flashing firmware**
- - - -

**1. Install CP210x drivers**

In order to flash anything to NodeMCU you need to connect it to your PC via USB interface. In order to communicate with the NodeMCU you have to install [**CP210x USB to UART**](https://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx)

**2. Install NodeMCU dedicated firmware**

_Stock NodeMCU has installed AT-command based firmware. To use LUA language (NodeMCU ecosystem) you have to flash their firmware._

**For NodeMCU v0.9**

You can use "NodeMCU Flasher" from [official github project](https://github.com/nodemcu/nodemcu-flasher). A polish instruction how to flash the new firmware for NodeMCU v0.9 can be found [Here](http://hobbyspace.pl/nodemcu-jak-wgrac-firmware/).

![NodeMCU_flasher_1.png](https://bitbucket.org/repo/opLXAk/images/353290981-NodeMCU_flasher_1.png)

**For NodeMCU v1.0**

Don't use the "NodeMCU Flasher". Instead, you can select one of these:

1. **build** the new firmware yourself
 
    _There are several ways to build firmware which are described [here](https://nodemcu.readthedocs.io/en/dev/en/build/)_
    
    The best way, which I recommend, to build the firmware is to use [**Cloud Build Service**](https://nodemcu-build.com/). It is an online service that provides the firmware build by executing an online build and sending the result file via e-mail.

    ![NodeMCU_cloud_firmware_1.png](https://bitbucket.org/repo/opLXAk/images/3676281392-NodeMCU_cloud_firmware_1.png)    

    As firmware to our NodeMCU is updated from time to time on [NodeMCU official github project](https://github.com/nodemcu/nodemcu-firmware), there is a great solution to prepare the latest firmware. However, as you have to choose which modules to flash, you must learn a bit about each module.

2. **flash** it by a dedicated tool.

    Now if we have prepared the firmware, we want to flash it into the NodeMCU. Tool which is used to do that is called **esptool.py**. Follow [**this**](https://github.com/espressif/esptool) instruction to install it (there are 2 ways - auto / manual). 
    
    _If you are using plain ESP8266, follow [this](https://nodemcu.readthedocs.io/en/dev/en/flash/#putting-device-into-flash-mode) instruction (Additional [information](http://www.forward.com.au/pfod/ESP8266/GPIOpins/index.html) about GPIO modes)._
    
    Before flashing the firmware it is better to ensure that SDK Init Data is up-to-date. In some cases it may be outdated (relating to the newest firmware) so erase flash at first to avoid any problems (e.g. bootloop). _Erasing flash is the best solution to clean everything even if bootloop occurs._

    * **Erase flash**

        ```
        python esptool.py --port <serial-port> erase_flash
        ```

    * **Write new firmware**

        _In some cases it may be necessary before flashing to **push buttons** in correct order: hold FLASH and push once RESET button_

        * Firstly, download [Espressif SDK patch](http://bbs.espressif.com/download/file.php?id=1572) and extract ````esp_init_data_default.bin````. Then type correct address for the init data: ```0x3fc000``` for 4 MB (ESP-12E - NodeMCU v1.0)
        
        * In NodeMCU it is also neccessary to determine Flash Mode: ```-fm dio```

        * You can also determine baudrate. Recommended by manufacturer is 9600 but there are [no obstacle](http://www.esp8266.com/viewtopic.php?f=23&t=8685#p43044) to use higher values. Type e.g. ```-b 115200```.

        ```
        python esptool.py --port <serial-port> -b 115200 write_flash -fm dio 0x00000 <downloaded-firmware>.bin 0x3fc000 esp_init_data_default.bin
        ```
        
        After uploading Unplug and Plug again the NodeMCU.
        
        Use ESPlorer (or similar IDE) to have a preview on Serial port. Open connection and fastly after that, push the RESET button... You may be unable to connect for a while or you can see on Serial port ```Formatting file system. Please wait...```. It is caused by formatting FLASH after plugging again. Therefore, for some time NodeMCU is freezed by this. Everything is ok.

       Flashing firmware is DONE. Now you can start programming!

   Read more:
       
   * [* Official Docu: flashing the firmware (master branch)](https://nodemcu.readthedocs.io/en/master/en/flash/) - very useful information
   * [Github wiki: esptool.py usage](https://github.com/espressif/esptool)
   * [Github wiki: NodeMCU devkit v1.0](https://github.com/nodemcu/nodemcu-devkit-v1.0)
   * [Github wiki: NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware)

###### *last updated: 2017-01-23*