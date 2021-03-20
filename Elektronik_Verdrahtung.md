![wiring](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/wiring.png)

Der Schaltplan kann auch als [Fritzing-Datei heruntergeladen](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/wiring.fzz) werden.

- LED1 = Telegramm empfangen<br/>
- LED2 _(GPIO32)_ = AP-Modus aktiv<br/>
- T1 _(GPIO15)_ = beim Booten gedrückt: AP-Modus starten (sofern SW2 auf Online-Modus steht); im Betrieb gedrückt: durch die verschiedenen Anzeigen wechseln<br/>
- SW1 _(GPIO12)_ = LOW: detaillierte Displayanzeige, HIGH: einfache Displayanzeige<br/>
- SW2 _(GPIO14)_ = LOW: Online-Modus, HIGH: Offline-Modus<br/>
- SW3 _(GPIO13)_ = LOW: zeige Linien zwischen Telegrammen, HIGH: keine Linien<br/>
- SW4 _(GPIO4)_ = LOW: RSSI-Wasserstand für Rauschen und Telegramme, HIGH: nur für Telegramme