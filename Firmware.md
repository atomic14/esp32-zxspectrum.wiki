See also [Software](https://github.com/atomic14/esp32-zxspectrum/wiki/Software#esp32-rainbow-loader)

**related repository:** [Firmware/Software](https://github.com/atomic14/esp32-zxspectrum) (this one, you're in it)

## Build

In order to build the firmware, you need:

- PlatformIO / [espressif 6.11](https://github.com/platformio/platform-espressif32/releases/tag/v6.11.0) [PINNED]
- ESP-IDF 5.4.1

### Known issues

- per [issue 12](https://github.com/atomic14/esp32-zxspectrum/issues/12)

  The project uses PlatformIO with espressif32 Arduino core 2.0.17; PlatformIO has dropped support / no longer intends to update this.

  The platform is perfectly stable and at the moment there is no hard requirement to update to a newer ESP-IDF (ESP32-S3 is fully supported including wifi and bluetooth (although neither of these are currently in use in the ZX Emulator project)). However, in the future it may be desirable to find a way forward here.


## Upload

You can upload new firmware to your ESP32 Rainbow using the PlatformIO IDE (Visual Studio Code), or [via the Firmware section on the website](https://esp32rainbow.com/firmware), which lists the currently released firmware versions.

➡️ [Upgrading the firmware section on main website](https://esp32rainbow.com/docs#firmware)
