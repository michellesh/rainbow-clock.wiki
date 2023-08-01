In order to upload code to the Rainbow Clock, you'll need to set up your computer.

**You'll need to complete all 4 steps below:**

1. [**Download and install the Arduino IDE**](https://github.com/michellesh/rainbow-clock/wiki/Step-1.-Setup-environment#Download-and-install-the-Arduino-IDE)
2. [**Add the ESP32 board within the Arduino IDE**](https://github.com/michellesh/rainbow-clock/wiki/Step-1.-Setup-environment#)
3. [**Install LED and Time libraries from the Arduino libraries manager**](https://github.com/michellesh/rainbow-clock/wiki/Step-1.-Setup-environment#)
4. [**Test uploading code to the Rainbow Clock**](https://github.com/michellesh/rainbow-clock/wiki/Step-1.-Setup-environment#)


## 1. Download and install the Arduino IDE

Arduino IDE has two versions, Arduino IDE 2 and Legacy IDE (1.8.X). I recommend the newer version because it's nicer and fancier! But the newer one does have operating system requirements, so the old version is great too if your operating system is too outdated for the new one.
 
- [Arduino IDE 2 software download page](https://www.arduino.cc/en/software#future-version-of-the-arduino-ide) (recommended!)
  - Also if you want: [Arduino's step-by-step guide on downloading and installing Arduino IDE 2!](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing)
- [Legacy IDE (1.8.X) software download page](https://www.arduino.cc/en/software#legacy-ide-18x)

Once you have the Arduino IDE installed, start it, and it should look like this:

<img width="" src="" />

Now that you have the Arduino IDE installed, come back to this page and start on the next step!
 

## 2. Add the ESP32 board within the Arduino IDE

Now that you have the Arduino IDE, you'll need to install the ESP32 board add-on within the IDE. (The IDE comes ready to upload code to Arduino boards, but the ESP32 boards are special and need to be added separately.)

The steps and screenshots below are copied directly from this guide: [Installing ESP32 Board in Arduino IDE 2](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/) except below I took all my own screenshots.

(If you have Legacy IDE 1.8.X, the steps are the exact same, but the screenshots won't quite match. Here's a guide specifically for Legacy IDE: [Installing ESP32 Board in Legacy Arduino IDE 1](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/))

To add ESP32 to Arduino IDE:


##### 2a. Open Preferences

Go to `Arduino IDE > Preferences` for Mac users. For Windows users: `File > Preferences`.

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2021/05/Arduino-2-0-File-Preferences.png?w=718&quality=100&strip=all&ssl=1)


##### 2b. Paste this link

Copy and paste the following line to the **Additional Boards Manager URLs** field. Press "OK" to confirm.

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2021/05/ESP32-Preferences-Arduino-2.png?w=764&quality=100&strip=all&ssl=1)

_Note:_ if you already have the ESP8266 boards URL, you can separate the URLs with a comma, as follows:

```
http://arduino.esp8266.com/stable/package_esp8266com_index.json, https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```


##### 2c. Open the Boards Manager

Go to `Tools > Board > Boards Manager...`. Or you can simply click the Boards Manager icon in the left-side corner.

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2021/05/Arduino-2-0-Boards-Manager.png?w=720&quality=100&strip=all&ssl=1)


##### 2d. Search ESP32, Install

Type "ESP32" in the search field. Locate **esp32 by Espressif Systems**. Click Install.

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2021/05/ESP32-installed-successfully-arduino-2.png?w=768&quality=100&strip=all&ssl=1)



## 3. Install LED and Time libraries from the Arduino libraries manager

The rainbow clock code uses two libraries to run:
- [FastLED](https://github.com/FastLED/FastLED): For controlling addressable LEDs.
- [ESP32Time](https://github.com/fbiego/ESP32Time): For setting and retrieving internal RTC (Real Time Clock) time on ESP32 boards.

Conveniently, you can install these libraries using the Arduino IDE!


##### 3a. Open Arduino library manager

In the Arduino IDE go to `Tools > Manage Libraries`.

<!-- TODO <img width="800" alt="image" src=""> -->


##### 3b. Search for "FastLED". Find **FastLED** by **Daniel Garcia**. Click Install.

<!-- TODO <img width="800" alt="image" src=""> -->


##### 3c. Search for "ESP32Time". Find **ESP32Time** by **fbiego**. Click Install.

<!-- TODO <img width="800" alt="image" src=""> -->


## 4. Test uploading code to the Rainbow Clock

To make sure you have everything set up correctly, we'll upload some test code to the Rainbow Clock's ESP32 board. This test code prints the words "hello world!" every 1 second to the Serial monitor.

(Again, these steps and screenshots are copied from [this guide](https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0), except with different test code.)


##### 4a. Paste this test code

In the Arduino IDE, in a new file, and paste the following. (Replace the pre-filled code in the new file.)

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


##### 4b. Select your board

Make sure your Rainbow Clock is plugged into your computer. On the top drop-down menu, select the “unknown” board. A new window, as shown below, will open.

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2021/05/ESP32-select-board-Arduino-2.png?w=539&quality=100&strip=all&ssl=1)

Under "BOARDS" on the left, type "ESP32 Dev Module" to filter, and then select **ESP32 Dev Module**. 

Under "PORTS" on the right, select your board. It may have a different name other than `COM`, like `/dev/cu.SLAB_USBtoUART`, or `/dev/cu.usbserial-0001`.

Click "OK" to confim.


##### 4d. Click the upload button

<!-- TODO screenshot -->
<img width="800" alt="image" src="">

At this step, your computer might prompt you to download and install python3. You'll need to allow it, as python is needed to upload to ESP32 boards. If you're getting stuck on this step, [this guide](https://exploreembedded.com/wiki/Arduino_Setup_for_ESP32) has more detailed steps regarding python.


##### 4e. Open the serial monitor to see the output

Verify that the code is running on the Rainbow Clock's ESP32 by opening the Serial Monitor. `Tools > Serial Monitor`

Make sure you select "9600 baud" on the bottom right of the serial monitor. (9600 should be the default.)

<!-- TODO screenshot -->
<img width="800" alt="image" src="">

If you see "hello world!" printing every 1 second in your Serial monitor, it's working! You did it! :) Now that you know how to upload code to the Rainbow Clock, you can start writing your own LED code!

In the next section, you'll learn how to write your own LED code!
