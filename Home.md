Welcome to the ECE484IndividualProj wiki!

## Table of Contents
1. [How it works](https://github.com/runaroundsam/ECE484IndividualProj/wiki#price-of-components)
2. [Components](https://github.com/runaroundsam/ECE484IndividualProj/wiki#components)
3. [Testing](https://github.com/runaroundsam/ECE484IndividualProj/wiki#testing)
4. [Demo](https://github.com/runaroundsam/ECE484IndividualProj/wiki#demo)

## How it works
The heart and soul of the launcher is the solenoid. This solenoid is controlled by the provided code on the main page. I used this video as a reference for building this voltage controlled circuit. However, instead of using the 5v pin I used the Vin pin as the voltage source. This must be done in order to use a 12v solenoid because the USB can only provide 5v and it does so at the 5v pin. The Vin pin is supplied voltage from the barrel jack connector on the Arduino so I had to purchase a separate 12v DC adapter to power this project.


## Components
Like previously mentioned, the main component is of course the 12v 2A 20N solenoid. Picture.
![IMG_1516](https://github.com/runaroundsam/ECE484IndividualProj/assets/14362851/96f61f3c-70b5-4928-8823-f4fbf4f0f215)

The reference video linked above has a parts list of the following: 1 Arduino, 1 Breadboard, 1 Solenoid (or 1 motor), 6 cables, 1 transistor IRF520, 1 diode 1N4007, 1 resistor of 330 ohm, 1 resistor of 2.2k ohm. I didn’t have a 2.2k ohm resistor so I used a 2k and two 100 ohms which worked the same. With this circuit, I added a push button to control when to activate the solenoid. 


## Testing 


## Demo 
