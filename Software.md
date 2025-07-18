## ESP32 Rainbow Loader

see also [Firmware](https://github.com/atomic14/esp32-zxspectrum/wiki/Firmware)

## ZX Spectrum emulator

- 48K
- 128K

### LOAD/SAVE

LOAD and SAVE currently will trigger attempts to access tape files. Z80 and SNA files can't be loaded by this method.

Tape loading is rudimentary at the moment. We don't handle any games that involve multi loading (eg load the first level from tape and then load later levels as required).

SAVE - won't do anything right now - but you can use the snapshot feature for that - just push the "boot" button and you'll get a special menu.

This area is under investigation for improvement.

### BASIC

(things specific to BASIC in emulators go here)

