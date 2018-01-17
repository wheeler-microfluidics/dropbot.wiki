Making a DropBot system
========================

!!! DISCLAIMER !!!
------------------

DropBot is a “research” instrument in a beta stage of development. Several
DropBot systems have been built and are in daily operation in the [Wheeler
lab](http://microfluidics.utoronto.ca). We provide the design to the
microfluidics community with no warranty or guarantees in the hopes that some
people will find it useful. This information is provided “as is”. No
responsibility is accepted for any damage, injury or death as a result of
assembling a DropBot system or using the information on this website.

Working with Digital Microfluidics involves high voltage (&gt;100VAC). Only
persons who are competent at electronics assembly and who understand the
dangers of high voltages should attempt to assemble a DropBot. Safe assembly
and operation is the user’s responsibility. The assembled unit must be properly
enclosed to prevent contact with high voltages and kept out of the reach of
children. Keep the electronics away from liquids.

We are constantly seeking ways to improve DropBot. If you have any ideas to
make it more functional, easier to use, cheaper, or [[safer|Safety]], please
[log an issue](https://github.com/wheeler-microfluidics/dropbot/issues) or send an
email to the [developer
list](https://groups.google.com/forum/#!forum/dropbot-dev).

Bill of materials
-----------------

### PCBs

For convenience, the [KiCAD](http://www.kicad-pcb.org/) files,
[gerbers](http://en.wikipedia.org/wiki/Gerber_format), and Bill of Materials
(BOM) for all circuit boards are bundled in a single [electronics zip
file](http://microfluidics.utoronto.ca/downloads/dropbot_electronics_v2.1.6.zip).
To order the bare PCBs, you will need to send gerber files for each of the
board designs to a PCB manufacturer. If you're looking for a good program for
viewing gerber files, we recommend the free/open-source
[gerbv](http://gerbv.geda-project.org/).

To simplify the PCB ordering process and to save money, the zip file contains a
file called which contains all of the boards merged onto a single 14.5" x 10"
panel. This should qualify for the [Gold Phoenix 155 sq. in., 2-layer special
price](http://www.goldphoenixpcb.com/singlepage.php?tg=specialprice) ($110 +
additional fees for a multi-project panel and complex shapes). The default
board options are fine, but you can pay extra if you want a color other than
green and/or to get a silk screen layer on the bottom (which is a good idea).
The merged gerber panel includes 2 [[ControlBoards|ControlBoard]], 2
[[Signal Generator Boards|SignalGeneratorBoard]], 4 [[High-Voltage Switching Boards|HighVoltageSwitchingBoard]], 2 [[120 Channel Device Connector boards|120ChannelDeviceConnector]], 3 [[Test Boards|TestBoard]], and 4
[[Anti-Aliasing Filter Shields|AntiAliasingFilterShield]]. Not all of these boards
are needed for a working system (e.g., there's an extra copy of each of the
required boards, and the TestBoard are optional). If you want to create a
custom panel (e.g., if you want to change the number of copies of the various
boards or change the panel size), we've written [a blog
post](http://microfluidics.utoronto.ca/dropbot/2014/07/30/panelizing-pcbs-with-gerbmerge/)
that explains the process.

![](http://microfluidics.utoronto.ca/dropbot/media/dropbot-merged-gerber.jpg)

You'll need to solder the PCBs yourself, or alternatively, you can have them assembled by a 3rd party (e.g., [Gold Phoenix](http://www.goldphoenixpcb.com/html/asmprice/SMT-Specials.html)), though assembly can be prohibitively expensive for small volumes. If you do decide to have boards assembled by Gold Phoenix, you may be able to save on the stencil fee (~$200/board design), since they should have stencils on file from previous orders. Note that each of the following links points to a zip files that was used to fabricate batch of a single design (Note that the files and BOMs have been updated to fix some errors, but the stencils should remain unchanged).

-   control board v2.1.1: [RYFO01CAO17242](https://github.com/wheeler-microfluidics/kicad___dmf_control_board/archive/master.zip)
-   signal generator board v1.2: [RYFO01CAO17243](https://github.com/wheeler-microfluidics/kicad___signal_generator_board/archive/master.zip)
-   40-channel HV switching board v2.1: [RYFO01CAO17241](https://github.com/wheeler-microfluidics/kicad___40-channel_HV_switching_board/archive/master.zip)

In the past, we've always soldered the [[120 Channel Device Connector board|120ChannelDeviceConnector]],
[[Extension Module Proto Board|ExtensionModuleProtoBoard]] and [[Test Board|TestBoard]] by
hand, so there are no stencils on file. If you decide to get any of these
assembled, please post the stencil reference number here. Also, some of the
parts on the included Bills of Materials are highlighted in red, which
indicates that they are not to be placed during assembly. This is because they
either are not soldered (e.g., shunt jumpers) or they are parts that cannot be
sourced from [Digi-Key](http://www.digikey.com) (e.g., [the Arduino Mega
stackable headers](http://imall.iteadstudio.com/im120531023.html)). For those
parts not available from [Digi-Key](http://www.digikey.com), you can either
make arrangements to mail these to Gold Phoenix prior to assembly (in which
case you can remove the red highlighting), or you can solder them yourself
afterwards.

#### Tips for soldering

If you're soldering the [[120-Channel Device Connector board|120ChannelDeviceConnector]]
yourself, check out [this page](https://sites.google.com/a/lbl.gov/dmf-at-the-foundry/home/dropbot/pogo-pin-circuit-board)
for some helpful tips.

### Mechanical parts

The two mechanical sub-components are the [[DropBot case|DropBotCase]]
and the [[120ChannelDeviceConnector board|120ChannelDeviceConnector]]. The
case is designed to be laser cut from 3mm acrylic. The pogo pin connector has
some laser cut parts and others that are 3D printed. If you don't have access
to a laser cutter or 3D printer, you can order these parts from online
suppliers like [Ponoko](http://www.ponoko.com/) or
[Shapeways](http://www.shapeways.com/) or find a local printer at
[makexyz](http://www.makexyz.com/).

### Other

Most other parts can be obtained from either [McMaster-Carr](http://www.mcmaster.com/) or [Digi-Key](http://www.digikey.com). Some of the cable assemblies can be ordered from [Samtec](http://www.samtec.com/), but others must be assembled.

| **Quantity**      | **Description**                                                  | **Source**                                                                                                 |
|-------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| 1                 | Control board                                                    |[Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/ControlBoard)                                                                 |
| 1                 | Anti-aliasing filter shield                                      | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/AntiAliasingFilterShield)                                                    |
| 1                 | Signal generator board                                           | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/SignalGeneratorBoard)                                                         |
| 3                 | High-voltage switching board                                     | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/HighVoltageSwitchingBoard)                                                    |
| 1                 | 120-channel pogo pin board                                       | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/120ChannelDeviceConnector#pogo-pin-circuit-board)                                |
| 1                 | Set of laser cut parts for the case                              | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/DropBotCase#laser-cut-parts)                                                                 |
| 1                 | Set of laser cut parts for the 120-channel device connector      | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/120ChannelDeviceConnector#laser-cut-parts)                                     |
| 1                 | Set of 3D printed parts for the 120-channel device connector     | [Fabricate PCBs and solder](https://github.com/wheeler-microfluidics/dropbot/wiki/120ChannelDeviceConnector#3d-printed-parts)                                    |
| 1                 | Micro ATX power supply<sup>1</sup>                                        |                                                                                                            |
| 4                 | Machine screw (6-32, 1/4") for securing ATX power supply to case | [McMaster-Carr](http://www.mcmaster.com/#91735a144)                                                        |
| 23                | Machine screw (M3, .5mm pitch, 16mm)                             | [McMaster-Carr](http://www.mcmaster.com/#92000A126)                                                        |
| 4                 | Machine screw (M3, .5mm pitch, 12mm)                             | [McMaster-Carr](http://www.mcmaster.com/#92000A122)                                                        |
| 19                | Machine screw (M3, .5mm pitch, 8mm)                              | [McMaster-Carr](http://www.mcmaster.com/#92000A118)                                                        |
| 34                | Thin hex nut (M3, .5mm pitch, 1.8mm height)                      | [McMaster-Carr](http://www.mcmaster.com/#90695a033)                                                        |
| 4                 | Rubber foot (1/4" hole, 1/8" deep)                               | [McMaster-Carr](http://www.mcmaster.com/#1670k2)                                                           |
| 1                 | Arduino Mega 2560                                                | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=1050-1018-ND)                  |
| 2                 | Female threaded hex standoff (M3, .5mm pitch, 20mm)              | [Digi-Key](http://www.digikey.com/product-search/en?KeyWords=24437K-ND)                                    |
| 4                 | Female threaded hex standoff (M3, .5mm pitch, 12mm)]             | [Digi-Key](http://www.digikey.com/product-search/en?KeyWords=24434K-ND)                                    |
| 8                 | Male/female threaded hex standoff (M3, .5mm pitch, 15mm)]        | [Digi-Key](http://www.digikey.com/product-search/en?KeyWords=AE10785-ND)                                   |
| 1                 | BNC to alligator clip cable                                      | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=BKCC-21-ND)                    |
| 9 feet (optional) | Expandable cable sleeving 3/8" black                             | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=1030-1041-ND)                  |
| 3                 | .050" pitch, 40pos, 36" double row discrete wire cable assembly  | Samtec part # SFSD-20-28-G-36.00-DL-NDX                                                                    |
| 2                 | SMA cable assembly (50 ohm, RG 174, 100mm)                       | Samtec part # RF174-01SP1-01SP1-0100                                                                       |
| 1                 | SMA cable assembly (50 ohm, RG 174, 250mm)                       | Samtec part # RF174-01SP1-01SP1-0250                                                                       |
| 20 cm             | 10-conductor ribbon cable                                        | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=MC10G-5-ND)                    |
| 5                 | 10-position IDC connector sockets                                | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=OR908-ND)                      |
| 160 cm            | 18 gauge wire                                                    | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=CN101B-25-ND)                  |
| 2                 | 4x2 Molex Mini-Fit Jr. cable ends                                | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=WM3703-ND)                     |
| 16                | Mini-Fit Jr. female connection terminals (16AWG)                 | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=WM9155CT-ND)                   |
| 1                 | USB A-B cable                                                    |                                                                                                            |
| 1                 | High-voltage amplifier                                           | [Trek Model PZD700A](http://www.trekinc.com/products/PZD700A.asp) or similar                               |
| 1 (optional)      | Webcam for video overlay                                         | [Microsoft LifeCam Studio](http://www.microsoft.com/hardware/en-us/p/lifecam-studio/Q2F-00013) or similar  |

<sup>1</sup>The case can fit any power supply smaller than 125.0mm x 101.1mm x 65.5mm (assuming a clearance of 2mm on all sides). The only other requirement is that the power supply has at least 3 Molex 4-Pin connectors to power the HV switching boards. The following power supplies have been confirmed to fit: Diabolotek [PHD380M](http://www.amazon.com/gp/product/B002IF1VDK) and [PSDA320](http://www.amazon.com/gp/product/B002FPKLJ8), [Coolmax CM-300](http://www.amazon.com/Coolmax-M-ATX-Power-Supply-CM-300/dp/B000C1DXR4), [SilverStone Tech ST30SF](http://www.silverstonetek.com/product.php?pid=458) and [FSP FSP400-60GHS(85)](http://www.amazon.com/FSP-Certification-FSP400-60GHS-85-R/dp/B005CP07BA) (though this one [requires an adapter](https://groups.google.com/forum/#!topic/dropbot-dev/FAtFn-h8KyU)).

Connection diagram
------------------

![](http://microfluidics.utoronto.ca/dropbot/media/connection_diagram.jpg)

 1. 20-pin motherboard connector
 2. 4-pin Molex connectors
 3. [[Signal generator power cable|SignalGeneratorPowerCable]]
 4. [[Communication bus ribbon cable|CommunicationBusRibbonCable]]
 5. SMA cable assembly (50 ohm, RG 174, 250mm)
 6. SMA cable assembly (50 ohm, RG 174, 100mm) (x2)
 7. .050" pitch, 40pos, 36" double row discrete wire cable assembly (x3) 
 8. BNC cable to HV amplifier input 
 9. BNC to alligator clip cable 
 10. BNC cable from HV amplifier output 
 11. USB A-B cable to computer 
 12. Power supply cable 
 13. USB cable to computer

Tools required
--------------

| **Steps #** | **Description**          | **Source**                                                                             |
|-------------|--------------------------|----------------------------------------------------------------------------------------|
| 1, 6 and 7  | #1 Phillips screwdriver | [McMaster-Carr](http://www.mcmaster.com/#5791A36)                                       |
| 2           | Wire cutters             |
| 2           | Wire strippers           |
| 2           | Mini-Fit Jr. crimp tool  | [Digi-Key](http://search.digikey.com/scripts/DkSearch/dksus.dll?Detail&name=WM17551-ND) |
| 2           | Bench vise               |
| 4           | FTDI cable               | [Digi-Key](http://www.digikey.com/product-detail/en/TTL-232R-5V/768-1028-ND/2003493)    |

Assembly
--------

 - Step 1: [Install the Microdrop software](https://github.com/wheeler-microfluidics/microdrop/wiki/UserGuide#downloading-the-microdrop-software)
 - Step 2: [Install the control board plugin](https://github.com/wheeler-microfluidics/microdrop/wiki/UserGuide#installing-the-control-board-plugin)
 - Step 3: [Install the Arduino Mega 2560 driver](https://github.com/wheeler-microfluidics/microdrop/wiki/UserGuide#installing-the-device-driver)
 - Step 4. [[Burn a bootloader|BurningTheBootloader]] onto the signal generator board
 - Step 5. [[Flash the signal generator board firmware|SignalGeneratorBoard#Flashing]]
 - Step 6. [[Flash the control board firmware|TroubleshootingGuide#FlashingnewfirmwareontotheArduino]]
 - Step 7. Set the [[control board jumpers|ControlBoard#Jumpers]]
 - Step 8. Set the [[signal generator board jumpers|SignalGeneratorBoard#Jumpers]]
 - Step 9: [[Assemble the case|DropBotCase#Assemblyinstructions]]
 - Step 10: Build the [[signal generator power cable|SignalGeneratorPowerCable]] and [[communication bus ribbon cable|CommunicationBusRibbonCable]]
 - Step 11: [[Connect all PCBs and stuff the case|StuffTheCase]]
 - Step 12: Assemble the [[120-channel device connector|120ChannelDeviceConnector#Assembly]]

System calibration
------------------

 1. [[Signal-generator board calibration|SignalGeneratorBoard#Calibration]]
 2. [[Test switching boards|HighVoltageSwitchingBoard#Testchannels]]

**Note:** do not perform the following steps until you've confirmed that the
[[switching boards|HighVoltageSwitchingBoard]] are working. If one or more of
them have a short, applying a high-voltage signal may cause damage to the
electronics. Also, [avoid turning on the amplifier until after you have
launched
Microdrop](http://microfluidics.utoronto.ca/dropbot/2015/01/14/always-make-sure-that-the-amplifier-is-off-when-you-launch-microdrop/).

 1. [[Calibrate the high-voltage reference load|ControlBoard#Calibratehigh-voltagereferenceload]]
 2. [[Calibrate the device load|ControlBoard#Calibratedeviceload]]
