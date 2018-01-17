<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Burning the bootloader](#burning-the-bootloader)
  - [Step 1: Connect the ISP header on the target board to the Arduino Mega 2560 using 6 M/F jumper wires](#step-1-connect-the-isp-header-on-the-target-board-to-the-arduino-mega-2560-using-6-mf-jumper-wires)
  - [Step 2: Program the ArduinoISP sketch to the Arduino Mega 2560](#step-2-program-the-arduinoisp-sketch-to-the-arduino-mega-2560)
  - [Step 3: Flash the bootloader](#step-3-flash-the-bootloader)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Burning the bootloader

Before you can flash
firmware to the ATMega328P chip, you'll need to burn a bootloader using
an [ISP](http://en.wikipedia.org/wiki/In-system_programming) programmer
(note that you only need to do this once). Subsequent
programming/updating of the firmware can be done through the programming
header using an [FTDI
cable](http://www.digikey.com/product-detail/en/TTL-232R-5V/768-1028-ND/2003493).

If you don't have an ISP programmer, you can use another Arduino (in our
case, the Mega 2560 used by the control board) using the [ArduinoISP
sketch](http://arduino.cc/en/Tutorial/ArduinoISP). All you'll need are 6
Male/Female jumper wires (e.g.,
<https://www.sparkfun.com/products/9140>).

## Step 1: Connect the ISP header on the target board to the Arduino Mega 2560 using 6 M/F jumper wires

ISP headers have the following pinout:

![](http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/BurningTheBootloader/6-pin%20ISP%20header.svg)

Using jumper wires make the connections in the following table:

| **Target board ISP header pin** | **Arduino Mega 2560 pin** | **Color of wire in photos** |
|---------------------------------|---------------------------|-----------------------------|
| 1: MISO | 50 | yellow |
| 2: VCC | +5V | red |
| 3: SCK | 52 | green |
| 4: MOSI | 51 | blue |
| 5: SS/RST | 53 | yellow |
| 6: GND | GND | black |

Here's a photo showing both
boards connected by jumper wires and ready for flashing:

![](http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/BurningTheBootloader/connecting_ISP_header.jpg)

Here's a close-up of the target board's ISP header:

![](http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/BurningTheBootloader/connecting_ISP_header_closeup_signal_generator.jpg)

and a close-up of the Arduino Mega 2560 connections (note that the +5V
and GND connections are not shown):

![](http://microfluidics.utoronto.ca/trac/dropbot/raw-attachment/wiki/BurningTheBootloader/connecting_ISP_header_closeup_mega.jpg)
## Step 2: Program the ArduinoISP sketch to the Arduino Mega 2560

1. If you haven't already, download and install the Arduino 1.0.x or
1.5.x IDE available [here](http://arduino.cc/en/Main/Software).
2. Make sure that the Arduino Mega 2560 is plugged into the USB port. 
3. From the "Tools/Port" menu, select the appropriate port that corresponds to
the Mega 2560. 
4. From the "Tools/Board" menu, select "Arduino Mega or Mega 2560". 
5. Load the "ArduinoISP" sketch from the menu: "File/Examples/ArduinoISP". 
6. Click the "Upload" button. 
7. Wait for the status message "Done Uploading."

## Step 3: Flash the bootloader

1. From the "Tools/Board" menu, select "Arduino Uno". 
2. From the "Tools/Programmer" menu, select "Arduino as ISP". 
3. From the "Tools" menu, select "Burn bootloader". 
4. After about a minute, the status message should say "Done burning bootloader".
