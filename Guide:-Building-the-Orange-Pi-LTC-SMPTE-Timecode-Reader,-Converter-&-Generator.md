This guide is designed as a walk through to assemble and configure a basic Orange Pi (opi) LTC SMPTE Timecode device by `@VanVught`.  The project in all it's glory is listed here: [http://www.orangepi-dmx.org/orange-pi-smpte-timecode-ltc-reader-converter](http://www.orangepi-dmx.org/orange-pi-smpte-timecode-ltc-reader-converter).  It is highly configurable and offers the ability to convert between many different types of timecode, however this guide is tailored to be simple enough not involve any soldering.  Following this guide, your Pi will be be able to receive timecode from the following sources: 
* Beat Link Trigger
* TC-Net
* Midi Time Code (MTC) (over RTP (ie network midi))
* Art-Net Time Code
* Standalone generator (controlled via OSC or even MA2 integration)

It'll be then be able to output the following formats:
* SMPTE Linear Time Code (LTC) (via the 1/8" jack on the expansion board)
* Midi Time Code (MTC) (over RTP (ie network midi))
* Art-Net Time Code

Physical MIDI and LTC input require a bit of soldering which won't be covered here.  Same goes for any of the displays, although they're just wires from the main pi board to the display, again soldering required.  Let's get started.  

### You will need:
* Orange Pi Zero (LTS 256MB is recommended)
* Expansion board
* Enclosure

Ali Express offers the above as a package from the manufacturer: https://www.aliexpress.com/item/4000072976827.html
* minimum 4GB microSD card (only required to setup the opi.  You will need to remove it afterwards.)
* Power supply or micro USB cable (the opi draws less than 500mA so you can power it off a USB port)
* Optional: If you're feeling brave, you can easily wire in an oled screen like this one with 4 wires: https://www.aliexpress.com/item/32896971385.html to your opi for some status.


***

### Assembly
1. The opi comes out of the package with the expansion header already soldered on.  You can go ahead and plug the expansion board onto this header.  From there you can place the entire unit inside the enclosure and screw it shut.  If you plan on connecting that oled screen, I suggest you wait until everything is working.  In this case, just use one or two screws to keep the enclosure together. 
2. Head on over to `@vanvught`'s git page to grab the uboot and ltc firmware: https://github.com/vanvught/h3dmx512-zip
Scroll down to U-Boot Orange Pi Zero: uboot-orangpi_zero.zip and download the zip.  You'll also need to scroll a bit further down to get the latest firmware build: LTC SMPTE Timecode Reader / Writer / Generator {zip} {Orange Pi Zero}.
3. The opi is controlled via a Java applet.  Make sure you have java installed on your computer.  Download the [RemoteConfigUI.jar](https://github.com/vanvught/h3dmx512-zip/blob/master/RemoteConfigUI.jar) file from the list of files on that page as well.
4. Head over to https://www.balena.io/etcher/ and download the latest copy of etcher.  Go ahead and install it.
5. Pop your SD card in.  Etcher will format it, so make sure you back up any important files.
6. Unzip both zip files into their own folders.  Drag the uboot-orangpi_zero.img file into Etcher and hit Flash.
7. rename the orangepi_zero.uImage.gz to uImage and copy this on to the SD card. Be sure you even remove the .gz extension.  If you don't see the SD card, Etcher might've ejected it for you automatically.  Don't forget to safely eject the card before you pull it out.
8. Go ahead and pop the uSD card in the opi.  Plug in an Ethernet cable and finally usb power.  

9. You'll see both lights on the Ethernet flash as well as a solid green (power) and flashing red (status).  Hang tight as it copies the data off the card onto the opi.
10. At this point, launch the RemoteConfigUI.jar applet and you should see the opi show up as LTC TimeCode 1.  If this is the case, you can disconnect the usb and pull the uSD out.  You shouldn't need it anymore as the firmware and config is stored on the opi.  If you put the uSD back in, it'll overwrite any existing config you might have.  Firmware updates and configuration are done through the RemoteConfigUI.

**That's it!**

* Bonus: If you were wondering how to wire in that oled I2C display, the display will have 4 terminals: VCC, GND, SCL/SCK & SDA.  According to the diagram on [this page](http://www.orangepi-dmx.org/orange-pi-dmx512-rdm/gpio-header), pin 1 is the pin with the little square pad.  