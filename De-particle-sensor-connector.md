De particle sensor heeft 8 pinnen op zijn connector waarvan maar 4 nodig zijn:
- 5V
- TXD
- RXD
- GND

![Particle Sensor Pinout][particle-sensor-pinout]

De 5V pin zal van de DC<->DC converter komen.

De TXD en RXD zijn de communicatie pinnen om de particle sensor met de Mbili te kunne laten praten (Dit werkt op het I2C protocol).

De GND pin zal direct van de Mbili op zowel de particle sensor als DC<->DC converter aangesloten worden.
