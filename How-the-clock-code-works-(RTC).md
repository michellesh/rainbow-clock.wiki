This page will walk through all the parts of the code that have to do with the clock: tracking the hours, minutes and seconds, editing the time, and flashing the digits. The rest of the code, ie. code related to the LEDs or button, will be skipped on this page but covered on the other pages in this section.


## Clock code in `rainbow-clock.ino`

Here's all the clock-related code in the main `rainbow-clock.ino` file.

First include other files in this repository. `Clock.h` contains a clock class that's used to store the hour, minute, and second, and has functions like `isHourDigit1Visible()`
```cpp
#include "Clock.h"
```
*Note:* `.ino` files don't need to be included. All `.ino` files are automatically concatenated together into one big file when you compile.

Create the clock object.
```cpp
Clock c;
```

In the main loop, there are three clock related functions: `updateTimeFromRTC()`, which collects the hour and minute from the RTC library and stores it in the Clock class. `updateDigitVisibility()`, which controls flashing the digits while editing the time, and `updateColonVisibility()`, which controls flashing the colon.
```cpp
void loop() {
  // ...
  
  // Update the hour/minute variables via the RTC module
  c.updateTimeFromRTC();

  // Flash digits when setting the clock
  c.updateDigitVisibility();

  // Flash the colon every second when showing the time
  c.updateColonVisibility();

  // ...
}
```


## `Clock.h`
This class stores the hour, minute, and second variables, and contains functions that converts them into individual digits, and determines whether or not they are currently visible.

**Why do we need to store the hour/minute/second in a Clock class when we can get the hour minute and second directly from the RTC library?**
The short answer is because of edit mode. If we just showed whatever the RTC library said on the clock, while you are editing the time, the number you are editing might change while you are editing it. Then you'd have to go back and edit again! Boring! So we store separate hour and minute variables, and when we're editing, we're changing those variables. and when we're not editing, we keep them in sync with the RTC library.

**Why does it track seconds if it doesn't show seconds on the clock?**
It doesn't have to, but it does for one small reason: when you unplug the clock, the hour, minute and second are stored in the EEPROM. So that when you unplug the clock and plug it back in, it will load the exact same time, including seconds.

Start by defining global variables. The modes are defined as numbers, ie. mode 0, mode 1, mode 2, etc.
```cpp
// Modes
#define NUM_MODES 4           // 4 modes
#define SHOW_TIME 0           // Mode 0: show the current time
#define EDIT_HOUR 1           // Mode 1: set the hour digit
#define EDIT_MINUTE_DIGIT_1 2 // Mode 2: set the left minute digit
#define EDIT_MINUTE_DIGIT_2 3 // Mode 3: set the right minite digit
```

Here we define a day, month, and year, but these are actually irrelevant because they don't show up on the clock. The RTC library requires a day/month/year so here's a random one.
```cpp
// (The RTC library requires both time and date. Since the clock only tracks
// time, these values don't do anything.)
#define DAY 11
#define MONTH 8
#define YEAR 2023
```


```cpp
#define EDIT_TIME_FLASH_DURATION 300 // millseconds per flash when setting time
#define COLON_FLASH_DURATION 1000    // milliseconds per colon flash
```

The RTC object is stored directly on the clock object, because the functions in the clock object are the only functions that need to access the RTC functions, and keeping it private ensures that no other functions outside the Clock class will modify the RTC object, eg. change the time.
```cpp
// This class stores all clock-related data, and functions to access the
// individual digits and whether they are visible.
class Clock {

private:
  ESP32Time rtc;

  // ...
```

