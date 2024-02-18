_Please read the [disclaimer](https://github.com/bzeiss/synth-pcbs/wiki/Home) before consdering to use this._

This is an [RGBTOHDMI](https://github.com/hoglet67/RGBtoHDMI/wiki) DIN8 TTL buffer board for Roland samplers (tested with S-760 only so far!). It allows the direct connection of the DIN8 RGB connector to a Raspberry Pi Zero + [RGBTOHDMI 12-bit board/hat](https://github.com/hoglet67/RGBtoHDMI/wiki) by sandwiching the DIN8 TTL buffer board adapter in between. The DIN8 TTL buffer board is based on multiple sources:
* The Open Source [TTL Buffer Board](https://github.com/hoglet67/RGBtoHDMI/wiki/Bill-of-Materials-%28TTL-Buffer-Boards%29) from the RGBTOHDMI project. This Roland DIN8 TTL Buffer board is a direct derivative of those designs which essentially just rewires the outputs to a DIN8 connector.
* The [RGB wiring information that is provided by llamamusic](http://llamamusic.com/s50s550/DIY_page.html#Video). Check out this excellent website. It's an invaluable source of knowledge for those old devices.

Note that I absolutely cannot be held responsible for any damage this may cause for you. You'll use this at your own risk. I have created this for my own use and share this information and files free of charge for everyone to review and use.

# Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/153750054-efedbc22-f975-453c-b240-94504727fd9c.jpg" height="350">
  <img src="https://user-images.githubusercontent.com/884834/153750063-16d9826c-0525-41d1-b40a-fa6d46a23e97.jpg" height="350"><br/>
  <img src="https://user-images.githubusercontent.com/884834/153750060-0003b16c-2870-4f2c-b299-93feeb1d72b4.jpg" height="350">
  <img src="https://user-images.githubusercontent.com/884834/153750065-e881b5b4-3fcb-44f1-afd2-ddef91ca55e8.jpg" height="350"><br/>
  <img src="https://user-images.githubusercontent.com/884834/153750069-1f30190c-3aa9-477c-b060-53082bd4d0ee.jpg" height="350"><br/>
  <img src="https://user-images.githubusercontent.com/884834/153750075-1294925f-3f1b-4d59-a3e7-7ca091592250.jpg" height="450"><br/>
</p>

# Schematic, Layout and Gerbers
* [Schematic](https://github.com/bzeiss/synth-pcbs/files/8055391/rgbtohdmi_din8_ttl_adapter_schematic.pdf)
* [PCB Layout](https://user-images.githubusercontent.com/884834/153749985-0c3710ef-f11f-42cd-b643-b224e1107be1.jpg)
* [Gerber](https://github.com/bzeiss/synth-pcbs/raw/main/roland-sxxx/rgbtohdmi-din8-adapter/gerber/gerber.zip)

# Bill of Materials

Parts that are required for the assembly for the RGBTOHDMI DIN8 TTL Buffer Board. Examples are linked. The BOM is essentially the same as for the RGBTOHDMI TTL PC buffer board except for P4 which is replaced by the DIN8 J1.

In addition to the buffer board, you'll need also the following components:
* A Raspberry Pi Zero 1.3. It should be priced somewhere around 5-7 EUR. These might be hard to get during the component shortage. A Pi Zero WH should work as well. Pi Zero2 should be supported with more recent RGBTOHDMI releases as well. There is no advantage in using the more expensive Pi Zero variants though. Wifi and bluetooth aren't needed. Just be aware that to my knowledge all Pi Zero variants except for the Pi Zero WH don't have the GPIO pins soldered on. So you might have to get a GPIO pin header for the Pi Zero as well depending on the model that you buy.
* An RGBTOHDMI 12-Bit Board / hat for the Pi Zero. You can [build this yourself](https://github.com/hoglet67/RGBtoHDMI/wiki/Bill-of-Materials-%2812-Bit-Board%29) or buy it assembled from the [RGBTOHDMI sellers](https://github.com/hoglet67/RGBtoHDMI/wiki/Assembled-boards-for-sale) listed on the RGBTOHDMI project page. Note that these won't likely have this DIN8 TTL buffer board as it doesn't belong to the RGBTOHDMI project. It's something I have hacked together for my own use.

| Quantity      | Label     | Part                                                                                                    | Comments               |
| ------------- | ------    | -------                                                                                                 | -------                |
| 1             | C1        | [100nf 0805 Multilayer Ceramic Capacitor](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688)                                                                 | working voltage ≥ 10V  |
| 2             | RN1, RN2  | [Bourns 4605X-101-472LF 4K7 x 4 Resistor Network](https://www.mouser.de/ProductDetail/652-4605X-1LF-4.7K)                                                         |                        |
| 1             | U1        | [74LS245 TTL](https://www.mouser.de/ProductDetail/595-SN74LS245DW)	                                                                                      |                        |
| 1             | P1        | [Samtec SSW-106-02-T-D-RA 2x6 way 0.1" female right angle PCB Header](https://www.mouser.de/ProductDetail/200-SSW10602TDRA)                                     |                        |
| 1             | P2        | Pin Header 2.54mm 4 Pins                                                                                |                        |
| 1             | J1        | [TE Connectivity 5211511-1 Circlular DIN8 Connector](https://www.mouser.de/ProductDetail/571-5211511-1) | Rather pricey at mouser, possibly cheaper somewhere else |

# Build instructions

The build is straight-forward. Just solder the components according to the label. Two notes:
* For the resistor networks RN1 and RN2 the orientation matters! The resistor networks have a small arrow marker. The arrow must be soldered to the pin that is marked on the PCB as well. 
* Solder everything according to the pictures to the correct side of the PCB. 

# Usage instructions

**Please read this section carefully!**

* Please follow the [RGBtoHDMI Quick Start Guide](https://github.com/hoglet67/RGBtoHDMI/wiki/Quick-Start-Guide). While RGBtoHDMI will deliver stunning results, it's pretty powerful and not totally plug and play and it may behave differently depending on the display you use. You should absolutely expect to spend time reading the [RGBtoHDMI wiki](https://github.com/hoglet67/RGBtoHDMI/wiki/) and playing around with the RGBtoHDMI configuration in order to achieve the result you want.
* The Roland sampler must be configured to use NTSC in order for this to work properly. The S-760 setup mode can be accessed by pressing the Mode button while powering on. For other devices, you'll likely find information on this on http://llamamusic.com. If the device is configured to PAL, you'll likely have some jitter in the image.
* You'll need an RGBTOHDMI profile for Roland samplers. For S-760, I have created a profile that works fine for me. It may work for older Roland samplers as well. This profile is located [here](https://github.com/bzeiss/synth-pcbs/tree/main/roland-sxxx/rgbtohdmi-din8-adapter/profile). You'll need to copy the Roland_Sxx folder (including Default.txt and Roland_Sxx_60Hz.txt) to the sdcard folder "Profiles/6-12_BIT_RGB". Copy the file "profile_6-12_BIT_RGB.txt" to the sdcard root folder. The profile hasn't been tested on too many display devices yet, so results may vary.
* It's usually a good idea to use a smaller 4:3 aspect ratio surveillance display for this (I use this [Chinese TFT](https://www.amazon.de/gp/product/B074TCR261/)). These often report wrong resolutions to the device they are connected to. My display is detected with a resolution of 1280x800 by RGBtoHDMI while in reality it has a resolution of 1024x768. You need to make sure that the correct resolution is configured in the RGBtoHDMI menus in case the autodetection reports something wrong. Otherwise, you'll having multiple scalers working at the same time and the profile may not work properly (e.g. you may have borders at top/bottom or left/right).
* If the colors are somewhat dark, you should try to adjust the "Sampling" settings. For the colors to be correct, I have adjusted the Sample Mode to "9 Bits (Bits 0-2)". After that, you need to start the "Auto Calibrate Video Sampling" and save the configuration of that. Otherwise, the change of the sampling mode won't stick after a reboot. You must not do anything on the device while the calibration runs, it needs a static non-moving image to work on.

# Where can I get this?
The hardware design is open-source. It is designed to be assembled by the user in a DIY fashion. Though be aware that soldering SMD components may not be easy for everyone. I don't usually sell these.