\= Test board =

The test board is used to calibrate the impedance sensing circuit on the
ControlBoard and for testing switches on the
\[\[HighVoltageSwitchingBoard|high voltage switching boards\]\].

\[\[http://microfluidics.utoronto.ca/dropbot/media/test\_board.jpg\]\]

\== Hardware ==

You can download the \[http://www.kicad-pcb.org KiCAD\] files for the
test board
\[http://microfluidics.utoronto.ca/git/kicad\_\_\_dropbot\_test\_board.git
here\].

\=== Sourcing capacitors ===

The BOM for the test board lists capacitance values for each of the 40
channels with capacitance ranging from 1 pF to 1.5 nF (2 copies of
each). Since not all capacitors are available from
\[http://www.digikey.com/ ​Digi-Key\], it may be necessary to source
capacitors from multiple vendors. These capacitors should have the
following features: \* 1206 SMD capacitors (size) \*
\[http://en.wikipedia.org/wiki/Ceramic\_capacitor\#Class\_1\_ceramic\_capacitors
NP0/C0G type\] (minimal frequency/temperature dependence) \* a voltage
rating of \>= 100V.

Here’s a list of capacitors pre-filtered according to the above
requirements:

  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.0e-12%20TO%201.0e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    1.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.5e-12%20TO%201.5e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    1.5
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B2.2e-12%20TO%202.2e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    2.2
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B3.3e-12%20TO%203.3e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    3.3
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B4.7e-12%20TO%204.7e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    4.7
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B6.8e-12%20TO%206.8e-12%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    6.8
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.0e-11%20TO%201.0e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    10.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.5e-11%20TO%201.5e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    15.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B2.2e-11%20TO%202.2e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    22.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B3.3e-11%20TO%203.3e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    33.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B4.7e-11%20TO%204.7e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    47.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B6.8e-11%20TO%206.8e-11%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    68.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.0e-10%20TO%201.0e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    100.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.5e-10%20TO%201.5e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    150.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B2.2e-10%20TO%202.2e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    220.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B3.3e-10%20TO%203.3e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    330.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B4.7e-10%20TO%204.7e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    470.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B6.8e-10%20TO%206.8e-10%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    680.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.0e-09%20TO%201.0e-09%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    1000.0
    pF\]
  - \[http://octopart.com/search?filter%5Bfields%5D%5Bcategory\_uids%5D%5B%5D=f8883582c9a8234f\&filter%5Bfields%5D%5Bspecs.voltage\_rating\_dc.value%5D%5B%5D=%5B100%20TO%20*%5D\&filter%5Bfields%5D%5Bspecs.case\_package.value%5D%5B%5D=1206\&filter%5Bfields%5D%5Bspecs.dielectric\_characteristic.value%5D%5B%5D=C0G%2FNP0\&filter%5Bfields%5D%5Bspecs.capacitance.value%5D%5B%5D=%5B1.5e-09%20TO%201.5e-09%5D&=\&sortby=score%20desc\&start=0\&filter%5Bfields%5D%5Bavg\_avail%5D%5B%5D=%5B1%20TO%20*%5D
    1500.0 pF\]
