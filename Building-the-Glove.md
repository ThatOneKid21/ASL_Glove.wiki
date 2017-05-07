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

### Glove Arduino Setup

The Arduino Pro mini 3.3V was chosen for the glove arduino both because it made it easy to interface with the 3.3V MPU-6050, but also because it would draw less power from the flex sensors, which are effectively just voltage dividers. The glove arduino is constantly recording values for the position of the flex sensors, read in as an analog voltage, as well as 3-axis acceleration and orientation data from the MPU-6050. The gyroscope and acceleration data is read in every 75 ms, and the most recent 15 values are recorded, for a total of 6 motion data vectors. The data is constantly being updated, until there is an interrupt received from the lower arduino. At that point, the arduino changes over into data sending mode. At that time, the arduino increments a counter and sends over the first packet of 15 values. It does not keep collecting data, but rather waits for further interrupts to send the remaining 6 packets of data. Once all of the data is sent, the arduino then goes into collection mode again.

### Lower Arduino Setup
### Glove Arduino Code
    
    //needed for the MPU6050/Serial
    #include<Wire.h>
    #include<stdlib.h>
    #include<stdio.h>
    
    //needed afor arduino interrupts to make the digitalPinToInterrupt() work
    #define NOT_AN_INTERRUPT -1
    
    const int MPU_addr = 0x68; // I2C address of the MPU-6050
    int k = 0;
    
    //memory to hold the values read in from the sensors
    int16_t* ACXhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    int16_t* ACYhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    int16_t* ACZhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    
    int16_t* GYXhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    int16_t* GYYhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    int16_t* GYZhist = (int16_t *) malloc(sizeof(int16_t) * 20);
    
    int16_t* flexVals = (int16_t *) malloc(sizeof(int16_t) * 5);
    
    int16_t* mpuOffsets = (int16_t *) malloc(sizeof(int16_t) * 6);
    
    boolean dumpTrigger = 0;
    
    
    void setup() {
      //general accelerometer setup
      Wire.begin();
      Wire.beginTransmission(MPU_addr);
      Wire.write(0x6B);  // PWR_MGMT_1 register
      Wire.write(0);     // set to zero (wakes up the MPU-6050)
      Wire.endTransmission(true);
      Serial.begin(9600);
    
      //need to set up the analog input of the flex sensors
      pinMode(A0, INPUT);
      pinMode(A1, INPUT);
      pinMode(A2, INPUT);
      pinMode(A3, INPUT);
      pinMode(A6, INPUT);
    
      pinMode(13, OUTPUT);
      pinMode(10, OUTPUT);
    
      delay(2000);
    
      //block to populate the memory with intial values and also let the values from the sensor settle out.
      for (int i = 19; i >= 0; i--) {
        Wire.beginTransmission(MPU_addr);
        Wire.write(0x3B);
        Wire.endTransmission(false);
        Wire.requestFrom(MPU_addr, 14, true); // request a total of 14 registers
    
    
        ACXhist[i] = Wire.read() << 8 | Wire.read();
        ACYhist[i] = Wire.read() << 8 | Wire.read();
        ACZhist[i] = Wire.read() << 8 | Wire.read();
    
        GYXhist[i] = Wire.read() << 8 | Wire.read();
        GYYhist[i] = Wire.read() << 8 | Wire.read();
        GYZhist[i] = Wire.read() << 8 | Wire.read();
    
        delay(10);
      }
      Wire.endTransmission(true);
    
      //populate flex values
      flexVals[0] = analogRead(A0);
      flexVals[1] = analogRead(A6);
      flexVals[2] = analogRead(A1);
      flexVals[3] = analogRead(A2);
      flexVals[4] = analogRead(A3);
    
    
      //here is the spot where I will need to set the initial offsets for the different values
      //may require more settling time initially
      //may take some more algorithm development, initial tests not conclusive
      int total = 0;
      for (int i = 0; i < 20; i++) {
        total += (ACXhist[i] / 20);
      }
      mpuOffsets[0] = total;
    
      total = 0;
      for (int i = 0; i < 20; i++) {
        total += (ACYhist[i] / 20);
      }
      mpuOffsets[1] = total;
    
      total = 0;
      for (int i = 0; i < 20; i++) {
        total += (ACZhist[i] / 20);
      }
      mpuOffsets[2] = total;
    
      total = 0;
      for (int i = 0; i < 20; i++) {
        total += (GYXhist[i] / 20);
      }
      mpuOffsets[3] = total;
    
      total = 0;
      for (int i = 0; i < 20; i++) {
        total += (GYYhist[i] / 20);
      }
      mpuOffsets[4] = total;
    
      total = 0;
      for (int i = 0; i < 20; i++) {
        total += (GYZhist[i] / 20);
      }
      mpuOffsets[5] = total;
    
      for (int i = 0; i < 6; i++) {
        //Serial.print(mpuOffsets[i]);
        //Serial.print(",");
      }
      //Serial.println();
    
    
      //this is the setup for the interrupts from the other arduino.
      attachInterrupt(digitalPinToInterrupt(2), ISR0, RISING);
    
      Serial.end();
    
    }
    
    //here is where the general data collection will happen
    void loop() {
    
      if (dumpTrigger) {
        k += 1; //k increases to send differnet groups of values
        dumpVals();
        dumpTrigger = false;
      }
    
      digitalWrite(13, HIGH);
      delay(50);
      digitalWrite(13, LOW);
    
      flexVals[0] = analogRead(A0);
      flexVals[1] = analogRead(A6);
      flexVals[2] = analogRead(A1);
      flexVals[3] = analogRead(A2);
      flexVals[4] = analogRead(A3);
    
      for (int i = 19; i >= 0; i--) {
        Wire.beginTransmission(MPU_addr);
        Wire.write(0x3B);
        Wire.endTransmission(false);
        Wire.requestFrom(MPU_addr, 14, true); // request a total of 14 registers
    
        ACXhist[i] = Wire.read() << 8 | Wire.read();
        ACXhist[i] = ACXhist[i] - mpuOffsets[0];
        ACYhist[i] = Wire.read() << 8 | Wire.read();
        ACYhist[i] = ACYhist[i] - mpuOffsets[1];
        ACZhist[i] = Wire.read() << 8 | Wire.read();
        ACZhist[i] = ACZhist[i] - mpuOffsets[2];
        GYXhist[i] = Wire.read() << 8 | Wire.read();
        GYXhist[i] = GYXhist[i] - mpuOffsets[3];
        GYYhist[i] = Wire.read() << 8 | Wire.read();
        GYYhist[i] = GYYhist[i] - mpuOffsets[4];
        GYZhist[i] = Wire.read() << 8 | Wire.read();
        GYZhist[i] = GYZhist[i] - mpuOffsets[5];
    
        delay(75);
    
      }
    
    
    
      Wire.endTransmission(true);
    
    }
    
    //here is where the interrupt will send the data back to the other arduino upon interrupt
    //there is a lot of serial printing here, may be necessary to look into time optimizations for this.
    void dumpVals() {
    
      digitalWrite(10, HIGH);
      delay(330);
      digitalWrite(10, LOW);
    
      Serial.begin(9600);
    
      if (k == 1) {
        Serial.print(flexVals[0]);
        Serial.print(",");
        Serial.print(flexVals[1]);
        Serial.print(",");
        Serial.print(flexVals[2]);
        Serial.print(",");
        Serial.print(flexVals[3]);
        Serial.print(",");
        Serial.print(flexVals[4]);
        Serial.print(",");
        Serial.println();
      }
    
    
      else if (k == 2) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(ACXhist[i]);
          Serial.print(",");
        }
        Serial.println();
    
      }
    
      else if (k == 3) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(ACYhist[i]);
          Serial.print(",");
        }
        Serial.println();
      }
    
      else if (k == 4) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(ACZhist[i]);
          Serial.print(",");
        }
        Serial.println();
      }
    
      else if (k == 5) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(GYXhist[i]);
          Serial.print(",");
        }
        Serial.println();
      }
    
      else if (k == 6) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(GYYhist[i]);
          Serial.print(",");
        }
        Serial.println();
      }
    
      else if (k == 7) {
    
        for (int i = 0; i < 15; i++) {
          Serial.print(GYZhist[i]);
          Serial.print(",");
        }
        Serial.println();
        k = 0;
        Serial.end();
      }
    
    }
    
    void ISR0() {
      dumpTrigger = true;
    }


