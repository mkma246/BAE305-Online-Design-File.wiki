## "The Clapper" Online Design File
***
### By Nicholas Henry, Mollye Malone, Truc Nguyen, and Julia Parker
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
The design procedure for the clapper lamp began with the decision to have the clapper as the final product. Once this decision was made, research into micro-controllers and standard assembly processes was conducted. From this research, it was found originally that a Raspberry Pi controller may be the best option for the product due to its high level of processing capabilities. However, after further development into the product research, it was decided to use the Arduino Red board because of previous experience, convenience, and potential positive outcome. The only reason the Pi was being considered was because it was originally thought that an Arduino would not be a viable option, but after figuring out that it was one, the group made the decision to use it.

The next step into the design procedure included creating the circuit diagram and gathering the needed equipment to start making the code. These two processes were done at the same time until most of the needed equipment was gathered and a working circuit was designed. The circuit design was never changed beyond the scope of adding extra components, but the equipment and code changed a lot throughout the progression of the report. Once the design was finished, the first product was built.

![](https://github.com/mkma246/BAE305-Online-Design-File/blob/master/Picture1.png?raw=true)

The building of the product began by taking the purchased lamp, cutting one of the two wires leading into the lamp, and soldering electrical wired to each end. The purpose of this was to later input these wires into the relay. Next, the arduino was wired with the breadboard by connecting the controller to an LED and the DAOKI sound detector to begin testing the code. This setup was used for a long time while modifications to the code were made until a code was developed that supported and required a two clap input to stimulate the LED to be turned on or off. However, it was quickly discovered that the DAOKI sound detector was mainly used for digital input, making it not a great option for analog reading with a clap sound. So, the development of the product continued by purchasing AVC PIC high sensitivity sound detector that supports better detection and calibration.

The remainder of the procedure included calibrating the Arduino to respond to sound inputs into the detector. This was the most difficult part pertaining to the entire project. The ongoing issue was that it required very loud claps to stimulate the sound sensor. This was originally thought to be because of the low quality sound detector, but it was later found to be because of the processing speed from the code. The code was not requiring the Arduino to record sound data at a fast enough pace to record the spike in sound detection from the reader. So, this was fixed by changing the Serial.Begin function to a higher number. After this, clapping was recorded very easily and accurately.

The conclusion of the design procedure included the final construction of the product. First, the lamp was placed into the relay, and the relay was wired to replace the original output that turned on the LED. Next, the LED was rewired into the circuit, and the code was revised so that the LED would still be a part of the circuit for testing in the situation that a wall plug was not available. Next, the wheels and other parts of the plastic shell of the car were removed to include only the breadboard, the Arduino, and the battery power supply. Lastly, the relay was drilled into the plastic to make the product more professional and organized. The following picture shows the circuit of the final product:

![](https://github.com/mkma246/BAE305-Online-Design-File/blob/master/IMG_1642.JPG)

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

After making final alterations the device works upon the initiation of two claps approximately 85% of the time. Because of the sensitivity of the circuit, it is unable to work in all circumstances, hence a poor sequence of clapping might limit the use of the device. Additionally, the device can often respond to a sequence of noises that resembles clapping, such as a couple of coughs from a person in the room. That said, it cannot respond to claps at too far of a distance, approximately any distance above three meters away. 

## Conclusions and Finalization
By the end of the project, we succeeded in building a device responsive to a reasonably volumed clap from an appropriate distance. This was achieved primarily by making adjustments to the code. The final version of the code is as it appears below:

![](https://github.com/mkma246/BAE305-Online-Design-File/blob/master/Screen%20Shot%202019-04-22%20at%202.23.03%20PM.png?raw=true)

### [Click Here](https://www.youtube.com/watch?v=kAjc_pW_XH0) to view our final video