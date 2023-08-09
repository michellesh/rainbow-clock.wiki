This page will walk through all the parts of the code that have to do with reading and handling the button state. The rest of the code related to the LEDs, clock, or EEPROM functionality will be skipped on this page but covered on the other pages in this section.

- [Button code structure](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#button-code-structure)
- [button.ino](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#buttonino)
  - [`handleButtonState()`](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#handlebuttonstate)
    - [Read the signal from the button](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#read-the-signal-from-the-button)
    - [Handle a long press](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#handle-a-long-press)
    - [Handle a click](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#handle-a-click)
- [Button.h class](https://github.com/michellesh/rainbow-clock/wiki/How-the-button-code-works#buttonh-class)


## Button code structure

Include the Button.h class file in this repository.
```cpp
#include "Button.h"
```
*Note:* `.ino` files don't need to be included. All `.ino` files are automatically concatenated together into one big file when you compile.

Define the pin number the button is soldered to on the ESP32.
```cpp
// Button variables
#define BUTTON_PIN 15 // pin D15 on the ESP32
```

Create an instance of the button class named `button`, tell it the pin number we defined.
```cpp
Button button(BUTTON_PIN);
```

The `setupButton` function configures the specified pin to behave as an input.
```cpp
void setup() {
  // Tell the button object which pin to read from
  button.setupButton();

  // ...
}
```

On every iteration of the loop, the `handleButtonState` function reads the current state of the button and checks if a click or a long press has occurred, and if one has, it handles it by calling the necessary functions in the clock code. The code within the function is explained further below.
```cpp
void loop() {
  // ...
  
  // Read the button state from the pin and check for a click or a long press
  handleButtonState();

  // ...
}
```

## [button.ino](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/button.ino)

### `handleButtonState()`
Here's the whole function. We'll go through each piece next.
```cpp
void handleButtonState() {
  // Read the value from the data pin
  button.readState();

  if (button.longPressed()) {
    // Go to next mode when button is long pressed
    c.mode = (c.mode + 1) % NUM_MODES;
  }

  if (button.clicked()) {
    // Increment the digit according to which mode we're in
    if (c.mode == EDIT_HOUR) {
      c.hour++;
      c.hour %= 24;
    } else if (c.mode == EDIT_MINUTE_DIGIT_1) {
      c.minute += 10;
      c.minute %= 60;
    } else if (c.mode == EDIT_MINUTE_DIGIT_2) {
      c.minute++;
      if (c.minute % 10 == 0) {
        // If the minute wraps from 9 -> 10, it increments the left minute
        // digit, which was already set in the last edit mode, so subtract 10 to
        // keep the left minute digit the same
        c.minute -= 10;
      }
      c.minute %= 60;
    }

    if (c.mode != SHOW_TIME) {
      c.setNewTime(c.hour, c.minute);
    }
  }
}
```

#### Read the signal from the button

On the first line, `readState` is called, (a function defined on the Button class, and is explained further below) which reads the state of the button from the pin on the ESP32 and determines if a click or a long press occurred.
```cpp
button.readState();
```

#### Handle a long press
If a long press occurred, we go to the next mode. Long pressing over and over will continuously cycle through all 4 modes: `SHOW_TIME`, `EDIT_HOUR`, `EDIT_MINUTE_DIGIT_1`, `EDIT_MINUTE_DIGIT_2`. Then since 4 % 4 = 0, use `% NUM_MODES` to wrap back to 0 when we reach the last mode. 0 -> 1 -> 2 -> 3 -> 0 -> etc
```cpp
if (button.longPressed()) {
  // Go to next mode when button is long pressed
  c.mode = (c.mode + 1) % NUM_MODES;
}
```

#### Handle a click
If a click occurred, figure out which edit mode we're in. (If we're not in edit mode, it will run through all this code without anything happening.) In each `if` block, edit the digit: hour digit, left minute digit, etc. Then set that new time with `rtc.setTime`. 
```cpp
if (button.clicked()) {
  if (c.mode == EDIT_HOUR) {
    // ...
  } else if (c.mode == EDIT_MINUTE_DIGIT_1) {
    // ...
  } else if (c.mode == EDIT_MINUTE_DIGIT_2) {
    // ...
  }
  rtc.setTime(0, c.minute, c.hour, DAY, MONTH, YEAR);
}
```

Jumping in to what happens within one of the `if` blocks, increment the hour digit, then since 24 % 24 = 0, use `%= 24` to wrap back to 0 when reaching 24.
```cpp
if (c.mode == EDIT_HOUR) {
  c.hour++;
  c.hour %= 24;
} ...
```

The right minute digit is a bit special because once it wraps from 9 -> 10, the right minute digit will change from 9 -> 0 and the left minute digit will increase by 1. But we already set the left minute in the previous edit mode, so we want to keep it the same as it was. So every time we increment to a digit that is divisible by 10, subtract 10 to keep the left minute digit the same as it was.
```cpp
c.minute++;
if (c.minute % 10 == 0) {
  c.minute -= 10;
}
c.minute %= 60;
```

## [Button.h](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/Button.h) class

```cpp
#include "Timer.h"

#define LONG_PRESS_DURATION 2000 // Hold button for 2 seconds to long press

class Button {

private:
  int _pin;                         // Data pin on the ESP32
  bool _click = false;              // Sets to true when button is clicked
  bool _longPress = false;          // Sets to true when button is lock pressed
  bool _longPressTriggered = false; // Prevents a click from triggering when
                                    // lifting the button up after a long press
  int _prevState = BUTTON_UP;       // The state of the button in the last loop
  Timer _longPressTimer = {LONG_PRESS_DURATION}; // For timing a long press

public:
  static constexpr int BUTTON_DOWN = LOW;
  static constexpr int BUTTON_UP = HIGH;

  Button(int pin) { _pin = pin; }

  void setupButton() { pinMode(_pin, INPUT_PULLUP); }

  bool clicked() { return _click; }

  bool longPressed() { return _longPress; }

  void readState() {
    int state = digitalRead(_pin);
    _click = false;
    _longPress = false;

    if (state == BUTTON_DOWN && _prevState == BUTTON_UP) {
      // If the button is down and was previously up, start a timer
      _longPressTimer.reset();

    } else if (state == BUTTON_DOWN && _longPressTimer.complete()) {
      // If the button is down and the long press duration is reached,
      // a long press has occurred! Trigger the long press by setting the
      // `_longPress` variable to true. Also start the timer over.
      _longPress = true;
      _longPressTimer.reset();
      _longPressTriggered = true; // Set this to true until button is lifted

    } else if (state == BUTTON_UP && _prevState == BUTTON_DOWN) {
      // If the button is up and was previously down, either a click or a long
      // press occurred. Check if a long press already triggered by checking
      // `_longPressTriggered`, and if so, reset it back to default. If a long
      // press was not triggered, trigger a click by setting the `_click`
      // variable to true.
      if (_longPressTriggered) {
        _longPressTriggered = false;
      } else {
        _click = true;
      }
    }

    _prevState = state;
  }
};
```
