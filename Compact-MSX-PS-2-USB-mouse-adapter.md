**Work in Progress**

This is a more compact version of the MSX PS/2-USB mouse adapter for Roland samplers. I have found this Arduino-based solution on the Internet in an [MSX forum](https://www.msx.org/forum/msx-talk/hardware/use-10eu-connect-modern-mouse-msx) along with [this page](http://www.plzi.com/aanta/s770.asp) and [this page](http://www.johanmeuwissen.nl/msx/images/d/da/Mouse.ino). In addition, there is a seller on ebay who seems to sell an adapter. However, I thought it would be more fun to build my own version of the hardware in a smaller size and SMD components. I want to stress that the actual design is not my own, I simply improved what it is available to suit my own preferences.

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

TODO. Work in progress.

### Build instructions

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
* Roland S-6760

### Where can I get this?

The hardware design is open-source. It is designed to be assembled by the user in a DIY fashion. As not everyone is comfortable to solder SMD components, there are assembly instructions for JLCPCB in the repository so that JLCPCB may assemble the small SMD components for you. After that, only the USB connector as well as the DB9 connector are left to order and solder onto the preassembled board. This should be easy to do for everybody. If you are still hesistant to do all this yourself, you may contact me. I may have a few of those around.