When you open a blank file in the Arduino IDE, you get this template:

```cpp
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```

## `setup()`

The `setup()` function runs once when you press reset or power the board. This is where you:
- initialize a data pin with an LED
- initialize a data pin with a button
- initialize an array of LEDs with the FastLED library


## `loop()`

The `loop()` function runs over and over again forever. This is where you:
- read the state of a button
- set basic LEDs to on or off
- set addressable LED pixels to a color


## Example

Here's an example from the Arduino IDE: File -> Examples -> Basics -> Blink

```cpp
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  http://www.arduino.cc/en/Tutorial/Blink

*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
