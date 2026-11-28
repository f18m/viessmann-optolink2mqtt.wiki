This page documents only one possible way to setup the HW part to get access to the Optolink interface.
There are other ways. E.g. you might find projects that integrated the whole Optolink reader in an ESP32 project.
This page documents my own Raspberry/SBC approach.

You will need two main parts:

- A small single-board computer (SBC) capable of running Python and exposing a USB-A port if you use the original Viessmann Optolink USB cable. A typical choice is a [Raspberry Pi](https://www.raspberrypi.com/products/raspberry-pi-5/); the author has also used an [OLinuXino A64](https://www.olimex.com/Products/OLinuXino/A64/A64-OLinuXino/) as a lower-cost alternative.
- An Optolink-to-USB cable, sometimes called also "Optolink r/w head". You can either:
  - buy the original Viessmann cable from a specialist vendor such as [Loebbe Shop](https://www.loebbeshop.de/), or
  - build a compatible cable yourself; more details are available from projects such as [MyVitotronicLogger](https://github.com/Ixtalo/MyVitotronicLogger) and the [Optolink Splitter project](https://github.com/philippoo66/optolink-splitter).

This page expands on the `Optolink-to-USB cable` part. I put here links that are interesting.

## 3D-Printed cases for the Optolink adapter:

* https://makerworld.com/it/models/2606263-esphome-optolink-3d-printed-case-for-viessmann?from=search#profileId-2876135
* https://makerworld.com/it/models/1567595-viessmann-optolink-esp8266-wemos-d1-mini-enclosure?from=search#profileId-1648098