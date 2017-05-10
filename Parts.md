# Arduino
The Arduino microcontroller takes in input from the RF24, the mic and the push buttons and outputs to the RF24, the speaker and the LED. If the Arduino is in receiving data, then it will receive data from the RF24 or if the Arduino is transmitting data then the it will output data to the Arduino.
* Cost: $20
* Operating Voltage: 5 V
* 14 Digital Pins, 6 can PWM, pins 2,3 can be interrupt pins, pins 0,1 can do Serial Communication
* 6 Analog Pins
 

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/A000066-Arduino-Uno-TH-1front.jpg)

# nRF24L01
The RF24 is used to communicate between the two Arduinos wirelessly. They can either transmit or receive but they cannot both both at the same time.  
* Cost- $0.99
* Created: Nordic Semiconductor
* Range - 100 meters unobstructed
* 8 pins

Needs to be connected to 3.3 Volts NOT 5 Volts. 5 Volts will fry it. The nRF24L01 is used along with others in order to transmit and receive data to one another. Since these are transceivers, they can transmit or receive but they cannot do both at the same time.

The way the pins are connected to the Arduino board are:

* VCC is connected to 3.3 Volts
* GND is connected to ground
* CE is connected to pin 9
* CS is connected to pin 10
* MOSI is connected to pin 11
* SCK is connected to pin 13
* MISO is connected to pin 12
* IRQ pin is not used

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/rf24layout.jpg)

# Mic
Allows the user to talk into for the Arduino to process. This mic has a built in amplifier to circuit to help process audio input
* Supply voltage: 2.7V - 5.5V
* Response frequency: 20 Hz - 20 KHz
* Low Input-Refered Noise Density: 30 nV / sqrt(Hz), where sqrt means square root
* Gain: Ground -> 50 dB, VCC -> 40 dB, Float -> 60 dB, float means that the wire is not connected to anything
* Out: The processed data goes to the Arduino to be further processed  
* AR pin is not used

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/1713-00.jpg)eaker

# Speaker
Allows the user to hear the audio input from other radios. 
* Sound output: 97 dB
* Frequency: 800 - 10,000 Hz
* Impedance: 8 Ohms
* One pin is connected to pin 9 and the other to pin 10, whenever a transmission comes in, pin 9 is set to ground so a complete circuit is made, other pin reads filtered audio from the RF24  
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/clio-emt-speaker.png)

# Seven Segment Display


![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/7-segment-LED-display-pinout-image.png)
# 595 Shift Register

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/574px-SN74HC595-pinout.png)
# Push Button

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/00097-03-L.jpg)
# LED 

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/led.png)
