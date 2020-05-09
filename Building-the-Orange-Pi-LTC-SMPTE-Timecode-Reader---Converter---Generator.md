This guide is designed as a walk through to assemble and configure a basic Orange Pi (opi) LTC SMPTE Timecode device by VanVught.  The project is listed here: [http://www.orangepi-dmx.org/orange-pi-smpte-timecode-ltc-reader-converter](http://www.orangepi-dmx.org/orange-pi-smpte-timecode-ltc-reader-converter).  The project is highly configurable and offers the ability to convert between many different types of timecode, however this guide will be simple enough not involve any soldering.  Following this guide, your Pi will be be able to receive timecode from the following (the source): 
* Beat Link Trigger
* Midi Time Code (MTC) (over RTP (ie network midi))
* Art-Net Time Code
* TC-Net
* Standalone generator

It'll be then be able to output the following formats:
* SMPTE Linear Time Code (LTC) (via the 1/8" jack on the expansion board)
* Midi Time Code (MTC) (over RTP (ie network midi))
* Art-Net Time Code

Physical MIDI and LTC input require a bit of soldering which won't be covered here.  Same goes for any of the displays, although they're just wires from the main pi board to the display, again soldering required.  Let's get started.  