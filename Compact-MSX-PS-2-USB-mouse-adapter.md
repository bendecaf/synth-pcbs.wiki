**Work in Progress**

_Please read the [disclaimer](https://github.com/bzeiss/synth-pcbs/wiki/Home) before consdering to use this._

Before trying the PCBs below, you might want to check out these projects which I haven't tested, but look promising as they don't require a PS/2 mouse:
* https://github.com/rigr/ESP32_USB_MSX
* https://github.com/rigr/ESP32_BLE_MSX

This is a more compact version of the MSX PS/2-USB mouse adapter for Roland samplers. I have found this Arduino-based solution on the Internet in an [MSX forum](https://www.msx.org/forum/msx-talk/hardware/use-10eu-connect-modern-mouse-msx) along with [this page](http://www.plzi.com/aanta/s770.asp) and [this page](http://www.johanmeuwissen.nl/msx/images/d/da/Mouse.ino). In addition, there is a seller on ebay who seems to sell an adapter. However, I thought it would be more fun to build my own version of the hardware in a smaller size and SMD components. I want to stress that the actual design is not my own, I simply improved what it is available to suit my own preferences.

Note that I absolutely cannot be held responsible for any damage this may cause for you. You'll use this at your own risk. I have created this for my own use and share this information and files free of charge for everyone to review and use.

Update 13.11.2021: prototype is assembled and works. Documentation and assembly files for JLCPCB are left to do.

### Images

(I didn't have an SMD crystal at hand....)

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/141646531-4b3df7a9-231f-4641-834d-b764d1bf3042.jpg" height="350">
  <img src="https://user-images.githubusercontent.com/884834/141646543-226a2e01-bf9a-496c-8e75-d1ec1fa25baa.jpg" height="350"><br/>
  <img src="https://user-images.githubusercontent.com/884834/140622661-3bba59f7-a29d-4e42-977d-527bae956194.jpg" height="350">
  <img src="https://user-images.githubusercontent.com/884834/140622663-55c978b2-57b1-43da-81e8-9bcf4b309d61.jpg" height="350"><br/>
</p>



### Schematic, Layout and Gerbers

TODO. Work in progress.

### Bill of Materials

Parts that are required for the assembly no matter whether the board is ordered preassembled or not:

| Quantity      | Label     | Part                                         | Example                        | Comments |
| ------------- | ------    | -------                                      | -------                        | -------  |
| 1             | J1        | DSUB9 Female Connector (MSX Mouse Connector) | [DSUB9 Female Connector]       |          |
| 1             | J2        | USB Type A Female Connector                  | [USB2 Type-A Female Connector] |          |

These parts are only necessary if the board isn't ordered with SMD parts preassembled:

| Quantity      | Label          | Part                            | Example                        | Comments |
| ------------- | ------         | -------                         | -------                        | -------  |
| 1             | U1             | Atmega168PA-AU                  | [ATMega168PA-AU]               |          |
| 2             | C2,C3          | 0805 22pF ceramic capacitor     | TODO                           |          |
| 2             | C1,C4          | 0805 100nF ceramic capacitor    | TODO                           |          |
| 1             | C5             | 0805 10uF ceramic capacitor     | TODO                           |          |
| 1             | R1             | 0805 10k resistor               | TODO                           |          |
| 1             | R2             | 0805 2k resistor                | TODO                           |          |
| 1             | D1             | 0805 SMD LED blue               | TODO                           |          |
| 1             | Y1             | TODO: 16Mhz crystal clock       | TODO                           |          |
| 1             | J3             | 2.54mm male pin header 2x3 pins | TODO                           |          |

Other parts that are prerequistites, but that do not belong to the PCB itself:

| Quantity      | Part                                         | Example                        | Comments |
| ------------- | -------                                      | -------                        | -------  |
| 1             | PS/2 Compatible Mouse with USB Connector     | [PS/2 compatible USB Mouse]    | Note that PS/2 compatibility is required. Look for mice from quality vendors like Logitech that come with a PS/2 adapter etc. |
| 1             | AVR programmer with 6-pin ISP interface      | [AVR Programmer]               |          |   


[DSUB9 Female Connector]: https://www.reichelt.de/de/en/d-sub-buchse-9-polig-gewinkelt-w-p-107-09-2-1-0-p293993.html?LANGUAGE=EN
[USB2 Type-A Female Connector]: https://www.reichelt.de/de/en/usb-panel-socket-series-a-angled-pcb-assembly-usb-aw-p22184.html
[PS/2 compatible USB Mouse]: https://www.amazon.de/gp/product/B002G3CJ4E/ref=ppx_yo_dt_b_asin_title_o02_s00
[AVR Programmer]: https://www.reichelt.de/de/en/usb-isp-programmer-for-all-avr-controllers-diamex-all-avr-p110345.html
[ATMega168PA-AU]: https://www.lcsc.com/product-detail/ATMEL-AVR_Microchip-Tech-ATMEGA168PA-AU_C8728.html

### Build instructions

_**Important note:** this board is designed to be used with PS/2 compatible USB mice. These are primarily old or special USB mice. Connecting a generic USB mouse that is not a PS/2 mouse may damage your Roland sampler._

TODO. Work in progress.

### Software programming instructions
Note: this is a description for DIY users. For experienced users, there are more efficient ways to program the atmega168pa.

**Prequisites:** the board is minimal and cannot be programmed through USB. It uses the AVR ISP 6-pin interface for that. These are the 2x3 pins at the top side of the board. These can be obtained pretty cheaply from Amazon or AliExpress.

1. Download and install the latest Arduino 1.8x IDE: https://www.arduino.cc/en/software
1. The board uses an atmega169pa-au. This is not a default Arduino board IC microcontroller, so we have to add the board from the [MiniCore project](https://github.com/MCUdude/MiniCore) in order to program the bootloader and the software to this microcontroller.
Start up Arduino IDE and go to File->Preferences. At the bottom, there is a list of board urls ("Additional Boards Manager URLs"). Add the following URL at the end of the list, it must be separated by a comma from the previous board url: https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json
1. Go to Tools->Boards->Board Manager. Search for MiniCore and press install.
1. Select Tools->Boards->MiniCore->Atmega168. Check the following settings:
    * Clock: external 16Mhz
    * BOD: BOD 2.7V
    * EEPROM: EEPROM retained
    * Compiler LTO: LTO disabled
    * Variant: 168P / 168PA
    * Bootloader: YES (UART0)
1. Connect the AVR ISP programmer to the ISP port on the board. Make sure you choose the correct orientation.
1. Select Tools->Burn Bootloader. Watch out for success messages. After that, the atmega168pa should have a bootloader.
1. Download the file https://github.com/bzeiss/synth-pcbs/blob/main/roland-sxxx/msx-mouse-adapter/arduino/msxmouse.ino and open it with the Arduino IDE.
1. Select Sketch->Upload using programmer. Watch out for success messages.

That's it. If that all went well, you'll have programmed the microcontroller and it should be ready for use.

### Compatibility

The following devices have been tested and seem to work well:
* Roland S-760

### Where can I get this?

The hardware design is open-source. It is designed to be assembled by the user in a DIY fashion. As not everyone is comfortable to solder SMD components, there are assembly instructions for JLCPCB in the repository so that JLCPCB may assemble the small SMD components for you. After that, only the USB connector as well as the DB9 connector are left to order and solder onto the preassembled board. This should be easy to do for everybody. If you are still hesistant to do all this yourself, you may contact me. I may have a few of those around.