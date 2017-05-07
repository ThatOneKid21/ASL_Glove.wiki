## Welcome
This is a guide on how to build a glove to detect American Sign Language characters using flex sensors and arduinos.

![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/asl_glove.JPG)



## Background
American Sign Language is used for the Deaf community to communicate. We set out to develop a glove that will read a character and print it out on a LCD display. Two arduinos were used, an Arduino Mini Pro and an Arduino Mini were utilized. The Arduino Mini Pro is on the glove and captures the data, then sends the data via serial communication to the Arduino Mini. The Mini processes the data to determine the character by comparing the values received to stored values on a SD Card. It also determines if motion was detected to assist choosing the letter. The letters 'z' and 'j' utilize motion. Once the letter is determined, the Mini prints the character to a LCD. 


![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/asl.png)

## Purpose and Goal
Our goal was to develop a low cost glove to detect American Sign Language. The glove detects the bend of the fingers and the motion of the hand to determine the letter. Once detected, the letter is printed out on a LCD. Overall, the project was successful with some known issues. Letters such as 'm' and 'n' are visually different but nearly identical in terms of the flex of the fingers. This makes reading them correctly difficult to do consistently. This is due to the low cost of the components used in this project. Even with small issues, the project is considered a success and can be further improved with more time and resources.