The device should consist of:
1. Rasperry PI
2. RFID reader suitable for ES Marine cards 125 KHz
3. Auxiliary LED or LEDs
4. Button that clicks
5. Button that holds its position
6. Beeper
7. Batteries

The button that holds its position should simply connect and disconnect the card from the power supply (batteries).

When Raspberry PI starts up, it should indicate that it's loading. Actually, there are LEDs on the plate itself, it is fine simply not to cover them. The red one indicates power supply, the blinking green indicates it's work.

When Raspberry PI was started and the OS was loaded, it should run database and then script files. Only when it is ready for work, it should light up a specially dedicated LED for this purpose. Now it is ready to read the cards.

When I set the card close to the reader, the device should automatically read the card and indicate it with a short single  beep and a LED. If the card was not read successfully, it should indicate it with a long beep and a LED.

When I press and hold a button that clicks, the Raspberry PI should shut down correctly.