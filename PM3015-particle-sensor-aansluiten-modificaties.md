# Hoe de PM3015 particle sensor aansluiten

## Solderen 101

Bekijk [deze video](https://www.youtube.com/watch?v=aoD2aUvnQXg) en [deze video](https://www.youtube.com/watch?v=BLfXXRfRIzY) om te begrijpen hoe het beste gesoldeerd wordt.

```
ALGEMENE TIPS: 
1. Raak de tip AUB niet aan... een soldeerbout is wordt nog steeds warm.
2. Probeer zo snel mogelijk te solderen. Als de soldeerbout te lang iets aanraakt 
   is de kans groot dat het gewoon verbrand. (Kort en krachtig)
3. Probeer de damp die de bout los laat niet te veel in het gezicht te krijgen.
4. Maak de tip voldoende zuiver. Een vuile tip maakt het alleen maar moeilijker te solderen.
```

## Waarom?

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

## De particle sensor connector

De particle sensor heeft 8 pinnen op zijn connector waarvan maar 4 nodig zijn:
- 5V
- TXD
- RXD
- GND

![Particle Sensor Pinout][particle-sensor-pinout]

De 5V pin zal van de DC<->DC converter komen.

De TXD en RXD zijn de communicatie pinnen om de particle sensor met de Mbili te kunne laten praten (Dit werkt op het I2C protocol).

De GND pin zal direct van de Mbili op zowel de particle sensor als DC<->DC converter aangesloten worden.

---------------------------------------------------------------------------------------------------------------

### 1. Voorbereiden van particle sensor kabel

De connector van de particle sensor heeft markeringen aan de onderkant van de kabel. De meest rechtse draad is pin 1, de meest linkse is pin 8.

![connector-cut1][connector-cut1]
![connector-cut2][connector-cut2]

Sinds maar 4 van de 8 draden effectief nodig zijn mogen de overige 4 afgeknipt worden.

![useless-pins][useless-pins]

Ma het afknippen van de niet nuttige draden kunnen de overige gestript worden.

![](https://i.imgur.com/jmrQBpf.jpg)
![](https://i.imgur.com/Msuul3K.jpg)

----------------------------------------------------------------------------------------------------------------

### 2. Voorbereiden van de Grove connector

Zoals bij de particle sensor mag ook hier de kop afgeknipt worden.

![](https://i.imgur.com/CqVpmdd.jpg)
![](https://i.imgur.com/4caTlKu.jpg)
![](https://i.imgur.com/5iu7JF7.jpg)

Ook hier mogen de overige draden gestript worden.

![](https://i.imgur.com/3CBjDJ2.jpg)
![](https://i.imgur.com/BiyjIQA.jpg)

Het maak het solderen makkelijker om de draden nu al te vertinnen.

![](https://i.imgur.com/WeGLLIZ.jpg)

Het is een goed idee om nu de krimpkous al over de draden te doen sinds dit niet meer gaat eenmaal alles vast zit aan elkaar.

**Doe dit voor elke draad**

![](https://i.imgur.com/Pa1q5UA.jpg)
![](https://i.imgur.com/4XNwL30.jpg)

----------------------------------------------------------------------------------------------------------------

### 3. DC<->DC naar de Grove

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

----------------------------------------------------------------------------------------------------------------

### 4. DC<->DC naar de particle sensor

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

----------------------------------------------------------------------------------------------------------------

### 4. Finishing touches

Als alles goed verlopen is zou de kabel er nu ongeveer zo moeten uitzien:

![](https://i.imgur.com/jC9s6FB.jpg)

Nu is het de tijd om alles na te meten zodat het zeker is dat alles klop zoals het in het schema staat. (Tussen de rode draad van de grove connector en de 5V van de particle sensor zou geen continuiteit gemeten mogen worden.)

![](https://i.imgur.com/vPzI39v.jpg)

Als alles na gemeten is en het is zeker dat alles in orde is kan de krimpkous gekrimpt worden en ten slotten nog 1 grote krimpkous over heel de kabel gekrompen worden.

![](https://i.imgur.com/8bSR0NW.jpg)

----------------------------------------------------------------------------------------------------------------
[particle-sensor-general]: https://i.imgur.com/PZDy7rF.jpg
[particle-sensor-datasheet]: https://github.com/pxltech/pxlairquality/blob/master/General/Datasheets/Sensor_Air_Quality_Cubic_PM3015_DS.pdf
[particle-sensor-pinout]: https://i.imgur.com/AWOrziX.png
[grove-connector-general]: https://i.imgur.com/CqVpmdd.jpg
[particle-sensor-cable-markings]: https://i.imgur.com/WfD6Ta2.jpg
[connector-cut1]: https://i.imgur.com/jlRpIa2.jpg
[connector-cut2]: https://i.imgur.com/b49oyfR.jpg
[useless-pins]: https://i.imgur.com/svcbUAU.jpg