Anti-aliasing filter shield
===========================

![](http://microfluidics.utoronto.ca/dropbot/media/anti-aliasing_filter/anti-aliasing%20filter.jpg)

Introduction
------------

The [Control Board](https://github.com/wheeler-microfluidics/dropbot/wiki/ControlBoard)'s circuit for measuring device capacitance/impedance is sensitive to high-frequency noise as can be seen in the following image of the feedback signal measured while actuating a test capacitor with a 1 kHz signal. Figures (a) and (b) show the time and frequency domain representations of the measured signal. The noise is a combination of higher-order harmonics and a high-frequency noise source of unknown origin. Figures (c) and (d) show the same signal after applying a low-pass filter.

![](http://microfluidics.utoronto.ca/dropbot/media/anti-aliasing_filter/feedback_signal_FFT_\(noisy_and_filtered\).jpg)

Part of the problem is that the impedance measurement circuit amplifies high-frequency noise, as can be seen from the following image of the simplified circuit and transfer function. If we want to improve the accuracy of device capacitance/impedance measurements, we need to use a low-pass filter with a cutoff frequency (fc) higher than any frequencies of interest.

![](http://microfluidics.utoronto.ca/dropbot/media/anti-aliasing_filter/feedback_signal_transfer_function.jpg)

The anti-aliasing filter shield piggy-backs on top of the ControlBoard. It taps the signal from the \`A1\` channel, routes it through a 4th-order, 50kHz (1% pass-band) [Chebyshev](http://en.wikipedia.org/wiki/Chebyshev_filter) low-pass filter, and sends the output to channel \`A2\`.

Hardware
--------

You can download the [KiCAD](http://www.kicad-pcb.org) files for the shield [here](https://github.com/wheeler-microfluidics/kicad___anti-aliasing_filter_shield).

Installation
------------

To install the filter, simply plug it into the ControlBoard as shown in the images below. Note that you also need to enable the filter within [Microdrop](http://microfluidics.utoronto.ca/microdrop). From the menu, select \`Tools/DMF control board/Configuration/Edit settings\`, and make sure the \`Use_antialiasing_filter\` check box is ticked.

![](http://microfluidics.utoronto.ca/dropbot/media/anti-aliasing_filter/control_board_with_filter.jpg)
![](http://microfluidics.utoronto.ca/dropbot/media/anti-aliasing_filter/control_board-signal_generator_assembly_with_filter.jpg)
