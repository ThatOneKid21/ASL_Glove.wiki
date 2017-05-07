## What You Need

* Arduino Nano (or [similar](http://www.taydaelectronics.com/nano-3-0-controller-compatible-with-arduino-nano-ch340-usb-driver.html))

* [Arduino Pro Mini](https://www.amazon.com/Arduino-Pro-Mini-3-3V/dp/B00JNYXC8Q/)

* [SD Card Reader](https://www.amazon.com/SunFounder-Module-Socket-Reader-Arduino/dp/B01G8BQV7A/)

* [SD Card](https://www.amazon.com/Fujifilm-SDHC-Class-Memory-Card/dp/B004NZEKCM/) formatted as FAT32

* [5 x 4.5in Flex Sensors](https://www.amazon.com/SPECTRA-SYMBOL-FS-L-0112-103-ST-SYMBOLFLEX-SENSOR/dp/B005T8743E/)

* 5 x 33kΩ, 1 x 220Ω Resistors

* [MPU-6050 Gyroscope/Accelerometer](http://www.taydaelectronics.com/mpu-6050-accel-gyro-board.html)

* [3.3-5 Logic Level Converter](https://www.sparkfun.com/products/12009)

* [LCD](http://www.taydaelectronics.com/lcd-display-16-x-2-blue-character-with-backlight.html)

* Glove and Tape

* Breadboard, jumper wires, push button, and LEDs for testing

* PC or Mac with [Arduino IDE](https://www.arduino.cc/en/main/software) installed

* 3-4 Weeks of free time

* This guide!


## Glove Construction

![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/IMG_5151.JPG)
First, we assembled the glove. While wearing the glove, tape the end of a flex sensor to the tip of the index finger, wrapping the tape twice around to firmly secure the sensor. Repeat for the other 4 fingers. When each finger bends, it will pull the flex sensor further away from the back of the hand. In order to allow for this movement, the sensors must be secured, while also being able to slide in a linear path up and down the finger. 
![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/IMG_5152.JPG)

We secured them by folding the tape in half to cover the sticky side, while leaving a small amount of the sticky side uncovered at the ends to secure it to the glove. Do this on once on each finger segment between knuckles and voila, you have a glove with flex sensors attached! Solder some 5-10in wires to the prongs of the flex sensors to enable them to be interfaced with the glove arduino.  

### Glove Arduino Setup
![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/Whole_System.jpg)

The Arduino Pro mini 3.3V was chosen for the glove arduino both because it made it easy to interface with the 3.3V MPU-6050, but also because it would draw less power from the flex sensors, which are effectively just voltage dividers. 
![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/Glove_Arduino.jpg)

The glove arduino is constantly recording values for the position of the flex sensors, read in as an analog voltage, as well as 3-axis acceleration and orientation data from the MPU-6050. The gyroscope and acceleration data is read in every 75 ms, and the most recent 15 values are recorded, for a total of 6 motion data vectors. The data is constantly being updated, until there is an interrupt received from the lower arduino. At that point, the arduino changes over into data sending mode. At that time, the arduino increments a counter and sends over the first packet of 15 values. It does not keep collecting data, but rather waits for further interrupts to send the remaining 6 packets of data. Once all of the data is sent, the arduino then goes into collection mode again.

### Lower Arduino Setup

![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/Between_Boards.jpg)
Connecting the boards together is the most crucial part, both the Tx->Rx & Rx->Tx as well as the interupt pin (also connected to an LED to ensure it is sending pulses. Wiring the LCD is trivial and there are default arduino guides for hooking it up. In this project we used one for the sole purpose of viewing the output letter instead of a serial monitor. The SD card reader is in large part a way to increase the scale of the project moving forward. The project will be continued this summer implementing words, and to store the vast amount of words, we need memory. The SD card reader supplies that. The button interupt will eventually be phased out but for now it is a great way of controlling input. We had to debounce it in order to ensure only one pulse was being read for packet transfer instead of multiple pulses. 
![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/Lower_Arduino.jpg)

## Arduino Setup

The first and most important step is to make sure that the wiring is correct. This is what tripped me up the most. Make sure the correct wires go to and from the bluetooth module and the LED is not inserted backwards.

Next, download the [Glove Arduino Sketch](https://github.com/ThatOneKid21/ASL_Glove/blob/master/ASL_Glove_Arduino_Code/_387group_upper_rev4.ino) and the [Lower Arduino Sketch](https://github.com/ThatOneKid21/ASL_Glove/blob/master/Lower_Arduino/Lower_Arduino.ino) from this repo. Make sure they are in appropriately titled folders, else they may have problems running. 

### When uploading the sketch, unplug the Rx and Tx wires from the modules before uploading the sketch
Not doing so will cause the upload to fail.