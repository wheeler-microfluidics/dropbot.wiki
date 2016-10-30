<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [120-channel device connector](#120-channel-device-connector)
  - [Pogo pin circuit board](#pogo-pin-circuit-board)
  - [Mechanical parts](#mechanical-parts)
    - [3D printed parts](#3d-printed-parts)
    - [Laser cut parts](#laser-cut-parts)
    - [Hardware](#hardware)
  - [Assembly](#assembly)
    - [Tools needed](#tools-needed)
    - [Step 1](#step-1)
    - [Step 2](#step-2)
    - [Step 3](#step-3)
    - [Step 4](#step-4)
    - [Step 5](#step-5)
  - [Lighting](#lighting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

120-channel device connector
============================

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/120-channel_device_connector.png)

Pogo pin circuit board
----------------------

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/pogo-pin_connector_board.png)

 - [Hardware designs](http://microfluidics.utoronto.ca/git/kicad___120-channel_pogo_pin_board.git)
 - If you're soldering this board yourself, check out [this page](https://sites.google.com/a/lbl.gov/dmf-at-the-foundry/home/dropbot/pogo-pin-circuit-board) for some helpful tips.

Mechanical parts
----------------

All parts are described in the [120-channel device connector repository](http://microfluidics.utoronto.ca/git/sketchup___120-channel_device_connector.git), which also contains \`stl\` files for all 3D printed parts and \`svg\` files for laser cut parts. The collection of files can be downloaded by clicking on the latest "snapshot" link.

### 3D printed parts

| **Quantity**   | **Description**   | **Image**                                                                                                      |
|------------------|---------------------|------------------------------------------------------------------------------------------------------------------|
| 1                | Base plate          | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/base_plate.png)
| 1                | Top plate           | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/top_plate.png)
| 2                | Hinge pins          | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/hinge_pin.png)
| 1                | Right clasp         | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/R_clasp.png)
| 1                | Left clasp          | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/L_clasp.png)
| 1                | Right camera arm    | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/R_camera_arm.png)
| 1                | Left camera arm     | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/L_camera_arm.png)
| 1                | Camera holder       | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/camera_holder.png)

### Laser cut parts

These parts should be cut from 3mm clear acrylic.

| **Quantity** | **Description** | **Image**                                                                                                       |
|----------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| 2              | Acrylic windows   | ![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/acrylic_window.png)

### Hardware

| **Quantity**   | **Description**                               | **Image**                                             |
| -------------- | --------------------------------------------- | ----------------------------------------------------- |
| 4              | Machine screw (M3, .5mm pitch, 8mm)           | ![M3x.5mmx8mm](https://www.mcmaster.com/mvA/Contents/gfx/ImageCache/920/92000A118p1-b01-digital@100p_635905730341152007.png)[McMaster-Carr](http://www.mcmaster.com/#92000A118) |
| 4              | Machine screw (M3, .5mm pitch, 12mm)          | ![M3x.5mmx8mm](https://www.mcmaster.com/mvA/Contents/gfx/ImageCache/920/92000A122p1-b01-digital@100p_635905731638612324.png)[McMaster-Carr](http://www.mcmaster.com/#92000A122) |
| 2              | Machine screw (M3, .5mm pitch, 16mm)          | ![M3x.5mmx8mm](https://www.mcmaster.com/mvA/Contents/gfx/ImageCache/920/92000A126p1-b01-digital@1x_635905710939463638.png)[McMaster-Carr](http://www.mcmaster.com/#92000A126)   |
| 12             | Thin hex nut (M3, .5mm pitch, 1.8mm height)   | ![M3x.5mmx8mm](https://www.mcmaster.com/mvA/Contents/gfx/ImageCache/906/90695A033p1-b01-digital@1x_635930395585344320.png)[McMaster-Carr](http://www.mcmaster.com/#90695a033)   |

Assembly
--------

### Tools needed

-   Phillips #1 screwdriver
-   Needle-nose pliers

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/tools.jpg)

### Step 1

Fit the acrylic windows into the base plate. The cut outs should be facing out, which will allow you to perform fine adjustments of the device location if necessary (so that your contact pads align with the contact pads).

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/step_1.jpg)

### Step 2

Using 4 M3 8mm machine screws and 4 M3 nuts, attach the pogo pin connector PCB to the top plate.

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/step_2.jpg)

### Step 3

Attach the top plate to the base plate using 2 hinge pins. These should just snap in.

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/step_3.jpg)

### Step 4

Attach the right and left clasps to the base plate through the innermost holes using 2 M3 16mm machine screws and 2 M3 nuts. The screws should come in from the bottom and the nuts should sit in a inset within each clasp. Because these nuts will tend to loosen over time, you can then add a second M3 nut to each screw, and tighten it down using the needle-nose pliers.

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/step_4.jpg)

### Step 5

Using 4 M3 12mm machine screws and 4 M3 nuts, attach the camera arms to the camera holder. This camera attachment can be easily attached and/removed from the device connector.

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/step_5.jpg)

Lighting
--------

For lighting, we use simple LED panels ([e.g., available on ebay](http://www.ebay.com/sch/led+pannel)) attached to the front face of the camera holder and reflected off a piece of white paper attached to the camera holder using binder clips. This provides even lighting across the device and eliminates reflections and glare from overhead lighting.

![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/led_pannel.jpg)
![](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/lighting_1.jpg)
[](http://microfluidics.utoronto.ca/dropbot/media/120-channel_device_connector/lighting_2.jpg)

If you can get LED panels that run off of 5 or 12V, you can power them from the power jacks available at the back of the !DropBot by making a custom cable assembly.
