External libraries are defined in the main [rainbow-clock.ino](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/rainbow-clock.ino) file.

```cpp
// External libraries
#include <EEPROM.h>    // Built in
#include <ESP32Time.h> // Arduino libraries manager
#include <FastLED.h>   // Arduino libraries manager
```

- [EEPROM](https://docs.arduino.cc/learn/built-in-libraries/eeprom): For reading and writing to the EEPROM, a memory whose values are kept when the board is powered off.
- [ESP32Time](https://github.com/fbiego/ESP32Time): For setting and retrieving internal RTC (Real Time Clock) time on ESP32 boards.
- [FastLED](https://github.com/FastLED/FastLED): For controlling addressable LEDs.

### How to install libraries from the Arduino libraries manager

1. Open the Arduino IDE and go to Tools -> Manage Libraries.
2. Search for "FastLED", click Install

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/e02e46e6-1c6a-46fd-9d78-f4e1c06c0f87">

3. Search for "ESP32Time", click Install

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/ee45729a-65e4-4d2a-9d85-9a335e99c395">


