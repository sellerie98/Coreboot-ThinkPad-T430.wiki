# Preparation
1. Disassemble your ThinkPad completely. The BIOS chips are on the inner side of the motherboard
(the side the CPU is on), which makes you need to remove the complete casing cage around it to be able to reach them.

2. Setup your Raspberry Pi to run a Linux distro, I used [Raspbian from the Raspberry Pi website](https://www.raspberrypi.org/downloads/raspbian/), the packages listed on the requirements page and install flashrom. In case you Raspbian, you need to download and compile flashrom yourself like it is written on the wiki page of flashrom (linked on the [requirements page under Software](https://github.com/sellerie98/Coreboot-T430/wiki/Requirements#software)), but that takes a few minutes at max.
 
3. Connect the clamp to the RaspberryPi accordingly. It is safe to use the [pin layout of bibanon's guide](https://github.com/bibanon/Coreboot-ThinkPads/wiki/Hardware-Flashing-with-Raspberry-Pi#pomona-clip-pinout), but the picture shows the small GPIO layout. You can use the same pins on the big layout, when chosing them relative from the left (outer) side only.
Check the [chip documentation](http://www.macronix.com/Lists/Datasheet/Attachments/4978/MX25L6405D,%203V,%2064Mb,%20v1.5.pdf) once again before connecting the clamp to make sure you got everything right. For orientation there is a small hole on the top side of the chip that marks the position of pin one.
The other positions should also be marked with small numbers on the mainboard itself.