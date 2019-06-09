## 1. Goals
![Sample project in action](https://user-images.githubusercontent.com/29994971/58674678-14853100-837b-11e9-8ca5-c93f3b619db0.JPG)

## 2. Assemble all parts
![Sample prọect - caption](https://user-images.githubusercontent.com/29994971/58679937-bca4f500-838f-11e9-9fdb-a558c37cf25a.JPG)

## 3. Default configuration
### Default flow
* To read temperature from RS485 temperature meter.
* To broadcast the value via LoRa.
* Gateway to catch the LoRa message and forward to MQTT server https://shiftr.io

### Modbus configuration
To read one Word at 0x2010 from Slave ID 1
#define MODBUS_REGISTERID 0x2010
#define MODBUS_REGISTERWORD 1
#define Slave_ID 1
