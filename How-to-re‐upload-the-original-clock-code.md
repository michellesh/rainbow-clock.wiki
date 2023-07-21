## Steps

1. Go to https://github.com/michellesh/rainbow-clock

2. Click the green "Code" button -> Download ZIP 

<img width="695" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/043ad7cb-524d-4894-b251-bef12fcbef2a">

3. Open the file rainbow-clock/rainbow-clock.ino in the Arduino IDE
  
4. Make sure you set the right `START_PIXEL` according to if your grid's starting pixel is on the bottom left or top left in the file rainbow-clock/rainbow-clock.ino

```cpp
#define START_PIXEL LEDGrid::TOP_LEFT  // or LEDGrid::BOTTOM_LEFT
```

5. Connect the Arduino IDE to your clock's ESP32. Make sure your clock is plugged into a USB port on your computer. In the IDE, go to Tools -> Port -> `/dev/cu.SLAB_USBtoUART`

<img width="700" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/dd4c10e4-0c52-4d0b-88b8-1e01c1483b1e">

6. Click the upload button in the Arduino IDE. 