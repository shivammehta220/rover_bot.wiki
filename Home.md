# Welcome to the rover_bot wiki
Here information and the build progess of the entire build can be found
![Main](https://github.com/shivammehta220/rover_bot/blob/main/assets/fullstack2.png)

## Research and BOM

* The DC motors chosen for this project, required it to be 25mm in diameter as that was the chassis design was for. The motor chosen also has a optical encoder sensor, which will be used for speed feedback. For the additional electronic, they were not specific for this chassis design and the following is a list of their description:
* 2X Pololu Motoron M3S256 3 motor controller: These were chosen as each controller allowed three motors to be connected, with individual speed control. This reduced the amount of controller needed to two, and it was interfaced with the microcontroller using I2C.
* Pololu 5V voltage regulator:  This is basic regulator that will take any voltage from 36V to 12V and give a clean 5V output. This is needed to power all the electronics as it uses 5V.
* Pololu LV mini switch: This is inline between the battery and voltage regulator, and will allow turning on and off the system with a momentary switch.
* LiPo Battery: LiPo technology will be used to powering the rover.
* Fuse: Coming from the battery will be a fuse that is used to keep the electronics safe in case of over current or damage.
* PDB: PDB or power distribution board is a PCB board that will distribute power to the different electronics.
* Raspberry Pi Pico: This microcontroller is used since it has a large number of GPIO pins, and allows interrupt pins to be used. Interrupt pins are GPIO pin that allows the signal to be send from the encoder when an event is occurred. These are registered as ticks and used to count the steps taken. 
* Raspberry Pi 4: The processing power of the Pico is not sufficient for the project, so an additional Raspberry Pi 4 is used to communicate with the Pico and motor controllers.
* FlySky RC controller and receiver:  This is an RC hobby remote that has many input optional, as well as iBus which is the communication protocol used.