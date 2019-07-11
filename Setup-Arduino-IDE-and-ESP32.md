## 1. Install Arduino IDE
* Go to https://www.arduino.cc and download the latest Arduino IDE. Click "Just download" to get the installation file.
![ide1](https://user-images.githubusercontent.com/29994971/40475647-4885dcd6-5f6c-11e8-8c3c-ed1637936b00.png)

* Let everything default and finish installing the Arduino IDE
![ide2](https://user-images.githubusercontent.com/29994971/40477845-ae8f5f20-5f71-11e8-9163-45e91629df93.png)

Ok, click Install to install COM driver for Arduino IDE. Total is 4-5 times for many kinds of drivers.
![ide3](https://user-images.githubusercontent.com/29994971/40478176-922812ea-5f72-11e8-8a76-5abb32ec99a8.png)

Done.

## 2. Install library for ESP32
We need to install ESP32 library for Easy LoRa gateway as it uses ESP32 as the core processor.
ESP32 controlls GPIO, WiFi, BLE and even SPI for LoRa.

Original instruction is at https://github.com/espressif/arduino-esp32

* Put in stable release link into File > References > Settings > Additional Board manager URL > Click the icon and fill in the link in A NEW LINE https://dl.espressif.com/dl/package_esp32_index.json
![image](https://user-images.githubusercontent.com/29994971/61023904-f0832980-a3d5-11e9-9854-a9bba0b3ec73.png)

* Open Tools > Boards > Board Manager
![image](https://user-images.githubusercontent.com/29994971/61023856-c5003f00-a3d5-11e9-9db5-cdc51a0e0b83.png)

* Search for ESP32 and click Install
![image](https://user-images.githubusercontent.com/29994971/61023812-9b471800-a3d5-11e9-99b3-abf502e92ec9.png)

* Now open Arduino IDE, click Tools > Board > (scroll down) ESP32 Dev Module. If you see a lot of ESP32 boards, you've DONE successfully.
![esp32-5](https://user-images.githubusercontent.com/29994971/40570851-6a6b202e-60b9-11e8-8a55-7bdb41fbbd13.png)

* Reboot Arduino IDE.

Done.

## 3. Troubleshooting:
* IF you have some warnings about "Invalid library found ... BLE or AzureIoT", the clone in step 3 doesn't get all sourcecode about BLT or AzueIoT. You can simply ignore them if you're not using BLE or AzueIoT. OR you can instead [here](https://git-scm.com/download/win) and get all the source code as bellow INSTEAD of Step 3.
`git clone --recursive -j8 https://github.com/espressif/arduino-esp32.git`
![git-esp32](https://user-images.githubusercontent.com/29994971/41085518-79814f64-6a61-11e8-884c-a5c5d5473766.jpg)

