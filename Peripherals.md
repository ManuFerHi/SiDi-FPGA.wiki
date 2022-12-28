# What peripherals are supported? #

The SiDi currently supports:

  * Power supply 5V
  * USB keyboards
  * USB mouse
  * DB9 Atari joysticks (only for MiSTica)
  * MicroSD cards
  * VGA screens and TVs with SCART or Component input
  * Speakers
  * USB joysticks/gamepads
  * MIDI addons
  * Wifi addons
  * Audio sources connected to audio inputs (e.g. real tape players, Arduino, etc.)

# Power supply #

The board is powered via micro USB or barrel plug. The board draws ca. 300mA/5V. Additional power is required for attached peripherals. A total of 400mA is sufficient. The board can thus easily be powered from any PC USB port (providing 500mA) or standard USB phone charger (providing 1200mA). It is recommended 1A PSU minimum.

# USB keyboards #

A USB keyboard for SiDi needs to support the so-called "USB HID Boot mode". This is a simplified mode of communication with the keyboard mainly intended to be used when controlling the BIOS of a PC via USB keyboard. All USB keyboards tested so far support this and work properly on the SiDi. This includes the keyboard part of all wireless keyboard mouse combos tested so far.

# USB mouse #

SiDi supports standard USB mice. Most simple mice tested so far work fine. Very few mice have been reported not to work. Also the mouse part in some wireless keyboard mouse combos doesn't work properly. If in doubt use a simple wheel mouse of a well-known brand.

Only one mouse is presented to the system. If more than one mouse is connected they all drive the system mouse. From the embedded systems view (Atari ST / Amiga) only one mouse is connected. E.g. it's currently not possible to play two player dual-mouse games like Lemmings or The Settlers for the Amiga this way.

# Wireless USB keyboard/mouse combos #

Most combo devices also work. A device know to work well is the [Logitech K400](http://www.logitech.com/de-de/product/wireless-touch-keyboard-k400-business?crid=656). The touchpad of a [Rii mini wireless](http://www.riitek.com/en/product-detail-424.html) also works.

These wireless combo devices are known to work:

| **Brand** | **Description** | **Image** |
|:----------|:----------------|:----------|
| Logitech  | K400 and K400r  | [Image](http://imgur.com/HqIGIjD.jpg) |
| Rapoo     | E2000P and 8000 | [image](http://imgur.com/r7sbwDA.jpg)|

# Classic joysticks (only for MiSTica) #

Two classic C64/Atari/Amiga style joysticks with standard DB9 connector are fully supported. Two fire buttons are also supported on systems that support this. The joystick ports are provided with up to 100mA each so that auto fire functions and LEDs are supposed to work as expected.

Not supported on these ports are mice (Atari ST nor Amiga mice), light guns or analog paddles.

# USB joysticks and gamepads #

USB joysticks and gamepads are not trivial to connect. The status reports they send vary from device to device. The SiDi firmware supports many of them, but not all. Chances are better with cheap and/or simple devices.

### USB controllers known to work ###
This list is not exhaustive, but should give you an idea of which controllers work:

| **Brand** | **Description** | **Image** |
|:----------|:----------------|:----------|
| iBuffalo  | 'SNES' classic controller | [image](http://i.imgur.com/CUBgkJK.jpg)|
| iBuffalo  | 'Famicom' classic controller | [image](http://i.imgur.com/BOoicBv.jpg) |
| Retro-bit | 'SEGA Saturn Control Pad' |
| Retroflag | 'Classic SNES USB Controller-U' |
| Retrolink | 'NES' gamepad replica (rectangular case) |           |
| Retrolink | 'GameCube' gamepad replica|           |
| Retrolink | 'N64' gamepad replica | [image](http://i.imgur.com/hYIIym0.jpg)   |
| Retrolink | 'Atari2600' joystick replica |           |
| SEGA      | 'Astro City Arcade Stick' |
| Speedlink | Competition Pro USB |           |
| (unbranded) | Cheap SNES gamepad | [image ](http://i.imgur.com/YvuZpqk.jpg)|

The N64 gamepad replica can act as an analog joystick.


## USB vs. Atari style joysticks using more than two joysticks ##

A real Atari ST has two Atari style joystick ports. Port 0 is used for the mouse and port 1 is used for the joystick. If two joysticks are required the user has to unplug the mouse and use a second joystick in port 0.

The SiDi board also has two such connectors. We call them the "physical joystick ports". Since the mouse is connected via USB to the SiDi both physical ports can be used for classic Atari style joysticks.

If you connect a classic Atari joystick to physical port 1 you can play single-player games. If you instead connect a USB joystick you can also play single-player games.

If you connect two USB joysticks or one USB joystick and one classic Atari joystick to physical port 1 you can play two-player games. The USB joystick will then become the "primary" joystick.

If you plug more than two joysticks the additional ones behave like they were connected via a Gauntlet II compatible multiplayer adaptor.

# SD cards #

Standard form factor classic SD cards (<= 2GB) as well as SDHC cards (> 2GB) are supported. The use of a 1GB card of a well-known brand is recommended.

The card has to be FAT formatted. If in doubt use a Windows PC or even better a device like a digital camera to format the card.
SD cards > 32GB can be used with FAT32 file system, formatted with utilities like [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/) or similar.

# VGA screens #

The video timing on the VGA output depends on the core being used (Atari ST / Amiga / whatever) and the compatibility varies from core to core and from screen to screen. Some of the classic TV video modes (e.g. the Atari ST color video modes) use a screen refresh rate that's outside the VGA standard although many screens can display it, anyway.

For further information read e.g. the video section in HowTheAtariStCoreWorks.


# Speakers #

Any type of active PC speakers with built-in amplifier should be fine.