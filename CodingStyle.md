# Coding Style Guide

The [DropBot](http://microfluidics.utoronto.ca/dropbot) project contains
various software components written in either C++ (e.g., Arduino
firmware and host proxies for the ControlBoard and other hardware
modules) and Python (e.g., the
[Microdrop](http://microfluidics.utoronto.ca/microdrop) UI and wrappers
for hardware proxies). Both the Python and Arduino ecosystems have their
own style guidelines (e.g., Python's PEP8^\[\#1 1\]^ and Arduino's style
guide^\[\#2 2\]^ and API style guide^\[\#3 3\]^).

One option would be to use the Arduino style for all C++ code and PEP8
for all Python code.

#### Pros:

  - People familiar with programing Arduino and/or Python don't have to
    learn a new style
  - C++/Python libraries used outside of the \!DropBot project would
    adhere to those communities' conventions (e.g., the \!RemoteObject
    class)

#### Cons:

  - Lack of consistency within the \!DropBot project. The same variable
    would have a \`mixedCase\` name in the C++ code (e.g.,
    numberOfChannels), but a \`lower\_case\_with\_underscores\` name in
    the corresponding Python wrapper (e.g., number\_of\_channels).
  - People have to learn and remember two separate styles

We chose to prioritize consistency across our code base and adopted a
compromise between PEP8 and the Arduino style guides for both C++ and
Python code. Where these styles conflict (e.g., naming conventions), we
generally defer to PEP8 since the majority of the \!Microdrop/DropBot
code is written in Python. This has the benefit that it reduces naming
collisions on the Arduino, which has a cluttered global namespace.

### For Python code

  - Follow PEP8 conventions

### For C++/Arduino code

  - Use \`CamelCase\` for C++ file names, consistent with Arduino
    conventions (e.g., \`DMFControlBoard.cpp\`)
  - Use a trailing underscore for member variables (e.g.,
    \`DMFControlBoard::number\_of\_channels\_\`)
  - In contrast to the Arduino guidelines, prefer explicit type names
    (e.g., \`uint16\_t\` vs \`int\`, \`uint32\_t\` vs \`long\`). Since
    we are writing C++ code for both the Arduino and PC and the size of
    these data types may change between processors/compilers, it is
    better to be explicit.
  - Use 2 spaces for indentation (no tabs\!). This is the default for
    the Arduino IDE. It differs from PEP8, but most editors will allow
    you to set the indentation level based on the file extension so you
    can easily use 4 spaces for Python code and 2 spaces for C++ code.

### For Both Python and C++/Arduino code

  - Follow PEP8 naming conventions (variable and function names use
    \`lower\_case\_with\_underscores\`, class/struct names use
    \`CamelCase\`, constants use \`CAPITALS\_WITH\_UNDERSCORES\`)

### References

1\. [Span(id=1)](Span\(id=1\) "wikilink")
[PEP8](http://legacy.python.org/dev/peps/pep-0008/). 2.
[Span(id=2)](Span\(id=2\) "wikilink") [Arduino Style
Guide](http://arduino.cc/en/Reference/StyleGuide). 3.
[Span(id=3)](Span\(id=3\) "wikilink") [Arduino API Style
Guide](http://arduino.cc/en/Reference/APIStyleGuide). 4. [Google C++
Style
Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)
5. Ticket \#3.
