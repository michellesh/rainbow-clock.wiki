### Get the code

In the Arduino IDE, open a new file and paste the following. Alternatively, you can download the code from this github [rainbow-clock/examples/upload-code-test](https://github.com/michellesh/rainbow-clock/tree/main/examples/upload-code-test), then in the Arduino IDE open the file upload-code-test.ino

```cpp
void setup() {
  Serial.begin(115200);
  delay(500);
}

void loop() {
  Serial.println("hello world!");
  delay(1000);
}
```


### Select the ESP32 board type

Tools -> Board -> ESP32 Dev Module

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/50d0964a-7ebc-44d5-a896-a7b6aa5accd4">


### Select the port

Tools -> Port -> `/dev/cu.SLAB_USBtoUART`

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/ef11b708-fe6f-482a-93c7-0b36db4cfe57">



### Upload

<img width="196" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/21b8eec6-be67-48b1-8961-f79b8a639c9a">



### Open the serial monitor to see the output

Tools -> Serial Monitor

Make sure you select "115200 baud" on the bottom right of the serial monitor.

<img width="800" alt="image" src="https://github.com/michellesh/rainbow-clock/assets/1425027/38255b37-e2a8-4391-8385-cff340b2ae30">
