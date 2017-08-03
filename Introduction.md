# In this wiki pages I document how I installed coreboot on a Lenovo Thinkpad T430.

The Thinkpad T430 uses two BIOS Chips, which are summarized to use one 12MB storage pool together.
The first chip is a 4MB MX25L3205D and the second chip is a 8MB MX25L6405D or protocol-compatible chip.
In my case the second chip was a [WIP], which is also documented on the github repo
[Coreboot-ThinkPads](https://github.com/bibanon/Coreboot-ThinkPads/wiki) 
who created a guide for a whitelist removal for the T430 and a guide on [how to flash the BIOS chips of the ThinkPad T/X60 and the Macbook 2,1](https://github.com/bibanon/Coreboot-ThinkPads/wiki/Hardware-Flashing-with-Raspberry-Pi)
that is compatible to the T430 and it's BIOS chips too since it also has SOIC8 chips.

Thanks at this point to [bibanon](https://github.com/bibanon) not just for these guides but also for giving me the knowledge that gave me the balls to try this project in the first place.