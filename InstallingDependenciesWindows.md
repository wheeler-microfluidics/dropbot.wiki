## Installing MinGW

Compiling the `dmf-control-board-firmware` host driver requires
[`mingw==1.908.0-4.4.1-2`](https://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/Previous/1.908.0/)
rather than the lastest `MinGW` release. Otherwise, the following
error occurs:

`# error "Threading support unavaliable: it has been explicitly disabled with BOOST_DISABLE_THREADS"`

See
[here](http://stackoverflow.com/questions/8297652/error-boost-disable-threads)
for more details.

`1. Download and install the `[`setup file`](https://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/Previous/1.908.0/tdm-mingw-1.908.0-4.4.1-2.exe/download)`.`  
`2. Uncheck the box "Check for updated version".`  
`3. Install with the default options.`  
`4. When the installer is finished, add "C:\MinGW\bin" to your path.`

## Installing boost

Normally, you have to download and compile the
[Boost](http://www.boost.org/) libraries from source; however, it's much
easier to just use a [pre-compiled
binary](http://microfluidics.utoronto.ca/software/boost-1.46.1-py2.7-gcc4.4.1.zip).
Extract the zip file to "C:\boost" and add "C:\boost\stage\lib" to
your path.

## Installing the Arduino IDE

Download and install the [Arduino
IDE](http://downloads.arduino.cc/arduino-1.0.5-r2-windows.exe).

## Installing the OneWire library

[OneWire](http://www.arduino.cc/playground/Learning/OneWire) is a
proprietary communications standard for communicating with a family of
affordable sensors (e.g., temperature, humidity, etc.). Download and
extract the contents of
[this](http://www.pjrc.com/teensy/arduino_libraries/OneWire.zip) zip
file to "C:\Program Files\Arduino\libraries\OneWire" (or
"C:\Program Files (x86)\Arduino\libraries\OneWire" for a 64-bit
computer).

## Installing the AdvancedADC library

This library provides a high-level API for accessing advanced features
of the analog-to-digital converter on the Arduino Mega 2560. This is
necessary to achieve the high sampling rates necessary for impedance
sensing. Download and extract the contents of
[this](https://github.com/wheeler-microfluidics/arduino___advanced_adc_library/archive/master.zip)
zip file to "C:\Program Files\Arduino\libraries\AdvancedADC" (or
"C:\Program Files (x86)\Arduino\libraries\AdvancedADC" for a 64-bit
computer).

## Installing the TimerThree library

Unzip the
[TimerThree](https://www.pjrc.com/teensy/arduino_libraries/TimerThree.zip)
library to "C:\Program Files\Arduino\libraries\TimerThree" (or
"C:\Program Files (x86)\Arduino\libraries\TimerThree" for a 64-bit
computer).
