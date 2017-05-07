## Troubleshooting

#### Motion Not Being Detected
The glove is continuously capturing data. When the button is pressed, the glove sends its last set of collected data. To do a letter with motion, you must do the motion of the character first, then press the button to successfully capture the motion.

#### Out of Sync
If the system stops working, it is likely out of sync. To reset you must push the reset button on the Arduino Nano, the base, before pushing the reset button on the Arduino Mini Pro on the glove. 

#### Calibration
Purchased flex sensors may detect different values than the ones used in this project. This would require the calibration to be tuned. The values for each letter are saved on the SD card. These can be changed based on your personal measurements. 

## Known Issues
#### Detection Issues
The letters 'm' and 'n' are difficult to consistently read in an accurate manner. The letters are slightly visually different but the flex of the fingers does not change. Using only the flex sensors, it is difficult to tell the difference between these letters.



