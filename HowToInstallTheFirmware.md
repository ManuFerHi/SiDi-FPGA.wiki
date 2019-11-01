# Firmware files #

https://github.com/mist-devel/mist-binaries/tree/master/firmware

The firmware comes in two formats:

  * **firmware.bin** is the raw binary of the firmware. This can be uploaded to the MIST board using special flashers
  * **firmware.upg** is the same firmware in a format suited for self-update via the on-screen-display (OSD)

These are required for the various ways to update the firmware. Three methods to do so exist:

  * Update via OSD: This is the easiest way and is recommanded. But this requires a working firmware to be already present
  * Update via Sam-BA: This requires a micro USB cable and is a little bit more tricky, but it even works if there's no working firmware present. This can thud be used for emergency flashing e.g. after an unsuccessful flash attempt.
  * Update via JTAG: This is the fastest approach but needs a special jtag interface. This is mainly used during development. But this can also be used for emergency flashing.

# Can i brick my MIST with this? #

No, with a flash update you cannot bring the MIST into a state where it cannot be flashed with a working firmware again. If you broke the firmware (by e.g. unplugging the board while flashing it) you can always use the Sam-Ba approach. No further hardware (besides a USB cable) is required for that.

# Updating the IO controller using the OSD #

The easiest way to update the IO controller is via the OSD menu of the Minimig or Atari/MIST core. This requires a working Minimig setup. In order to update via the OSD the following steps are required:

  1. Place the _firmware.upg_ on the SD card
  1. Boot into Minimig or Atari MIST
  1. Open the OSD (F12)
    * On the Minimig go into the Misc menu (press right key two times) and select "Firmware"
    * On the Atari/MIST select the Firmware & Core submenu
  1. Make sure the Version numbers displayed are the ones you want to flash
  1. Press _Update_ and select _Yes_
  1. The update will take about 5 seconds
  1. The new firmware will reboot automatically

# Updating the IO controller via SAM-BA under Windows #

Alternally the SAM.BA self programming capabilities of the AT91SAM7 based IO controller can be used. This does not require a working Minimig setup and can even be used to flash an IO controller with broken firmware after e.g. a failed update attempt or the like.

The following steps are necessary to update the MIST firmware under Windows:

  1. Install [Atmel SAM-BA for Windows](http://www.atmel.com/tools/ATMELSAM-BAIN-SYSTEMPROGRAMMER.aspx) on your PC
  1. Switch the board off and remove the SD card
  1. Close the JP1 jumper
    * on early dev boards: next to the three push buttons
    * on the series boards: next to the Atmel ARM controller
    * be careful not to confuse it with switch DIP 1 (which will have no effect)
    * on most boards JP1 is not wired - it needs to be bridged with a wire
  1. Switch the board on, wait 10 seconds and switch it off again. The SAM-BA boot loader is now installed
  1. Remove the jumper and connect the board to the PC using a USB cable
    * on early dev boards: use a normal cable connected to the square USB plug next to the three push buttons
    * on the series boards: use a micro usb cable connected to the micro usb power input (the PC will then also power the board)
  1. Power the board on. The PC should recognize the board and install install a COM port for it (it will display the COM port number)
  1. Start SAM.BA on the PC. Select the COM device and set board type to _at91sam7s256-ek_ as depicted below

![https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_samba1.jpg](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_samba1.jpg)

  1. Select _Connect_
  1. In the SAM-BA main screen under Scripts select _Erase_ _all_ _flash_ and hit the _Execute_ button

![https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_samba2.jpg](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_samba2.jpg)

  1. Select _yes_ when being asked if you want to unlock the flash regions
  1. Select the MIST firmware file _firmware.bin_ under _Send_ _File_ _Name_ and hit the _Send_ _File_ button
  1. The new firmware will now be flashed
  1. Say _No_ when being asked whether you want lock the involved flash regions
  1. Power the board off, disconnect the USB cable, insert the SD card
  1. Power the board on. The new firmware should load.

# Updating the IO controller via SAM-BA under Linux #

Some people have problems to get the Linux version of SAM-BA to work. Instead Sam\_I\_Am under Linux works fine. The firmware source archive comes with a matching Makefile entry. Install the SAM-BA boot loader as explained above in the Windows section. Then just type make flash\_sam to flash the new firmware. The installation of Sam\_I\_Am on a recent Ubuntu machine required some moving around of files which i don't exactly remember. If in doubt use the windows installer as explained above. [See this post for more information on using Sam_I_Am](http://www.atari-forum.com/viewtopic.php?f=101&t=29957&p=295905#p295905).

# Updating the IO controller in Windows 10 #

SAM-BA does not yet work with Win10, but the Linux method works by setting up a VirtualBox virtual machine and configuring it to access the physical USB port connected to the MiST. It should appear in the USB device list as "Atmel Corp. at91sam SAMBA bootloader". If successful the device should be visible in Linux; you can verify it by typing "dmesg | grep tty", and it shoud appear as something like "ttyACM0: USB ACM device". The rest of the process is identical to the Linux approach above.