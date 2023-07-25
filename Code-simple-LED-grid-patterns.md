- [Prerequisites](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#prerequisites)
- [Starting code](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#starting-code)
- [Static patterns](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#static-patterns)
  - [Turn on one LED](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#turn-on-one-led)
  - [Turn on a row of LEDs](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#turn-on-a-row-of-leds)
  - [Turn on every LED](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#turn-on-every-led)
  - [Make up your own colors](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#make-up-your-own-colors)
    - [RGB](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#rgb)
    - [HSV](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#hsv)
  - [Make a horizontal rainbow gradient](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#make-a-horizontal-rainbow-gradient)
- [Dynamic patterns (animating)](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#dynamic-patterns-animating)
  - [Make one LED blink](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#make-one-led-blink)
  - [Make a scrolling rainbow](https://github.com/michellesh/rainbow-clock/wiki/Code-a-simple-LED-grid-pattern#make-a-scrolling-rainbow)

## Prerequisites

- Arduino IDE installed
- FastLED library installed
- ESP32 board installed
- `LEDGrid.h`

## Starting code

Paste this code into your Arduino IDE. The rest of the examples on this page will assume that all of this surrounding code is present. The only part of the code that will change in the examples is what's contained in the `loop` function. You don't have to understand all this code to start coding some LED patterns.

```cpp
#include <FastLED.h>   // Arduino libraries manager

#include "LEDGrid.h"

#define LED_PIN 13                // pin D13 on the ESP32
#define WIDTH 16                  // number of pixels across
#define HEIGHT 5                  // number of pixels high
#define NUM_LEDS (WIDTH * HEIGHT) // total number of pixels

// Since this grid was originally a 16x16 grid that was cut into three 5x16
// sub-grids, each sub-grid has two possible LED arrangements. The first pixel
// will either be on the TOP_LEFT or BOTTOM_LEFT (looking at the front of the
// pixels). For diagrams and photos of the different arrangements go here:
// https://github.com/michellesh/rainbow-clock/wiki/LED-grid-layout
// Or you could just try both and see which one works! :)
#define START_PIXEL LEDGrid::TOP_LEFT

LEDGrid leds(WIDTH, HEIGHT, START_PIXEL);

void setup() {
  // Tell the FastLED library which pin to read from, to use the `leds` array,
  // and how many LEDs there are
  FastLED.addLeds<WS2812B, LED_PIN, GRB>(leds[0], NUM_LEDS);
}

void loop() {
  FastLED.clear(); // Set all LEDs to black

  // ... example code here ...

  FastLED.show(); // Tell FastLED to show your data
}
```

## Static patterns

### Turn on one LED

The following code sets a single pixel at the (x, y) coordinate (0, 0) to Red. `CRGB::Red` is one of many pre-defined colors in the FastLED library. [See the full list of FastLED predefined colors.](http://fastled.io/docs/struct_c_r_g_b.html)

```cpp
leds(0, 0) = CRGB::Red;
```

<img width="500" alt="one-pixel" src="https://github.com/michellesh/rainbow-clock/assets/1425027/0281b5b1-7f78-4808-84f8-c8644c8e9c8e" />


### Turn on a row of LEDs

The following code loops through every value of `x` from 0 to 16 (`WIDTH`) and sets the LED in row **2** at that coordinate to Red.

```cpp
for (int x = 0; x < WIDTH; x++) {
  leds(x, 2) = CRGB::Red;
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/cf245922-ac62-4168-9979-f20426238309" />


### Turn on every LED

```cpp
for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    leds(x, y) = CRGB::Red;
  }
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/f6b21f6f-af42-4a95-9084-b7508d157b7a" />


### Make up your own colors

In addition to predefined colors like `CRGB::Red`, FastLED also allows you to set colors using two color models: RGB, and HSV (aka HSL).

#### RGB

```
CRGB(red, green, blue)
```

`red`, `green`, and `blue` are values between 0-255. The following code sets all LEDs to the RGB color `(9, 105, 218)`

```cpp
for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    leds(x, y) = CRGB(9, 105, 218);
  }
}
```

#### HSV

```
CHSV(hue, saturation, value)
```

`hue`, `saturation`, and `value` are all numbers between 0-255, but an HSL color usually expresses saturation and value as a percentage 0-100. The following code sets all LEDs to the HSL color `(212, 92%, 45%)`. It converts `92%` and `45%` to values 0-255, eg. `92 * 255 / 100`

```cpp
for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    leds(x, y) = CHSV(212, 92 * 255 / 100, 45 * 255 / 100);
  }
}
```


### Make a horizontal rainbow gradient

```cpp
for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    int hue = map(x, 0, WIDTH, 0, 255);
    leds(x, y) = CHSV(hue, 100, 100);
  }
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/8f052db3-6316-44da-98a1-0fb1df97677e" />


## Dynamic patterns ("animating")

### Make one LED blink

Since this example calls `FastLED.show()` multiple times, it shows the entire `loop` function

```cpp
void loop() {
  FastLED.clear();

  leds(0, 0) = CRGB::Red;
  FastLED.show();
  delay(1000);

  leds(0, 0) = CRGB::Black;
  FastLED.show();
  delay(1000);
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/235bfde5-0a9b-436b-b5d2-b318376464c2" />



### Make a scrolling rainbow

```cpp
int sinBeat = beatsin8(30, 0, 255, 0, 0);                                                   

for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    int hue = map(x, 0, WIDTH, 0, 255);
    leds(x, y) = CHSV(sinBeat + hue, 255, 100);                                             
  }                                                                                         
}   
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/514f9724-fd37-4044-8060-56d11c6feec7" />



