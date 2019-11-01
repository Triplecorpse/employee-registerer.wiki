The device should consist of:
1. Rasperry PI Zero
1. RFID reader suitable for ES Marine cards 125 KHz (e.g. RDM6300)
1. RTC module for RPI (e.g. on DS3231SN)
1. Auxiliary LED or LEDs
1. Button that clicks
1. Button that holds its position
1. Beeper
1. Batteries

The button that holds its position should simply connect and disconnect the card from the power supply (batteries).

When Raspberry PI starts up, it should indicate that it's loading. Actually, there are LEDs on the plate itself, it is fine simply not to cover them. The red one indicates power supply, the blinking green indicates it's work.

When Raspberry PI was started and the OS was loaded, it should run database and then script files. Only when it is ready for work, it should light up a specially dedicated LED for this purpose. Now it is ready to read the cards.

When I set the card close to the reader, the device should automatically read the card and indicate it with a short single  beep and a LED. If the card was not read successfully, it should indicate it with a long beep and a LED.

When I press and hold a button that clicks, the Raspberry PI should shut down correctly.

RDM6300 pins description:

![](https://i1.wp.com/einhugur.com/blog/wp-content/uploads/2017/04/RFID125Headers.png?ssl=1)

RPI/Z pins description:

![](https://camo.githubusercontent.com/6089dd3671fdd5153e4f8e21db0cb342967f21c3/68747470733a2f2f7765626f667468696e67732e6f72672f77702d636f6e74656e742f75706c6f6164732f323031362f31302f70692d6770696f2e706e67)

Connecrtion to RPI (not tested)

![](https://behindthesciences.com/wp-content/uploads/2016/08/RFID_PI_1.png)