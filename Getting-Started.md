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

INSERT PIC HERE

First, we assembled the glove. While wearing the glove, tape the end of a flex sensor to the tip of the index finger, wrapping the tape twice around to firmly secure the sensor. Repeat for the other 4 fingers. When each finger bends, it will pull the flex sensor further away from the back of the hand. In order to allow for this movement, the sensors must be secured, while also being able to slide in a linear path up and down the finger. We secured them by folding the tape in half to cover the sticky side, while leaving a small amount of the sticky side uncovered at the ends to secure it to the glove. Do this on once on each finger segment between knuckles and voila, you have a glove with flex sensors attached! Solder some 5-10in wires to the prongs of the flex sensors to enable them to be interfaced with the glove arduino.  

The first step in this process is to seat the Bluetooth module to the board. 
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_1.png)
For the Bluetooth module to be able to access the serial terminal, it needs to be connected to the Transmit and Receiving terminals on the Arduino. For the UNO, the default is Digital 0 for Receiving (Rx) and Digital 1 for Transmitting (Tx). 
Connect the Bluetooth module node marked Rx to the Digital 1 port (Tx) and the node marked Tx to the Digital 0 port (Rx). This gives the Bluetooth module direct access to the serial terminal, enabling it to transmit and receive data. To power up the module, connect the VCC node to the 5V pin on the Arduino and the GND node to any GND pin on the Arduino.
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_2.png) 
Next we will wire an LED to blink via a digital output pin. Connect a wire from a digital output pin (I chose 9 for this example) to a spot on the bread board. Next connect the anode of the LED (the longer side) to the same node as the wire, a resistor in series with the LED (to the cathode), and then the resistor to ground. Current will always flow through a diode from anode to cathode, but never from cathode to anode; so if your LED does not light up later on, make sure your LED is wired in the correct direction. 
![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Step_3.png)
Pro Tip: A good way to remember the direction current flows through a diode is to remember that Ana chases Cats. Like Ana, the current runs toward her Cat. Ana chases Cats :P 

If everything goes correctly, you should see a small red blinking light on your module once you connect the 5V pin. This means the device is on but not currently connected to anything. When the device is paired and connected, the light flashes intermittantly about once every 8-10 seconds, but right now it should look like this, if not, the module may be defective or power might not be reaching the device. 

![](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/LLi9H3.gif)

## Raspberry Pi Setup

If you have a Raspberry Pi 3, you are in luck because you will not have to set up a bluetooth adapter, which can be a real pain because not all adapters play nice with RPi. I used my RPi 3 with Raspbian installed and bluetooth was already installed and ready to use. The first thing that needs to be done is installing Python. Using the terminal:

`sudo apt-get install python-serial`

Next, download and save the file in this repo entitled [Led_ASMV_Reading.py](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/Led_ASMV_Reading.py) in the pi folder (top folder)

To run the code enter the following into the terminal:

`python Led_ASMV_Reading.py`

The arduino will need to be set up before the code can do anything

While you are at it, go ahead and pair the HC 05 module with the Pi by clicking on the bluetooth icon in the top right corner and clicking on pair. 

## Arduino Setup

The first and most important step is to make sure that the wiring is correct. This is what tripped me up the most. Make sure the correct wires go to and from the bluetooth module and the LED is not inserted backwards.

Next, download the [arduino sketch](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/sketch_feb24a/sketch_feb24a.ino) from this repo. Make sure it is in an appropriately titled folder, else it may have problems running. 

### When uploading the sketch, unplug the Rx and Tx wires from the bluetooth module before uploading the sketch
Not doing so will cause the upload to fail.

Upload the sketch, run the python code and you should be blinking lights to your heart's content!