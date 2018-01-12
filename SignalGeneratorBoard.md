# Signal generator board

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Signal generator board](#signal-generator-board)
  - [Firmware](#firmware)
    - [Flashing](#flashing)
  - [Hardware](#hardware)
    - [Jumpers](#jumpers)
    - [Calibration](#calibration)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The signal generator board produces sine waves at voltages up to 20
Vpk-pk and frequencies ranging from 100 Hz to 50 kHz. It communicates
with the \[ControlBoard Control Board\] over the
\[CommunicationBusRibbonCable Communication Bus Ribbon
Cable\].

[Image(http://microfluidics.utoronto.ca/dropbot/media/signal\_generator\_board/small/Signal\_Generator\_Board\_v1.2(front).jpg,
link=http://microfluidics.utoronto.ca/dropbot/media/signal\_generator\_board/Signal\_Generator\_Board\_v1.2(front).jpg,
300px)](Image\(http://microfluidics.utoronto.ca/dropbot/media/signal_generator_board/small/Signal_Generator_Board_v1.2\(front\).jpg,_link=http://microfluidics.utoronto.ca/dropbot/media/signal_generator_board/Signal_Generator_Board_v1.2\(front\).jpg,_300px\) "wikilink")
[Image(http://microfluidics.utoronto.ca/dropbot/media/signal\_generator\_board/small/Signal\_Generator\_Board\_v1.2(back).jpg,
link=http://microfluidics.utoronto.ca/dropbot/media/signal\_generator\_board/Signal\_Generator\_Board\_v1.2(back).jpg,
300px)](Image\(http://microfluidics.utoronto.ca/dropbot/media/signal_generator_board/small/Signal_Generator_Board_v1.2\(back\).jpg,_link=http://microfluidics.utoronto.ca/dropbot/media/signal_generator_board/Signal_Generator_Board_v1.2\(back\).jpg,_300px\) "wikilink")

## Firmware

You can download the firmware
[here](http://microfluidics.utoronto.ca/downloads/signal_generator_firmware-v0.2.2.zip).

### Flashing

1\. If you have not previously burned a bootloader to the ATMega328P
chip, follow \[BurningTheBootloader these instructions\]. 2. To flash
the firmware using the Arduino IDE, the package needs to be extracted to
a folder called "signal\_generator" (the folder has to have the same
name as the "\*.ino" sketch file contained within it). 3. Connect the
SignalGeneratorBoard to your computer using the FTDI cable making sure
that you have the header in the right orientation (see photo
below):

[Image(signal\_generator\_board\_programming.jpg)](Image\(signal_generator_board_programming.jpg\) "wikilink")

4\. If the signal generator is being powered by the \!DropBot's power
supply (i.e., if you're updating the firmware in an assembled system and
it is being powered over the \[CommunicationBusRibbonCable communication
bus ribbon cable\]), make sure that the "USB\_POWER" jumper is removed.
If the board is not being powered (i.e., the power LED is off), you will
need to connect the "USB\_POWER" jumper to supply power from the FTDI
cable. 5. Open the sketch file ("signal\_generator.ino") in the Arduino
IDE (either 1.0.x or 1.5.x versions should work). 6. Choose the port
corresponding to the SignalGeneratorBoard in the "\!Tools/Port" menu and
select "Arduino Uno" from the "\!Tools/Board" menu. 7. Press the
"Upload" button to compile and upload the firmware to the board.

## Hardware

You can download the [KiCAD](http://www.kicad-pcb.org) designs for the
signal generator board
[here](http://microfluidics.utoronto.ca/git/kicad___signal_generator_board.git).

### Jumpers

The signal generator board has 2 jumpers:

1\. The "USB\_POWER" jumper powers the board from the +5V line of the
FTDI programming headers. This should only be connected if the
\[CommunicationBusRibbonCable communication bus ribbon cable\] is
disconnected or if the \!DropBot power supply is off. 2. The
"5Vp-p/20Vp-p selection jumper" sets the output voltage range. Normally,
the "20Vp-p" option should be selected, however, this relies on having
+/- 12V supplied over the \[SignalGeneratorPowerCable signal generator
power cable\].

### Calibration

1\. Make sure the "USB Power" jumper on the signal generator board is
**not** connected, i.e., jumper should 'not' be connecting the two pins.
2. Connect the signal generator board to the computer using the FTDI
cable. 3. Use a serial terminal (e.g., the one provided by the Arduino
IDE) to set the waveform frequency and voltage, to 1 kHz and 1 Vrms  4.
Using an oscilloscope, measure the RMS voltage of the output. 5. If the
voltage on the scope does not match the specified waveform RMS voltage,
adjust pot 3 using the serial interface, i.e., . Increasing x will
reduce the voltage. 6. Now set the frequency to 10 kHz:  7. Adjust the
high frequency amplitude correction until the output voltage is 1 Vrms,
i.e.,
