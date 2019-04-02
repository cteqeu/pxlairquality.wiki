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

