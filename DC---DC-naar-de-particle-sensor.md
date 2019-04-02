Bij de particle sensor moet opgelet worden dat deze zeker goed aangesloten wordt.

**Let dus zeker goed op het schema en de kleuren/aanduidingen van de draden!**

**Ook hier is het handig om de krimpkous al over de draden te doen.**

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
Eerst zullen de data draden aangesloten worden (de RX en TX draden).

De witte draad van de grove connector zal naar draad 7 gaan van de particle sensor.

De gele draad van de grove connector zal naar draad 6 gaan van de particle sensor.

![](https://i.imgur.com/ugmttny.jpg)

Als dat in orde is gaan de 5V en GND draden vast gezet worden.

De GND (zwart) draad van de grove connector gaat naar de GND van de DC<->DC module.

De Vcc (rood) draad van de grove connector gaat naar de VIN van de DC<->DC module.

(In het voorbeeld is de draad aan de buiging van de male header in gesoldeerd. Dit is niet echt goede practice maar voor deze applicaties werkt het redelijk goed.)

![](https://i.imgur.com/Kqg3w5H.jpg)