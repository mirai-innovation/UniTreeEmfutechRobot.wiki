# Welcome to the UniTreeEmfutechRobot wiki!
##  Hardware architecture
![](https://doc-cdn.unitree.com/static/2023/11/17/93c9c8f714e34e28b723c78d78276209_1295x913.png)
![](https://doc-cdn.unitree.com/static/2023/12/20/e2d667a9f89e42fa89c9136a04e6c5f7_1268x715.png)

## Electrical interface
![](https://doc-cdn.unitree.com/static/2023/11/6/8d03ee50e08d4828afc0f2e2e4309a52_7261x2328.png)
* **Reset button**

Used to restore factory settings, the operation method is as follows: Press and hold the reset button (long press, do not release) in the shutdown state, and power on the GO2 battery (short press+long press for 2 seconds) to restore the factory settings. After GO2 is powered on, wait for the yellow light to breathe and flash, and then release the reset button. Wait for the green light on the head of GO2 to light up, and the system will reset successfully. It takes about 30 minutes. When resetting, please ensure that the machine dog has 3 or more battery cells left!

* **Power interface**

DC 28.8V output, connected to Orin NX 8/16GB high computing power module BAT input.

* **Ethernet interface**

Standard RJ45 interface, connected to User PC/Orin NX 8/16GB, RJ45 Ethernet interface.

* **SUBS interface**

Used for communication connection on a universal remote control. This interface does not provide power output, and the interface definition (from left to right) is NC/GND/SBUS.