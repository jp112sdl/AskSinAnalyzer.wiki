#### Der Aufbau besteht aus 2 Komponenten.

1️⃣ AskSinSniffer, der die Telegramme empfängt und seriell ausgibt.<br/>
Bauteile:
- 1x Arduino Pro Mini 3.3V/8MHz
- 1x CC1101 868MHz Funkmodul
- _(optional)_ 1x Widerstand 330 Ohm und 1x LED _, sofern man sich den Empfang eines Telegramms optisch anzeigen lassen möchte_

2️⃣ AskSinAnalyzer, der die eigentliche Programmlogik enthält.<br/>
Bauteile:
- 1x ESP32 Board
- 1x TFT Display mit ILI9341 Display inkl. SD Card Reader
- 1x Taster
- 1x Widerstand 330 Ohm und 1x LED
- 3x Mikro-Schalter

:point_right: Von [stan32](https://github.com/stan23) gibt es eine [Platine](https://github.com/stan23/myPCBs/tree/master/AskSinAnalyzer)