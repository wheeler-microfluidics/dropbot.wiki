## Installing the Arduino IDE

There is a known problem compiling the firmware with recent versions of
the Arduino software (\>1.0); however, Version 0023 is known to work.
Download the zip file
[32bit](http://files.arduino.cc/downloads/arduino-0023.tgz) or
[64bit](http://arduino.googlecode.com/files/arduino-1.0.1-linux64.tgz)
and extract the contents to "/home/**username**/arduino". You will also
need to fix a bug in this code which prevents us from compiling code
that uses the *math.h* library. Comment out line 79 in the file
"/home/**username**/arduino/hardware/arduino/cores/arduino/wiring.h" so
that it looks like this: 

`// #define round(x)     ((x)>=0?(long)((x)+0.5):(long)((x)-0.5))`

## Installing the OneWire library

[OneWire](http://www.arduino.cc/playground/Learning/OneWire) is a
proprietary communications standard for communicating with a family of
affordable sensors (e.g., temperature, humidity, etc.). Download and
extract the contents of
[this](http://www.pjrc.com/teensy/arduino_libraries/OneWire.zip) zip
file to "/home/**username**/libraries/OneWire".