### Lower Arduino Code
    /*
      SD card read/write
    
      This example shows how to read and write data to and from an SD card file
      The circuit:
       SD card attached to SPI bus as follows:
     ** MOSI - pin 11
     ** MISO - pin 12
     ** CLK - pin 13
     ** CS - pin 4 (for MKRZero SD: SDCARD_SS_PIN)
    
      created   Nov 2010
      by David A. Mellis
      modified 9 Apr 2012
      by Tom Igoe
    
      This example code is in the public domain.
    
    */
    
    #include <SPI.h>
    #include <SD.h>
    #include <LiquidCrystal.h>
    
    LiquidCrystal lcd(10, 9, 5, 7, 3, 2);
    
    File myFile;
    int accx[20];
    int accy[20];
    int accz[20];
    int gyrx[20];
    int gyry[20];
    int gyrz[20];
    
    int READ_DELAY = 500;
    int TH = 100;
    int MTH = 1000;
    
    
    int thumb;
    int pointer;
    int middle;
    int ring;
    int pinky;
    int mvmt;
    char letter;
    
    
    void setup() {
      // Open serial communications and wait for port to open:
      Serial.begin(9600);
      lcd.begin(16, 2);
      // Print a message to the LCD.
      lcd.print("hello, world!");
      //  Serial.print("Initializing SD card...");
      //
      //  if (!SD.begin(4)) {
      //    Serial.println("initialization failed!");
      //    return;
      //  }
      //  Serial.println("initialization done.");
      SD.begin(4);
      pinMode(6, OUTPUT);
    }
    
    void loop() {
      start();
      grabRaw();
      detectChars();
    
    }
    
    void start() {
      while (analogRead(A5) < 1000) {
      }
    }
    
    void writeChar() {
      // open the file. note that only one file can be open at a time,
      // so you have to close this one before opening another.
      myFile = SD.open("test.txt", FILE_WRITE);
    
      // if the file opened okay, write to it:
      if (myFile) {
    
        myFile.print(thumb);
        myFile.print(",");
        myFile.print(pointer);
        myFile.print(",");
        myFile.print(middle);
        myFile.print(",");
        myFile.print(ring);
        myFile.print(",");
        myFile.println(pinky);
        // close the file:
        myFile.close();
        Serial.println("done.");
      } else {
        // if the file didn't open, print an error:
        Serial.println("error opening test.txt");
      }
    }
    
    void detectChars() {
      // format on sd (no spaces, seperated by comas)
    
      // int,int,int,int,int,mvmt,char
    
      // ex: 123,456,789,321,654,0,a
    
      // (thumb),(pointer),(middle),(ring),(pinky),(movement),(letter)
      myFile = SD.open("test.txt", FILE_READ);
      //  myFile = SD.open("test.txt");
      if (myFile) {
        int difS = 10000;
        char letterS = ' ';
        // read from the file until there's nothing else in it:
        while (myFile.available()) {
          int t = myFile.parseInt();
          int p = myFile.parseInt();
          int m = myFile.parseInt();
          int r = myFile.parseInt();
          int y = myFile.parseInt();
          int mv = myFile.parseInt();
          char letter1 = myFile.read(); // unused, passes cursor over the , that seperates int and char
          char letter = myFile.read();
          if ((thumb > t - TH && thumb < t + TH) &&
              (pointer > p - TH && pointer < p + TH) &&
              (middle > m - TH && middle < m + TH) &&
              (ring > r - TH && ring < r + TH) &&
              (pinky > y - TH && pinky < y + TH)) {
    
            int thumbComp = thumb - t;
            int pointerComp = pointer - p;
            int middleComp = middle - m;
            int ringComp = ring - r;
            int pinkyComp = pinky - y;
    
            int dif = abs(thumbComp) + abs(pointerComp) + abs(middleComp) + abs(ringComp) + abs(pinkyComp);
            if (dif < difS) {
              difS = dif;
              letterS = letter;
            }
          }
    
        }
    
        //If the letter is 'd' or 'z', determine if there was motion
        if (letterS == 'd' || letterS == 'z') {
          int m;
          int mx = 0;
          int lx = 30000;
    
          //default the letter to 'd'
          letterS = 'd';
    
          //find the maximum acceleration value
          for (int i = 0; i < 15; i++) {
            m = abs(accx[i]);
            if (m > mx) {
              mx = m;
            }
            //find the minimum acceleration value
            else if (m < lx && m != 0) {
              lx = m;
            }
          }
    
          //If the motion is greater than the threshold, the letter is 'z'
          if ((mx - lx) > MTH) {
            letterS = 'z';
          }
    
        }
    
        //If the letter is 'i' or 'i', determine if there was motion
        else if (letterS == 'i' || letterS == 'j') {
          int m;
          int mx = 0;
          int lx = 30000;
    
          //default the letter to 'd'
          letterS = 'i';
          for (int i = 0; i < 15; i++) {
            m = abs(accx[i]);
            if (m > mx) {
              mx = m;
            }
            else if (m < lx && m != 0) {
              lx = m;
            }
          }
          //If motion is greater than threshold, letter is 'j'
          if (mx - lx > MTH) {
            letterS = 'j';
          }
        }
    
    
        lcd.clear();
        lcd.print(letterS);
        Serial.print(letterS);
        // Seeks back to the first entry
        myFile.seek(0);
        myFile.close();
    
      } else {
        // if the file didn't open, print an error:
        Serial.println("error opening test DETECT.txt");
      }
      myFile.close();
    }
    
    void charDict() {
    
    }
    
    
    
    void grabRaw() {
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      thumb = Serial.parseInt();
      pointer = Serial.parseInt();
      middle = Serial.parseInt();
      ring = Serial.parseInt();
      pinky = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int i = 0; i < 15; i++)
        accx[i] = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int j = 0; j < 15; j++)
        accy[j] = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int k = 0; k < 15; k++)
        accz[k] = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int l = 0; l < 15; l++)
        gyrx[l] = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int m = 0; m < 15; m++)
        gyry[m] = Serial.parseInt();
    
      digitalWrite(6, HIGH);
      delay(READ_DELAY);
      digitalWrite(6, LOW);
      delay(READ_DELAY);
    
      for (int n = 0; n < 15; n++)
        gyrz[n] = Serial.parseInt();
    
      Serial.println(thumb);
      Serial.println(pointer);
      Serial.println(middle);
      Serial.println(ring);
      Serial.println(pinky);
    
      for (int i = 0; i < 15; i++) {
        Serial.print(accx[i]);
        Serial.print(", ");
      }
      Serial.println("");
      for (int j = 0; j < 15; j++) {
        Serial.print(accy[j]);
        Serial.print(", ");
      }
      Serial.println("");
      for (int k = 0; k < 15; k++) {
        Serial.print(accz[k]);
        Serial.print(", ");
      }
      Serial.println("");
      for (int l = 0; l < 15; l++) {
        Serial.print(gyrx[l]);
        Serial.print(", ");
      }
      Serial.println("");
      for (int m = 0; m < 15; m++) {
        Serial.print(gyry[m]);
        Serial.print(", ");
      }
      Serial.println("");
      for (int n = 0; n < 15; n++) {
        Serial.print(gyrz[n]);
        Serial.print(", ");
      }
      Serial.println("");
      while (Serial.available())
        Serial.read();
    }


## Arduino Setup

The first and most important step is to make sure that the wiring is correct. This is what tripped me up the most. Make sure the correct wires go to and from the bluetooth module and the LED is not inserted backwards.

Next, download the [arduino sketch](https://github.com/ThatOneKid21/RaspberryPi_Arduino_Bluetooth/blob/master/sketch_feb24a/sketch_feb24a.ino) from this repo. Make sure it is in an appropriately titled folder, else it may have problems running. 

### When uploading the sketch, unplug the Rx and Tx wires from the bluetooth module before uploading the sketch
Not doing so will cause the upload to fail.

Upload the sketch, run the python code and you should be blinking lights to your heart's content!