# \!DropBot v3 Development

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [\!DropBot v3 Development](#%5Cdropbot-v3-development)
  - [1\. HV switching](#1%5C-hv-switching)
    - [~~1a. Demonstrate switching of HV DC~~](#1a-demonstrate-switching-of-hv-dc)
      - [HV507 chip properties:](#hv507-chip-properties)
      - [Links:](#links)
    - [1b. Design proto board](#1b-design-proto-board)
    - [1c. Develop firmware to control HV switching from Python](#1c-develop-firmware-to-control-hv-switching-from-python)
    - [1d. Test maximum frequency (hardware and soft SPI)](#1d-test-maximum-frequency-hardware-and-soft-spi)
    - [1e. Modify device holder to accommodate PCBs](#1e-modify-device-holder-to-accommodate-pcbs)
    - [1f. Test moving drops](#1f-test-moving-drops)
    - [1g. Design PCB](#1g-design-pcb)
  - [2\. Integrated HV power source](#2%5C-integrated-hv-power-source)
    - [2a. Test HV boost converter](#2a-test-hv-boost-converter)
    - [2b. Modify design for digital control by Arduino](#2b-modify-design-for-digital-control-by-arduino)
    - [2c. Design PCB](#2c-design-pcb)
  - [Progress](#progress)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This page provides an overview of the new hardware development, broken
down into sub-tasks.

## 1\. HV switching

To reduce system cost, we plan to transition to DC switching
(transistors or a HV ASIC) instead of using expensive AC PhotoMOS
relays, which cost ~$5/channel. Ideally, we'd like to find: (a) an
inexpensive ASIC with (b) a large number of channels that is (c) capable
of switching voltages \>200 V at (d) frequencies of \>10 kHz. Our first
candidate chip is
[HV507](http://www.microchip.com/wwwproducts/Devices.aspx?product=HV507),
which costs [~$20 in small
quantities](https://octopart.com/search?q=hv507).

### ~~1a. Demonstrate switching of HV DC~~

#### HV507 chip properties:

`* Output voltage: 60-300 V (DC)`  
`* HV supply current (all pins high, 300V): 0.5mA`  
`* Max current per pin? (how is this defined for a capacitive load?)`  
`* Max current total? (how is this defined for a capacitive load?)`

We designed a PCB to test the HV507 chip ([KiCad files on
github](https://github.com/wheeler-microfluidics/kicad___64-channel_switching_board)).
The PCB takes a HV input and breaks out all control pins to a 5x2 header
(which we will connect to an Arduino to test). The HV outputs are
connected to pogo pins that are compatible with the standard \!DropBot
[[connector|120ChannelDeviceConnector]]
(one PCB can be connected to each side of the device, but it looks like
the connector will need to be modified a bit to allow clearance on one
of the sides).

We connected an 80V source to the HV pin and toggled all pins with an
Arduino ([sketch​](https://github.com/wheeler-microfluidics/HV507-Test-Sketch/blob/master/HV507_toggle.ino)), verifying that all
pins worked with an oscilloscope.

<img src="http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/DropBotV3Dev/64-channel%20switching%20board.jpg" height="300"> <img src="http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/DropBotV3Dev/switching%20board%20in%20connector.jpg" height="300"> <img src="http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/DropBotV3Dev/switching%20board%20header.png" height="200">

#### Links:

`* `[`HV507 product page`](http://www.microchip.com/wwwproducts/Devices.aspx?product=HV507)  
`* `[`Arduino SPI reference`](https://www.arduino.cc/en/Reference/SPI)  
`* `[`KiCad files`](https://github.com/wheeler-microfluidics/kicad___64-channel_switching_board)

### 1b. Design proto board

Build a proto board (based on the [[Extension Module Proto Board|ExtensionModuleProtoBoard]]) that can
control two HV507 PCBs
([[from 1a|DropBotV3Dev#1a-demonstrate-switching-of-hv-dc]] with 10-pin ribbon cables.

<img src="http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/DropBotV3Dev/HV507%20driver%20board%20prototype.jpg" height="300">

### 1c. Develop firmware to control HV switching from Python

### 1d. Test maximum frequency (hardware and soft SPI)

`* 64 bits x 2 (to switch on/off) = 128 bits/period`  
`* 8 MHz SPI: 8e6 bits/second / (128 bits/period) = 62.5 kHz (64-channels)`  
`* 4 MHz SPI: 4e6 bits/second / (128 bits/period) = 31.25 kHz (64-channels)`  
`* 2 MHz SPI: 2e6 bits/second / (128 bits/period) = 15.6 kHz (64-channels)`

How fast is shiftOutFast?

### 1e. Modify device holder to accommodate PCBs

### 1f. Test moving drops

### 1g. Design PCB

## 2\. Integrated HV power source

The HV switching module described above will need a power source.
Ideally, this would be something that could be powered from 5-12V (or
potentially from USB or a battery). Our first prototype will be based
off a [well known Nixie power
supply](http://desmith.net/NMdS/Electronics/NixiePSU.html) (the same
design used by the
[OpenDrop](http://www.gaudi.ch/GaudiLabs/?page_id=392)).

### 2a. Test HV boost converter

<img src="http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/DropBotV3Dev/Nixie%20driver.jpg" height="300")

### 2b. Modify design for digital control by Arduino

The output voltage of the boost converter is currently set by turning a
potentiometer screw. We would like to modify this circuit to provide
digital control (e.g., though a digital potentiometer). We can test this
by soldering wires to the board and connecting them to a breadboard
circuit +
Arduino.

### 2c. Design PCB

## Progress

`* Sept. 21, 2015 - 1a. Demonstrated toggling of switches between 0 and 80 V.`
