This page will walk through all the parts of the code that have to do with LEDs. The rest of the code related to the clock, button, or EEPROM functionality will be skipped.

- [LED code in rainbow-clock.ino](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#led-code-in-rainbow-clockino)
- [leds.ino](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#ledsino)
  - [`setClockLEDs`](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#setclockleds): Check if each of the 4 clock digits is flashed on, if so call `setDigitLEDs`.
  - [`setDigitLEDs`](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#setdigitleds): Set the 3x5 pixels of one digit to on.
  - [`getColor`](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#getcolor): Map the current column to a color of the rainbow.
  - [`setColonLEDs`](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#setcolonleds): If the colon is flashed on, set those 2 LEDs to white.
- [LEDGrid.h class](https://github.com/michellesh/rainbow-clock/wiki/How-the-LED-code-works-(FastLED)#ledgridh-class)


## LED code in [rainbow-clock.ino](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/rainbow-clock.ino)

```cpp
#include <FastLED.h>   // Arduino libraries manager

#include "Digit.h" // Pixel arrangements for the numbers 0-9
#include "LEDGrid.h"

// LED variables
#define LED_PIN 13                // pin D13 on the ESP32
#define BRIGHTNESS 200            // 0-255
#define WIDTH 16                  // number of pixels across
#define HEIGHT 5                  // number of pixels high
#define NUM_LEDS (WIDTH * HEIGHT) // total number of pixels

#define START_PIXEL LEDGrid::TOP_LEFT

LEDGrid leds(WIDTH, HEIGHT, START_PIXEL);

void setup() {
  // Tell the FastLED library which pin to read from, to use the `leds` array,
  // and how many LEDs there are
  FastLED.addLeds<WS2812B, LED_PIN, GRB>(leds[0], NUM_LEDS);
}

void loop() {
  // Set all LEDs to black
  FastLED.clear();

  // Set the LED pixels to rainbow colored digits
  setClockLEDs();

  // Tell the FastLED library to show your data
  FastLED.show();
}
```

## [leds.ino](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/leds.ino)

### `setClockLEDs`

This function goes through each of the four digits on the clock, checks if the digit is hidden (a digit is hidden sometimes when it is flashing in edit mode), and if it's not hidden, calls the next function `setDigitLEDs` which shows the right LEDs to display the digit.

```cpp
void setClockLEDs() {                                                                       
  // Also hide the left hour digit if it's zero, ie. show 5:00 instead of 05:00             
  if (c.hourDigit1 != 0 && (c.mode != EDIT_HOUR || !c.hideDigit)) {
    setDigitLEDs(c.hourDigit1, DIGIT_1_COLUMN);
  }
  if (c.mode != EDIT_HOUR || !c.hideDigit) {
    setDigitLEDs(c.hourDigit2, DIGIT_2_COLUMN);
  }
  if (c.mode != EDIT_MINUTE_DIGIT_1 || !c.hideDigit) {
    setDigitLEDs(c.minuteDigit1, DIGIT_3_COLUMN);
  }
  if (c.mode != EDIT_MINUTE_DIGIT_2 || !c.hideDigit) {
    setDigitLEDs(c.minuteDigit2, DIGIT_4_COLUMN);
  }
  setColonLEDs();
}
```

### `setDigitLEDs`

```cpp
void setDigitLEDs(int digit, int startColumn) {
  // Get a 3x5 mapping of which pixels to display for this digit                            
  Digit d = digits[digit];

  // Loop through this 3x5 array pixels and set the LEDs                                    
  for (int x = 0; x < DIGIT_WIDTH; x++) {                                                   
    for (int y = 0; y < DIGIT_HEIGHT; y++) {                                                
      // The pixels array tells us to show this LED or set it to Black                      
      if (d.showPixel(x, y)) {
        leds(startColumn + x, y) = getColor(startColumn + x);                               
      } else {
        leds(startColumn + x, y) = CRGB::Black;
      }                                                                                     
    }
  }
}                                                                                           
```

### `getColor`

Get a color of the rainbow according to which column we're on. Map the current column 0 -> 16 to a hue 0 -> 255 

```cpp
CHSV getColor(int column) {                                      
  int hue = map(column, 0, WIDTH, 255, 0);
  return CHSV(hue, 255, BRIGHTNESS);                                                        
}
```

### `setColonLEDs`

If the colon is flashed on, set those two LEDs to white.

```cpp
void setColonLEDs() {
  if (!c.hideColon) {
    leds(COLON_COLUMN, 1) = CHSV(0, 0, BRIGHTNESS); // White
    leds(COLON_COLUMN, 3) = CHSV(0, 0, BRIGHTNESS); // White
  }
}
```

## [LEDGrid.h](https://github.com/michellesh/rainbow-clock/blob/main/rainbow-clock/LEDGrid.h) class

```cpp
class LEDGrid {
private:
  int _width;
  int _height;
  int _startPixel = BOTTOM_LEFT;
  CRGB *_leds;

public:
  static constexpr int BOTTOM_LEFT = 0;
  static constexpr int TOP_LEFT = 1;

  LEDGrid(int width, int height, int startPixel) {
    _width = width;
    _height = height;
    _startPixel = startPixel;
    _leds = new CRGB[_width * _height];
  }

  struct CRGB *operator[](int i) {
    return (&_leds[i]);
  }

  struct CRGB &operator()(int x, int y) {
    return _leds[getIndex(x, y)];
  }

  int getIndex(int x, int y) {
    // convert a x, y coordinates (row and column) to an index on the
    // one-dimensional array that snakes back and forth on the grid
    switch (_startPixel) {
    case BOTTOM_LEFT:
      if (y % 2 == 0) {
        return y * _width + x;
      } else {
        return y * _width + (_width - x - 1); 
      }   
    case TOP_LEFT:
      if (y % 2 == 0) {
        return (_height - y - 1) * _width + x;
      } else {
        return (_height - y - 1) * _width + (_width - x - 1); 
      }   
    }   
  }
};
```