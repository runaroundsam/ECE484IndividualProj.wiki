Welcome to the ECE484IndividualProj wiki!

## Table of Contents
1. [How it works](https://github.com/runaroundsam/ECE484IndividualProj/wiki#price-of-components)
2. [Components](https://github.com/runaroundsam/ECE484IndividualProj/wiki#components)
3. [Testing](https://github.com/runaroundsam/ECE484IndividualProj/wiki#testing)
4. [Demo](https://github.com/runaroundsam/ECE484IndividualProj/wiki#demo)

## How it works
The heart and soul of the launcher is the solenoid. This solenoid is controlled by the provided code on the main page. I used this [video](https://www.youtube.com/watch?v=RfrDtAEQ95c) as a reference for building this voltage controlled circuit. However, instead of using the 5v pin I used the Vin pin as the voltage source. This must be done in order to use a 12v solenoid because the USB can only provide 5v and it does so at the 5v pin. The Vin pin is supplied voltage from the barrel jack connector on the Arduino so I had to purchase a separate 12v DC adapter to power this project. I ended up covering the breadboard and Arduino that was mounted on the side with cardboard and decorating it with our beach theme and to tie it all together. 




## Components
Like previously mentioned, the main component is of course the 12v 2A 20N solenoid. I used cardboard to create a holder to keep the marble in place. 
![IMG_1516](https://github.com/runaroundsam/ECE484IndividualProj/assets/14362851/96f61f3c-70b5-4928-8823-f4fbf4f0f215)


The reference video linked in the "How it works" section has a parts list of the following: 1 Arduino, 1 Breadboard, 1 Solenoid (or 1 motor), 6 cables, 1 transistor IRF520, 1 diode 1N4007, 1 resistor of 330 ohm, 1 resistor of 2.2k ohm. I didn’t have a 2.2k ohm resistor so I used a 2k and two 100 ohms which worked the same. With this circuit, I added a push button to control when to activate the solenoid. 

![IMG_1514](https://github.com/runaroundsam/ECE484IndividualProj/assets/14362851/19227121-55d9-4cd6-bf6e-336b2d822478)




## Testing 
Testing this was definitely the most expensive part, both financially and in time. It's hard to know how hard a solenoid will push a marble and to create a perfect testing site is impossible to do by yourself unless you make something permanent. I started with 5N solenoids that were nowhere near powerful enough to make the marble up the slope of the pinball machine. Also, when testing the solenoid on a continuous loop where it just activates and then stops causes it to heat up very fast. If you try to recreate this yourself, don’t leave the solenoid activated for too long. The next hurdle was the pushbutton. Finding a cheap one may have not been the best idea because only one of the 8 push buttons I bought worked out of the box. 

## Demo 
A video of the launcher operating can be seen [here](https://youtube.com/shorts/8u2TXsQCtdo?feature=share). I load the ball and then press the button on the side that activates the solenoid and successfully launches the marble to the top of the field. 
