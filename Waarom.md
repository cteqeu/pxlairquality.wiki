Sinds de SODAQ Mbili en de particle sensor in de eerste plaats 2 verschillende aansluiting hebben en de particle sensor ook nog eens op 5V werkt, gaan er aanpassing moeten gebeuren.

Voor deze aanpassingen te doen is het handig om een paar dingen bij de hand te hebben:

- Deze wiki
- [De datasheet van de particle sensor][particle-sensor-datasheet] (pagina 5/19)
- Een soldeerbout en benodigdheden om hiermee te werken
- Krimpkous

- **Particle Sensor met connector:**

![particle sensor][particle-sensor-general]

- **Grove Connector:**

![grove connector][grove-connector-general]

- **Schema:**
```
                                    +-----------------------+
                                    | SHDN                  |
                                    |                       |
                            +-------+ VIN                   |
+---------------------+     |       |             DC<->DC   |
|                ZWART+-------+-----+ GND                   |
|                     |     | |     |                       |
|                ROOD +-----+ |   +-+ VOUT                  |
| GROVE               |       |   | +-----------------------+
|                GEEL +---+   |   |
|                     |   |   |   |
|                WIT  +-+ |   |   |
+---------------------+ | |   |   |                                  +------------------+
                        | |   +--------------------------------------+GND               |
                        | |       |                                  |                  |
                        | |       +----------------------------------+5V                |
                        | |                                          |    Particle      |
                        +--------------------------------------------+RX                |
                          |                                          |                  |
                          +------------------------------------------+TX                |
                                                                     +------------------+
```

[particle-sensor-general]: https://i.imgur.com/PZDy7rF.jpg
[particle-sensor-datasheet]: https://github.com/pxltech/pxlairquality/blob/master/General/Datasheets/Sensor_Air_Quality_Cubic_PM3015_DS.pdf
[particle-sensor-pinout]: https://i.imgur.com/AWOrziX.png
[grove-connector-general]: https://i.imgur.com/CqVpmdd.jpg
[particle-sensor-cable-markings]: https://i.imgur.com/WfD6Ta2.jpg
[connector-cut1]: https://i.imgur.com/jlRpIa2.jpg
[connector-cut2]: https://i.imgur.com/b49oyfR.jpg
[useless-pins]: https://i.imgur.com/svcbUAU.jpg