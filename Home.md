## Pages
1. [Home](https://github.com/gskidd/nRF24L01-Two-Way-Radio/wiki) 
2. [Parts](https://github.com/gskidd/nRF24L01-Two-Way-Radio/wiki/Parts) 


## Overview
My goal with this project was to get wireless audio communication between two Arduinos. The idea was to see if a RF24 can send audio transmission to another with as minimal noise as possible. In order to allow for different radio channels, two buttons where added to change change the channel so the user is not broadcasting to every radio. A seven segment display was added so the user would not have to open a serial monitor or guess what channel they were on.   

## Description
This project uses two Arduinos with two nRF24L01 to achieve two way communication. Each Arduino has their own radio number in order to allow one to one communication. On each radio, there is a button that when pushed, allows the user to transmit to other Arduinos. There are two more buttons to the left of the transmission button that changes what channel the Radio is listening on. When the transmission button is pressed and the right channel is selected, the LED on the other Arduino should light up telling the user that a radio is transmitting on this channel. The current channel that the radio is on is displayed on a seven segment display that changes when the channel changes.

## Circuit Diagram
The circuit is shown below, it is a little messy but there are a lot of colors to make it easier to follow. Every radio will have the same circuit diagram with a default channel of 1.

![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/ECE387%20Circuit%20Diagram.png)

* Left button is connected to to analog pin A0
* Middle button is connected to digital pin 3 (can be connected to 2 instead)
* Right button is connected to digital pin 2 (can be connected to 3 instead)
* The 595 8-bit shift register is connected to pins 0,1 and 5
* The LED is connected to pin 6
* The RF24 is connected to pins 7, 8, 11, 12 and 13
* The speaker is connected to pins 9 and 10

## Code explanation
### Audio Filtering
This project uses the RF24 library along with RF24 Audio Library. I adopted code from the RF24 Audio library and added some of my own to expand the capabilities of what I could do. The rfAudio.begin() is important in getting transmitting and receiving audio signals. When this line is called, the program goes to library and then the library sets up the pipes and helping with transmitting and receiving.  
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/rfAudioBegin.PNG)

### Main Loop
The loop is where the switching between Radio Channels is carried out. The variable radioCom stores the value of what value the radio channel is set to. Inside the if statements is another if statement checking to see if the radio is still on the same radio channel. If it does not, the program set the channel to the value of radioCom and then sets the seven segment display to that channel. In the shiftout, there is a value at the end that says 6 or 91. Since I have a cathode cathode, the binary value to shift bits into the seven segment display is 6 (0000110 in binary) to get 1 and 91 (01011011 in binary) to get two. The code uses most significant bit first so for 91, the first bit that is shifed in is 0 first into g, then 1 and so on until all eight bits are shifted in.  
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/loopTwoWayRadio.PNG)

### Interrupts
The interrupts are used to set the comRadio valriable which determines which channel the radio will transmit and listen on. The interrupts are defined in the setup as pins 2 and 3 since I am using the Arduino Uno. They are set as interrupts with the attachInterrupt function and are set to change. When change is detected such as a button press to complete a circuit, the interrupt runs the function assigned to that 
 
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/Capture.PNG)
![](https://github.com/gskidd/nRF24L01-Two-Way-Radio/blob/master/Project%20Pictures/InterruptsTwoWayRadio.PNG)

## Video Demo
Link to the demo video can be found
[here](https://www.youtube.com/watch?v=jeXoxPUJ_J8&feature=youtu.be&ab_channel=GabrielSkidmore).

In the video I made the mistake of taking a vertical video instead of a horizontal one so the video is a little narrow. What the video is showing is me pressing the channel buttons and watching the Arduinos change channels. When they were on the same channel, transmission was successful but when they were on different channels, there was nothing to hear the transmission. 

## Difficulties and Results
One difficulty that I ran into was getting the radios to communicate continuously but after some time, the transmission and receiving would cut out. I believe this was due to the Arduino only having so much RAM and the cap was reached when the radio cut out. In the code, I tried to fix this by converting all the ints to shorts until I found out that Arduino treats them both the same. In the code, I try to limit the need for the RAM in using as much as I can for mostly radio transmission and receiving. Another problem that I ran into was not having debounced buttons. Since my buttons are not debounced, whenever they are clicked, several interrupts may get detected. I deal with this by having the buttons only setting a value where multiple interrupts wont effect it.

The program runs perfectly in transmitting and receiving data for both radios. The channel selection with interrupts, the shoft register and the seven segment display are my contributions to this libray. Figuring out which libraries were compatible took some time because of the number of RF24 libraries that are made. I also tried to see if I could have an Arduino that would know how many nodes connected to the channel but proved not poosible because it had to use the Rf24 that was also transmitting and receiving the audio. To fix this, I would have used a separate Arduino that only uses the Arduino RF24 Mesh library to see how many nodes are on the channel but I didn't have a third Arduino to use. 

## Sources

1. ManiacBug's RF24 libray: https://github.com/maniacbug/RF24
2. TMRh20's RF24 Audio library:  https://github.com/TMRh20/RF24Audio
3. All Library documentation: http://tmrh20.github.io/
4. Optimized (2014) RF24 Lib Source Code: https://github.com/TMRh20/RF24
5. Optimized (2014) RF24 Network Lib: https://github.com/TMRh20/RF24Network


