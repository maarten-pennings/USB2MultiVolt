# USB to MultiVolt

A power supply with multiple voltages for retro computers.

I was repairing a retro computer, a [Colecovision game console](https://en.wikipedia.org/wiki/ColecoVision),
actually two of them. One had no power supply, the other one a "fried" one.

I made my own, this repo records my solution.

![USB to MultiVolt](assembled-terminals.jpg)


## Introduction

Unfortunately, like several other retro tech, those old power supplies
are more involved than just, say 5V USB. Colecovision not only requires +5V,
but also +12V and even -5V.

![Original Colecovision power supply](original-power-supply.jpg)

If you have an old style transformer, you can do middle tabs to get different 
voltages, and if you call the 2nd output 0V the first output could be -5V.
However, I don't want a transformer and I also don't want AC, I need DC.

I decided to use an USB adapter as source, and "buck or boost".

- One option is to use a modern USB power delivery (PD) adapter
  and to use a "USB PD Protocol Sink Chip" like the 
  [CH224K](https://www.aliexpress.com/item/1005005284290184.html)
  and let it ask the USB adapter for 12V. Then use a buck converter to 
  go down to 5V.

- Another option is to go for a plain USB adapter (5V) and use a 
  [MT3608](https://www.aliexpress.com/item/1005008598209388.html) 
  boost converter to boost 5V to 12V.
  
I picked the latter: less demands on the USB adapter, less components (sink+buck vs boost).

Both solutions give +5V and +12V, but no -5V. How to do that? I found the 
[isolated DC-DC voltage converters](https://www.mornsun-power.com/html/pdf/B0505S-1WR3.html).
They are coded like "BxxyyS-1W3R" and then convert xxV input to yyV output.
I was struck by the fact that there is a [B0505S-1W3R](https://www.aliexpress.com/item/1005006409123524.html).
Converting 5V to 5V, does that make sense?
Yes, because the input is _isolated_ from the output in these devices.
The V- (GND) on the input is not connected to the V- (GND) on the output.
If we tie the Vout+ to GND, the Vout- becomes -5V.

![Creating -5V with the W0505](W0505wiring.png)

The B0505 can not supply much current (max 200mA) but enough for the Colecovision.

Total power consumption needed for the ColecoVision drawn from the USB adapter
is 1.72A as the table below shows.

  | Voltage |  Current | Current at 5V |
  |--------:|---------:|--------------:|
  |   +12V  |     0.3A |        0.72A  |
  |    +5V  |     0.9A |        0.90A  |
  |    -5V  |     0.1A |        0.10A  |
  | total   |          |        1.72A  |
  
A USB adapter rated 2.0A should be enough.

By the way, the [MT3608 boost converter](https://www.aliexpress.com/item/1005008598209388.html) 
I plan to use is rated at 2A max.

I tried it out on a breadboard, and the ColecoVision worked.

![Breadboard version](breadboard.jpg)


## Design

The B0505 basics were shown in the previous section. The datasheet suggests two caps around it.
Furthermore, I did not add 1 but 2 boost converters, because other retro computers need 9V instead of 12V.

The [schematics](schematics.pdf) show all details, here [EasyEda sources](schematics-easyeda.json).

The [layout (EasyEda)](pcb-easyeda.json) contains a USB input, but also a screw terminal input.
The output is also a screw terminal. Clicking the images below gives 
[top](pcb-top.pdf) and [bottom](pcb-bottom.pdf) pdf.

[![](pcb-top.png)](pcb-top.pdf)

[![](pcb-bottom.png)](pcb-bottom.pdf)

Here is the [gerber](gerber.zip) if you want to order your own.


## Result

The PCB allows terminals for input and output.

![Asselbled with terminals](assembled-terminals.jpg)

However, I used an USB cable for input and soldered the outgoing wires directly
to the PCB pads.

![Assembled with solder pads](assembled.jpg)

I trimmed the pots of the boost converters to 9V and 12V respectively and "fixed" the position with nail polish.

(end)
