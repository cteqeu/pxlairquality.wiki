# Hoe de PM3015 particle sensor aansluiten

## Solderen 101

Bekijk [deze video](https://www.youtube.com/watch?v=aoD2aUvnQXg) en [deze video](https://www.youtube.com/watch?v=BLfXXRfRIzY) om te begrijpen hoe het beste gesoldeerd wordt.

```
ALGEMENE TIPS: 
1. Raak de tip AUB niet aan... een soldeebout is wordt nog steeds warm.
2. Probeer zo snel mogelijk te solderen. Als de soldeerbout te lang iets aanraakt 
   is de kans goort dat het gewoon verbrand. (Kort en krachtig)
3. Probeer de damp die die bout los laat niet te veel in het gezicht te krijgen.
4. Maak de tip voldoende zuiver. Een vuile tip maakt het alleen maar moeilijker te solderen.
```

## Waarom?

Sinds de SODAQ Mbili en de particle sensor in de eerste plaats 2 verschillende aansluiting hebben en de particle sensor ook nog eens op 5V werkt, gaan er aanpassing moeten gebeuren.

Voor deze aanpassingen te doen is het handig om een paar dingen bij de hand te hebben:

- Deze wiki
- [De datasheet van de particle sensor][particle-sensor-datasheet] (pagina 5/19)
- Een soldeerbout en benodigdheden om hiermee te werken

- **Particle Sensor met connector:**

![particle sensor][particle-sensor-general]

- **Grove Connector:**

![grove connector][grove-connector-general]

## 1. De particle sensor connector

Het makkelijkste is om het moeilijkste eerst uit de weg te halen.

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

De connector van de particle sensor heeft markeringen aan de onderkant van de kabel. De meest rechtse draad is pin 1, de meest linkse is pin 8.

![connector-cut1][connector-cut1]
![connector-cut2][connector-cut2]

Sinds maar 4 van de 8 draden effectief nodig zijn mogen de overige 4 afgeknipt worden.

![useless-pins][useless-pins]

Ma het afknippen van de niet nuttige draden kunnen de overige gestript worden.

![](https://i.imgur.com/jmrQBpf.jpg)
![](https://i.imgur.com/Msuul3K.jpg)



[particle-sensor-general]: https://i.imgur.com/PZDy7rF.jpg
[particle-sensor-datasheet]: https://github.com/pxltech/pxlairquality/blob/master/General/Datasheets/Sensor_Air_Quality_Cubic_PM3015_DS.pdf
[particle-sensor-pinout]: https://i.imgur.com/AWOrziX.png
[grove-connector-general]: https://i.imgur.com/CqVpmdd.jpg
[particle-sensor-cable-markings]: https://i.imgur.com/WfD6Ta2.jpg
[connector-cut1]: https://i.imgur.com/jlRpIa2.jpg
[connector-cut2]: https://i.imgur.com/b49oyfR.jpg
[useless-pins]: https://i.imgur.com/svcbUAU.jpg
