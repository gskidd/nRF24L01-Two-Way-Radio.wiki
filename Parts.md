## Pages
1. [Home](https://github.com/gskidd/nRF24L01-Two-Way-Radio/wiki) 
2. [Parts](https://github.com/gskidd/nRF24L01-Two-Way-Radio/wiki/Parts) 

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
Used to display which channel the Arduino is listening on
* There are two different types which are common cathode and common anode, common cathode connects com pin to GND while the common Anode connects com pin to VCC (I used the common cathode one)
* 220 ohm resistance with each LED

Description of which LED is which is shown below

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/7-segment-LED-display-pinout-image.png)

# 595 Shift Register
Used to shift bit so less data pins can be used on the Arduino
* 8 bit
* Operates between 2 V to 6 V Qa, Qb, ... , Qh are pins where pins are shifted down
* Pin 11 is SRCLK and is the latch pin  
* Pin 12 is RCLK and is the clk that shifts bits
* Pin 14 is SER  and is the data pin tat either reads a 1 or a 0

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/574px-SN74HC595-pinout.png)
# Push Button
The first button to the left is connected to the Analog pin A0 on the Arduino to tell the Arduino that the user wants to transmit. The middle button is used with the first interrupt to change the radio channel to 1. The right button is used with the second interrupt to change the radio channel to 2. Middle button is connected ti pin 2 of the Arduino and the right button is connected to pin 3 of the Arduino

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/00097-03-L.jpg)
# LED 
The LED is used to tell the user that there is a radio transmitting on there channel. If the LED is on, there is an imcoming transmission. If the LED is off, there no one is tranmitting on the radios channel.
* Connected to Pin 6 on the Arduino

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/led.png)


