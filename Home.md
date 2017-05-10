## Overview
My goal with this project was to get wireless audio communication between two Arduinos. The idea was to see if a RF24 can send audio transmission to another with as minimal noise as possible. In order to allow for different radio channels, two buttons where added to change change the channel so the user is not broadcasting to every radio. A seven segment display was added so the user would not have to open a serial monitor or guess what channel they were on.   

## Description
This project uses two Arduinos with two nRF24L01 to achieve two way communication. Each Arduino has their own radio number in order to allow one to one communication. On each radio, there is a button that when pushed, allows the user to transmit to other Arduinos. There are two more buttons to the left of the transmission button that changes what channel the Radio is listening on. When the transmission button is pressed and the right channel is selected, the LED on the other Arduino should light up telling the user that a radio is transmitting on this channel. The current channel that the radio is on is displayed on a seven segment display that changes when the channel changes.

## Circuit Diagram
The circuit is shown below, it is a little messy but there are a lot of colors to make it easier to follow. Every radio will have the same circuit diagram with a default channel of 1.
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/ECE387%20Circuit%20Diagram.png)