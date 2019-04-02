De particle sensor heeft 8 pinnen op zijn connector waarvan maar 4 nodig zijn:
- 5V
- TXD
- RXD
- GND

![Particle Sensor Pinout][particle-sensor-pinout]

De 5V pin zal van de DC<->DC converter komen.

De TXD en RXD zijn de communicatie pinnen om de particle sensor met de Mbili te kunne laten praten (Dit werkt op het I2C protocol).

De GND pin zal direct van de Mbili op zowel de particle sensor als DC<->DC converter aangesloten worden.

[particle-sensor-general]: https://i.imgur.com/PZDy7rF.jpg
[particle-sensor-datasheet]: https://github.com/pxltech/pxlairquality/blob/master/General/Datasheets/Sensor_Air_Quality_Cubic_PM3015_DS.pdf
[particle-sensor-pinout]: https://i.imgur.com/AWOrziX.png
[grove-connector-general]: https://i.imgur.com/CqVpmdd.jpg
[particle-sensor-cable-markings]: https://i.imgur.com/WfD6Ta2.jpg
[connector-cut1]: https://i.imgur.com/jlRpIa2.jpg
[connector-cut2]: https://i.imgur.com/b49oyfR.jpg
[useless-pins]: https://i.imgur.com/svcbUAU.jpg