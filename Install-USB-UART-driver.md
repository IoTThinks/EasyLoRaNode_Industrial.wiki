## 1. Install USB UART driver
Go to https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* Download the driver based on your operating system. My operating system is Windows 7 (64-bit).
![uart-driver](https://user-images.githubusercontent.com/29994971/40474206-a0879bda-5f68-11e8-91af-fbbc86f7d433.png)

* Unzip the file and run CP210x..._v64.exe (if your Windows is 64 bit). Run CP210x...v32.exe (if your Windows is 32 bit).
Don't know what is 64 bit? Then use the 64 bit version. 
![uart-driver-2](https://user-images.githubusercontent.com/29994971/40474591-a51463f8-5f69-11e8-9312-e5aa3a55b01e.png)

* After finishing installing the driver, put in your UART USB to your USB port of your laptop, check the Computer management > Device Manager > Ports, you should see "Silicon Labs CP210x USB to UART Bridge". Your COM number may be different. So remmember your COM number for later section.
![uart-driver-3](https://user-images.githubusercontent.com/29994971/40474592-a6693f6c-5f69-11e8-86ca-b942445c30c1.png)
Done.
