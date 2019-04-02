Het makkelijkste is om de male headers eerst vast te solderen en daarna deze ook te vertinnen. Zoals [hier](https://i.imgur.com/ZdR1OKe.gifv).

1 van de pinnen van de DC<->DC converter word niet gebruikt die mag afgeknipt worden (\SHDN).

Hierna kan de Grove connector vast gesoldeerd worden aan de DC<->DC converter.

Dan kan de Vcc (rood) en de GND (zwart) van de grove connector vast gesoldeerd worden aan de DC<->DC converter.
Als nog eens naar het schema gekeken word maakt dit het wat makkelijker.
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

![](https://i.imgur.com/3wozco3.jpg)
![](https://i.imgur.com/SOuKGMd.jpg)
