- [Code wont upload](#code-wont-upload)
- [Pixels are flipped upside down or backwards](#pixels-are-flipped-upside-down-or-backwards)


### Code wont upload

- Try a different USB cable
- Cycle power: Unplug and replug USB cable
- Click the reset button on ESP32


### ESP32 not appearing in "Port" menu in Arduino IDE

- The LEDs might be using too much power. Try disconnecting the LEDs from the board by opening the clock and disconnecting the plastic LED connector. Then unplug the USB from your computer and plug it back in. If this fixes it you might have uploaded code that was resulting in the LEDs using too much power, for example turning all the LEDs on white at full brightness. Try uploading new code that uses less power (eg. lower brightness, fewer LEDs on, or a lower power-consuming color like Red)

### Pixels are flipped upside down or backwards
