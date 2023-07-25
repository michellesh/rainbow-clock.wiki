- [Prerequisites](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#prerequisites)
- [Starting code](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#starting-code)
  - [Loop structure](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#loop-structure)
- [Static patterns](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#static-patterns)
  - [Turn on one LED](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#turn-on-one-led)
  - [Turn on a row of LEDs](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#turn-on-a-row-of-leds)
  - [Turn on every LED](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#turn-on-every-led)
  - [Make up your own colors](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#make-up-your-own-colors)
    - [RGB](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#rgb)
    - [HSV](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#hsv)
  - [Make a horizontal rainbow gradient](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#make-a-horizontal-rainbow-gradient)
- [Dynamic patterns](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#dynamic-patterns)
  - [Make one LED blink](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#make-one-led-blink)
  - [Make a scrolling rainbow](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#make-a-scrolling-rainbow)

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

### Loop structure

Most of the time the LED code I write uses this structure in the `loop()` function: 
1. clear all the LEDs
2. run code to compute what the LEDs look like on one iteration
3. tell FastLED to send that data to the physical LEDs

```cpp
void loop() {
  FastLED.clear(); // Set all LEDs to black

  // ... code here ...

  FastLED.show(); // Tell FastLED to show your data
}
```

Assume this loop structure in all the following examples unless otherwise specified.

## Static patterns

### Turn on one LED

```cpp
leds(0, 0) = CRGB::Red;
```

<img width="500" alt="one-pixel" src="https://github.com/michellesh/rainbow-clock/assets/1425027/0281b5b1-7f78-4808-84f8-c8644c8e9c8e" />

This code sets a single pixel at the (x, y) coordinate (0, 0) to Red. `CRGB::Red` is one of many pre-defined colors in the FastLED library. [See the full list of FastLED predefined colors.](http://fastled.io/docs/struct_c_r_g_b.html)


### Turn on a row of LEDs

```cpp
for (int x = 0; x < WIDTH; x++) {
  leds(x, 2) = CRGB::Red;
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/cf245922-ac62-4168-9979-f20426238309" />

This code loops through every value of `x` from 0 to `WIDTH` (which is 16) and sets the LED in row **2** at that coordinate to Red.


### Turn on every LED

```cpp
for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    leds(x, y) = CRGB::Red;
  }
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/f6b21f6f-af42-4a95-9084-b7508d157b7a" />

This one still loops through every value of x, and for each value of x, loop through every value of y from 0 to `HEIGHT` (which is 5)


### Make up your own colors

In addition to predefined colors like `CRGB::Red`, FastLED also allows you to set colors using two color models: RGB, and HSV (aka HSL). FastLED refers to each as `CRGB` ([CRGB documentation](http://fastled.io/docs/struct_c_r_g_b.html)) and `CHSV` ([CHSV documentation](http://fastled.io/docs/struct_c_h_s_v.html)).

#### RGB

```cpp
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

```cpp
CHSV(hue, saturation, value)
```

`hue`, `saturation`, and `value` are all numbers between 0-255, but an HSL color usually expresses saturation and value as a percentage 0-100. The following code sets all LEDs to the HSL color `(212, 92%, 45%)`. It converts `92%` and `45%` to values in the 0-255 range, eg. `92 * 255 / 100`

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
    leds(x, y) = CHSV(hue, 255, 255);
  }
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/8f052db3-6316-44da-98a1-0fb1df97677e" />

#### How it works

This one sets each pixel to a custom `CHSV` color instead of a pre-defined color like Red. The HSV color model takes the arguments `(hue, saturation, value)`. Here, we calculate the `hue` as a function of `x`. We do this with the `map()` function.

#### `map()`

```cpp
map(value, fromLow, fromHigh, toLow, toHigh)
```

The Arduino `map()` function is a handy [built-in Arduino function](https://www.arduino.cc/reference/en/language/functions/math/map/) that lets you convert a number in a range to a different range.

```cpp
int hue = map(x, 0, WIDTH, 0, 255);
```

Here, we're mapping the `x` value from it's range 0-16 (`WIDTH`) to the range of `hue` 0-255. `saturation` and `value` are both at their max of 255.


## Dynamic patterns

### Make one LED blink

_NOTE_ This is the only example that shows the entire `loop()` function. It calls `FastLED.show()` multiple times, so it departs from the loop structure of `FastLED.clear()` -> (code) -> `FastLED.show()` used everywhere else in this file.

```cpp
void loop() {
  FastLED.clear();          // Turn all LEDs black

  leds(0, 0) = CRGB::Red;   // Set the pixel to Red
  FastLED.show();           // Tell FastLED to show your data
  delay(1000);              // Wait 1 second (1000 milliseconds)

  leds(0, 0) = CRGB::Black; // Turn the pixel off
  FastLED.show();           // Tell FastLED to show your data
  delay(1000);              // Wait 1 second (1000 milliseconds)
}
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/235bfde5-0a9b-436b-b5d2-b318376464c2" />

This uses the `delay()` function to pause for one second between turning the LED on and off.

#### `delay()`

```cpp
delay(milliseconds)
```

The [Arduino built-in delay function](https://www.arduino.cc/reference/en/language/functions/time/delay/) pauses the program for a specified number of milliseconds before running the next line of code.



### Make a scrolling rainbow

Going back to our original [loop structure](https://github.com/michellesh/rainbow-clock/wiki/Code-simple-LED-grid-patterns#loop-structure):

```cpp
int sinBeat = beatsin8(30, 0, 255);   // 30 beats per minute, range 0-255

for (int x = 0; x < WIDTH; x++) {
  for (int y = 0; y < HEIGHT; y++) {
    int hue = map(x, 0, WIDTH, 0, 255);  // map the current x from 0-WIDTH to a hue in the range 0-255
    leds(x, y) = CHSV(sinBeat + hue, 255, 255);  // add a sine wave to hue to make it oscillate
  }                                                                                         
}   
```

<img width="500" alt="row-of-pixels" src="https://github.com/michellesh/rainbow-clock/assets/1425027/514f9724-fd37-4044-8060-56d11c6feec7" />


#### `beatsin8()`

```cpp
int sinBeat = beatsin8(30, 0, 255);   // 30 beats per minute, range 0-255 
```

The `beatsin8` function is a [FastLED beat generator](https://github.com/FastLED/FastLED/blob/master/src/lib8tion.h#L353-L367) which returns a sine wave in a specified Beats Per Minute, and with a specified low and high range for the output. The `8` stands for an 8-bit value so the number can range from as low as 0 to as high as 255. The range of a hue is also 0-255 so we will utilize that whole range.


#### 8-bit integers

```cpp
CHSV(sinBeat + hue, 255, 255);
```

Let's talk about why this `sinBeat + hue` part works. 
- The `sinBeat` variable we've already defined as a number oscillating in the range 0-255
- The `hue` variable is calculated as a function of `x` and converted to a number in the range 0-255. So when `x` is 2, `hue` is 32 ([red-ish-orange](https://colorpicker.me/#ff8800)) 
- The sum `sinBeat + hue` is passed into the first argument of the `CHSV` function. According to the [documentation](http://fastled.io/docs/struct_c_h_s_v.html) the first argument, the hue, is a `uint8_t` - an 8-bit number from 0-255. So what happens if we pass in 256? It will wrap around to the beginning and turn into 0. This will always happen when you set any `uint8_t` variable to 256. Similarly 257 will be 1, 258 will be 2, etc.
- For example: when `x` is 2, `hue` is 32 ([red-ish-orange](https://colorpicker.me/#ff8800)), then add `sinBeat` which oscillates between 0-255, making the sum oscillate between 32-287, but 287 wraps around to 32.







