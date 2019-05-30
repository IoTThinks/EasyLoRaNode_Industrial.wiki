## 1. Install third-party library
* Install third-party library in Arduino IDE, Tools > Include library > Manage Libraries
![gw-src6](https://user-images.githubusercontent.com/29994971/40825534-05e9566e-65a2-11e8-944d-4635adea57da.jpg)

* Install library for MQTT, select "MQTT by Joel Gaehwiler"
![gw-src7](https://user-images.githubusercontent.com/29994971/40825943-5fac6352-65a3-11e8-985a-790804a191c1.jpg)

* Install library for LoRa, select "LoRa by Sandeep Mistry"
![gw-src8](https://user-images.githubusercontent.com/29994971/40826280-6a6ab662-65a4-11e8-83b1-907f28b9ee9f.jpg)

* Install librady for HTTP FOTA, Add library zip using External libraries\esp32-http-fota-master\HttpFOTA.zip or get latest file from https://github.com/nhatuan84/esp32-http-fota
![gw-src9](https://user-images.githubusercontent.com/29994971/40826917-544fdad6-65a6-11e8-864d-055b537a2b0f.jpg)

![gw-src10](https://user-images.githubusercontent.com/29994971/40826918-5589c79a-65a6-11e8-92ca-6a9fe3885a7b.jpg)

## 2. Download Easy LoRa source code
* Use git to download or clone the whole source code, Clone or download > Download ZIP
![gw-src2](https://user-images.githubusercontent.com/29994971/40824600-efb2eade-659e-11e8-8332-c3f0b9859226.jpg)

* Unzip the source code into a working folder
![gw-src3](https://user-images.githubusercontent.com/29994971/40824933-293f0ef8-65a0-11e8-81fc-29264a1487db.jpg)

* <b>REBOOT ARDUINO IDE BEFORE DOING NEXT STEP</b>

## 3. Compile Easy LoRa source code
* Go to EasyLoraGateway, open the main ino - EasyLoraGateway.ino
![gw-src4](https://user-images.githubusercontent.com/29994971/40825138-eb794a88-65a0-11e8-90c8-c4e5b6708e20.jpg)

* Select board ESP32 Dev Module
![gw-src5](https://user-images.githubusercontent.com/29994971/40825346-7fa59b1c-65a1-11e8-992a-3e184ad2a95c.jpg)

* Compile, if everything is OK, you will see "Done compiling".
![gw-src11](https://user-images.githubusercontent.com/29994971/40827177-0ace6016-65a7-11e8-9418-10dee3c973f2.jpg)

DONE.