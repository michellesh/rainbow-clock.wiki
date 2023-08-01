In order to start writing code for the Rainbow Clock, you'll need to set up your computer. **You'll need to complete all 4 steps below:**

1. [**Download and install the Arduino IDE**](#Download-and-install-the-Arduino-IDE)
2. [**Install the ESP32 board within the Arduino IDE**]()
3. [**Install libraries (FastLED and ESP32Time) with Arduino IDE**]()
4. [**Test uploading code to the Rainbow Clock's ESP32**]()


## Download and install the Arduino IDE

Arduino IDE has two versions, Arduino IDE 2 and Legacy IDE (1.8.X). I recommend the newer version because it's nicer and fancier! But the newer one does have operating system requirements, so the old version is great too if your operating system is too outdated for the new one.
 
- [Arduino IDE 2 software download page](https://www.arduino.cc/en/software#future-version-of-the-arduino-ide) (recommended!)
  - Also if you want: [Arduino's step-by-step guide on downloading and installing Arduino IDE 2!](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing)
- [Legacy IDE (1.8.X) software download page](https://www.arduino.cc/en/software#legacy-ide-18x)


 

## Install the ESP32 board within the Arduino IDE

Now that you have the Arduino IDE, you'll need to install the ESP32 board within the IDE. The IDE comes ready to upload code to Arduino boards, but the ESP32 board needs to be added separately.

- [Installing ESP32 Board in Arduino IDE 2](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/)
- [Installing ESP32 Board in Arduino IDE 1](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)




## Install libraries (FastLED and ESP32Time) from the Arduino libraries manager

1. Open the Arduino IDE and go to `Tools -> Manage Libraries`.
2. Search for "FastLED", click Install

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/e02e46e6-1c6a-46fd-9d78-f4e1c06c0f87">

3. Search for "ESP32Time", click Install

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/ee45729a-65e4-4d2a-9d85-9a335e99c395">


## Test uploading code to the Rainbow Clock's ESP32

### Get the code

In the Arduino IDE, open a new file, and paste the following. (Delete the starter code that pre-filled in the new file.)

```cpp
void setup() {
  Serial.begin(9600);
  delay(500);
}

void loop() {
  Serial.println("hello world!");
  delay(1000);
}
```


### Select the ESP32 board type

`Tools -> Board -> ESP32 Dev Module`

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/50d0964a-7ebc-44d5-a896-a7b6aa5accd4">


### Select the port

`Tools -> Port -> Select` the list item that appears when you plug the ESP32 into your computer. It may have different names in this list, like `/dev/cu.SLAB_USBtoUART`, or `/dev/cu.usbserial-0001`, or `COM4`

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/ef11b708-fe6f-482a-93c7-0b36db4cfe57">



### Upload

<img width="196" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/21b8eec6-be67-48b1-8961-f79b8a639c9a">



### Open the serial monitor to see the output

Verify that the code is running on the Rainbow Clock's ESP32 by opening the Serial Monitor. `Tools -> Serial Monitor`

Make sure you select "9600 baud" on the bottom right of the serial monitor. (9600 should be the default.)

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/38255b37-e2a8-4391-8385-cff340b2ae30">

