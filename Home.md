## "The Clapper" Online Design File
***
### By Nick Henry, Mollye Malone, Truc Nguyen, and Julia Parker
### April 22, 2019
***
## Summary
Our project group set out to design a device which would resemble the infamous Clapper, a sound-activated circuit which activates and deactivates upon the initiation of two claps. The design of the circuit was a group effort in which we researched and used the appropriate microcontrollers, audio detecting equipment, and relays. Including other materials, we used a RedBoard, 5V DC to 128V AC relay, and DAPP Inc microphone sensor. Testing the device for working function was a method of clapping and tweaking the code for sensitivity. We were successful in our project after several iterative attempts at coding the RedBoard appropriately in Arduino. The function of our device can be seen in the final video (link included below).

## Materials
* Arduino RedBoard
* Simple Vintage Lamp
* Soldering Equipment
* Electrical Wire
* Electrical Tape
* Microphone Sensor AVC PIC High Sensitivity Sound Detection
* MCIGICM 2 Channel DC 5V Relay Module for Arduino
* DAOKI 5PCS High Sensitivity Sound Microphone Sensor
* Breadboard
* Arduino Connection Wires
* LED Light
* Plastic Shell from the BAE305 Electric Car Labs
* 4 Metal Screws

## Design Procedures
The design procedure for the clapper lamp began...

## Design Decision Discussion
_**Could a competent engineer build on top of your design with modifications to provide different capabilities?**_

Because this design is so modular, it can be changed to match the specifications of any user. Instead of a lamp, the device activated by the circuit could be exchanged for anything with a voltage compatible with the relay, such as a fan or stereo. It is entirely feasible that our design process can be replicated and built upon. 

## Test Procedures
Once the circuit is completely constructed, the accuracy of the sound sensor can be tested by monitoring the response light on the DAPP Inc microphone sensor, the in-circuit LED, and the wired-in lamp. 
1. Clap twice in quick fashion (with a half a second delay between claps) first close and loud to the microphone. You should see the response lights on the microphone indicate a clap was recorded. If not, try clapping again with a slightly different syncopation and at a slightly higher volume. If the claps still don't register after several attempts, the timing or the Serial.Begin in the code needs to be adjusted. Once either the LED or lamp lights up, move on to the next step.  
2. If only the LED lights up, there is an issue in the lamp wiring that needs to be addressed, either between the lamp and the relay or the relay and the breadboard. Go back to the design procedures and re-check the wiring. Once this wiring issue is resolved, move on to the next step. If the LED doesn't light up but the lamp does, this is not a major concern and you can continue to the next step.
3. Once the function of the circuit is established, the code can still be adjusted for greater sensitivity and range by adjusting the Serial.Begin.

## Test Results and Discussion
_**What are the capabilities of this system?**_

With the use of two claps half a second apart, this system is able to turn on hands-free from a distance. With this device, the user can turn on a lamp across the room from them. 

_**Where would this design work?**_

This design can function in a home or office setting. Minor adjustments can be made to accommodate other devices as well.  

_**How well does it work? What are its limitations? What can it not do?**_


## Conclusions and Finalization
By the end of the project, we succeeded in building a device responsive to a reasonably volumed clap from an appropriate distance. This was achieved primarily by making adjustments to the code. The final version of the code is as it appears below:

![](https://github.com/mkma246/BAE305-Online-Design-File/blob/master/Screen%20Shot%202019-04-22%20at%202.23.03%20PM.png?raw=true)

### [Click Here](https://www.youtube.com/watch?v=kAjc_pW_XH0) to view our final video