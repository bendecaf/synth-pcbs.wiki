_Please read the [disclaimer](https://github.com/bzeiss/synth-pcbs/wiki/Home) before consdering to use this._

This is a small adapter PCB for replacing the display for E-MU E4-series samplers (tested with E-MU E5000 Ultra). The ERM24064 is fully compatible to T6963 and is thus mostly a plug and play replacement. However, the contrast needs to be adjusted in order to work with EMU samplers. The adapter PCB provides control for the contrast and backlight through trim pots. Other than that, it's mostly a pass-through PCB and just a (maybe) nicer solution than integrating the trim pots in the wiring. The PCB is a result of pointers given in the E-MU Emulator IV User Group and Music Gear Display Retrofits on Facebook who had built this solution already (without a special adapter PCB).

Note that I absolutely cannot be held responsible for any damage this may cause for you. You'll use this at your own risk. I have created this for my own use and share this information and files free of charge for everyone to review and use.

### Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/140622465-648025d6-7280-4ff9-ab2a-16b66d254d23.jpg" height="450">
  <img src="https://user-images.githubusercontent.com/884834/140622466-67722e5e-4cb7-4f8b-89c5-db033e149091.jpg" height="450"><br/>
  <img src="https://user-images.githubusercontent.com/884834/140622463-ebeb6f7c-c56b-4a86-a782-2bc07c3ceff1.jpg" width="780"><br/>
  <img src="https://user-images.githubusercontent.com/884834/140622464-ed2cb3c7-4ca6-4c6f-815c-755506ca38a0.jpg" width="780">
</p>

### Schematic, Layout and Gerbers

- [Schematic](https://github.com/bzeiss/synth-pcbs/raw/main/emu-iv/ERM24064-adapter/erm24064-schematic.pdf)
- [PCB layout](https://github.com/bzeiss/synth-pcbs/raw/main/emu-iv/ERM24064-adapter/erm24064-pcblayout.pdf)
- [Gerber](https://github.com/bzeiss/synth-pcbs/blob/main/emu-iv/ERM24064-adapter/gerber/ERM24064-v1.0.zip)

### Bill of Materials

For assembling, the adapter PCB, you'll need the parts in the following table. You can order from an electronics shop in your region, but you'll easily find those parts also at mouser or digikey. The example URLs are just that, examples. The wattages of the examples might be too low. The trimpots in the URLs and images are slightly different from each other. I bought the parts that were available and didn't care for the exact same model.

| Quantity      | Label | Part                                                | Comments |
| ------------- | ------| -------                                             | -------- |
| 1             | RV1   | [Trimpot 9mm 10k Ohms (contrast)][trimpot_10k]      | Choose a sufficiently high wattage trimpot. Make sure it is adjusted to somewhere in the middle on first use. |
| 1             | RV2   | [Trimpot 9mm 1k Ohms (backlight)][trimpot_1k]       | Choose a sufficiently high wattage trimpot. Make sure it is adjusted to somewhere in the middle on first use. |
| 1             | J1    | [2x11 2.54mm pin socket][2by11_socket]              | |
| 1             | J2    | [2x10 2.54mm pin header (shrouded)][2by10 header]   | |

[trimpot_10k]: https://www.reichelt.de/einstellpotentiometer-liegend-10-kohm-9-mm-ca9pv10-10ka2020-p266604.html?LANGUAGE=EN
[trimpot_1k]: https://www.reichelt.de/einstellpotentiometer-liegend-1-0-kohm-9-mm-acp-9-l-1k-p110250.html?LANGUAGE=EN
[2by11_socket]: https://www.reichelt.de/buchsenleisten-2-54-mm-2x11-gerade-mpe-094-2-022-p119933.html?LANGUAGE=EN
[2by10 header]: https://www.reichelt.de/wannenstecker-20-pol-gerade-han-520-6324-p175352.html?LANGUAGE=EN

In addition, you'll need:
- a 240x64 ERM24064 T6963 compatible display. I get these from buydisplay: https://www.buydisplay.com/graphic-display/graphic-display-module?resolution=158
- The PCB itself. Use the [Gerber Zip file](https://github.com/bzeiss/synth-pcbs/raw/main/emu-iv/ERM24064-adapter/gerber/ERM24064-v1.0.zip) and order it from a PCB supplier of your choice. I usually use JLCPCB. If you haven't done this before, search youtube for keywords like "order pcb jlcpcb" or something similar. You can as well use any other supplier like PCBWay or OSH park. I suggest you try to find out the shipping costs involved and choose the cheapest one for your country. The quality is sufficient from any of them (as far as I know).

Equipment needed:
- Soldering iron
- Solder with flux core
- Optional: solder wick and flux in case you make mistakes in the soldering process.

### Build instructions
- Step 1: Assemble the parts as shown on the images. Make sure you don't solder anything the wrong way round. Use the images as reference.
- Step 2: Once the PCB is assembled, you plug in the 2x11 pin socket (J1) into the ERM24064 display as shown in the picture. The trimpots point downwards.
- Step 3: Unplug the sampler from power. Open the E4 sampler. Unplug the cable from the display and put it into the shrouded pin header. The red line points upwards. See picture. Don't permanently mount the display yet, but have it somewhere next to sampler or in your hands. Don't touch any contacts, solder joints etc.
- Step 4: Make sure both trimpots are adjusted to be somewhere in the middle to start with.
- Step 5: Turn on the sampler and test the display. Adjust the trimpots. Start with RV1 (contrast) and adjust it until you see the text clearly.
- Step 6: Adjust RC2 (backlight) and adjust it to your liking. However, make sure that the same contrast on the E4 is confiured to a useful setting when adjusting the trimpots (Master->Setup->Misc->Contrast=+0). As I'm not sure how much resistance there is on the actual display board, I suggest to have the backlight not fully turned on, but leave some amount of resistance on the trimpot.
- Step 7: If everything works, you can mount the new display. Remove the backlight connector of the old display from the mainboard (CN2 for Ultra mainboards). It's not needed when using the new display with the display adapter as the backlight receives its power and ground from the display connector. 
- Step 8: close the sampler again.

### Compatibility

This section needs your feedback. Feel free to add a compatibility confirmation if you have tested the PCB in your sampler.

| Device        | Compatible | Tested by                           | 
| ------------- | ---------- | ----------------------------------- | 
| E5000 Ultra   | Yes        | [bzeiss](https://github.com/bzeiss) |

### Where can I get this?

The project is open-source and DIY. You can therefore build your own adapter and even sell it if you want. If you don't want to build one for yourself and are located in the EU, you are welcome to contact me. I do sometimes have a few spare ones that I may decide to offer.
