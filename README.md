
# Speech Capture module 

(work in progress)

This is a small description of what I intend to build:

## Hardware Part 		

I'm going to use an ESP-32. Its responsibility is to capture audio (thread 1) (Microphone module via ESP32) and send it over via Bluetooth (thread 2). 
 
I'll add a button-triggered interrupt that when clicked (small amount of time) it would allow other the device to toggle recording. When hold (long amount of time) it would turn off Bluetooth.

Capturing would be done using a microphone module. 

## Software Part

I'll have a python script receiving said data and translating it to sound.
