# Introduction
The [BTC 5100C](https://geekhack.org/index.php?topic=84303.0) is a keyboard from the late 90s with dome with slider switches: it is known for its smooth key feel and tactility, and often referred to as the "poor man's Topre".

This repository contains a [QMK firmware](https://github.com/qmk/qmk_firmware) which reproduces the stock keyboard layout.
To use this firmware you will need to replace the keyboard's original MCU PCB with a new QMK compatible one: I personally used a [Teensy++ 2.0](https://www.pjrc.com/store/teensypp.html) and that's what I would recommend, but technically any QMK compatible MCU will do provided it has enough pins.

This build log will (hopefully) help you get QMK running on your own BTC 5100C.

*Some pictures are from [this Geekhack post](https://geekhack.org/index.php?topic=84303.0), thanks, mind_funeral!*

# Tools needed
* Phillips head screwdriver
* Desoldering tool (pump, wick, etc.)
* Soldering iron & solder wire

# Keyboard disassembly
The keyboard has six screws on the back which hold the plastic casing:
![](https://user-images.githubusercontent.com/5454041/58289869-0736d800-7db8-11e9-811e-931b8ea7753f.jpg)
After unscrewing them and removing the plastic casing the keyboard PCB and MCU PCB will be exposed.

Unplug the cable from the MCU and remove the grounding layer after unscrewing the the two screws which hold it to the keyboard PCB (the one on the left is not visible in the picture, but it should be there):
![](https://user-images.githubusercontent.com/5454041/58290136-ee7af200-7db8-11e9-8a02-da68b5d9604b.jpg)

# Desoldering the original MCU PCB
The original MCU PCB is held in place to the keyboard PCB by being soldered on two rows of male pin headers. To remove it you will need to desolder each pin by using a soldering iron and your preferred desoldering tool:
![](https://user-images.githubusercontent.com/5454041/58290926-bfb24b00-7dbb-11e9-8650-21e79b568892.jpg)
Patience will go a long way here: you will know if a pin is completely desoldered by wiggling it. After desoldering each pin pull the MCU PCB upwards and remove it:
![](https://user-images.githubusercontent.com/5454041/58291982-df4b7280-7dbf-11e9-992d-6e7e39e88324.jpg)

# Soldering the Teensy++ 2.0 in place
Flip the Teensy upside down, the bottom pin row should fit in the male pin header row on the keyboard PCB, then solder everything according to the [pinout on the readme](https://github.com/Wyse-/btc5100c-qmk#wiring).
Solder the upper row with some wires, except for the SL, CL and NL pins which go to LEDs: use resistors for those, I personally desoldered and recycled the ones from original MCU PCB. The final result should look something like this:
![](https://user-images.githubusercontent.com/5454041/58292995-f5f3c880-7dc3-11e9-9df1-ea33cf892eb0.jpg)

# Reassembling & flashing
Plug the mini USB cable into the Teensy and reassemble everything.

Refer to [Compiling](https://github.com/Wyse-/btc5100c-qmk#compiling) to compile the firmware and [Flashing](https://github.com/Wyse-/btc5100c-qmk#flashing) to flash the firmware on the Teensy (press Fn + Delete to get it into bootloader mode).