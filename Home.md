# Easy LoRa Industrial Node (ENI-Open)
This project is sponsored by IoTThinks.com.
* Home page: http://iotthinks.com/easy-lora-industrial-node
* Facebook group - IoTThinks: https://www.facebook.com/groups/iotthinks

![Easy_LoRa_Industrial_Node](https://user-images.githubusercontent.com/29994971/58628489-06e09480-8304-11e9-8c9a-fa5f50ff87cd.JPG)

### EASY LORA
Welcome to the Easy Lora Industrial Node WiKi! We are LoRa hobbyists. We hope you and us could learn something from this project.
* Easy LoRa gateway v2 Wiki: https://github.com/IoTThinks/EasyLoRaGateway_v2/wiki
* Easy Lora Industrial Node WiKi: You're in HERE!

### 1. Goals
We would like to build a very SIMPLE and EASY LoRa infrastructure for small-scale testing and development. The project comprises of two main components only:
* Easy LoRa Gateway: A simple and single channel LoRa gateway using easy-to-find boards and modules. The gateway should be very easy to use, cheap and for small scale.
* Easy Lora Industrial Node: A simple and single channel LoRa node with easy-to-find boards. The node supports Industrial RS485 sensors, commodity sensors and SSRs.

### 2. System architecture
We do not try to do something complicated or LoRaWAN. The architecture is bellow:
* The LoRa Node sends messages to LoRa gateway.
* The LoRa Gateway receives LoRa messages from LoRa nodes and forwards them to a public MQTT via TCP/IP.
* MQTT server acts as a centralized message storage for multiple systems to interact with each other.
![lora-architecture](https://user-images.githubusercontent.com/29994971/39509846-e379354c-4e11-11e8-8562-74e18c5b2291.jpg)