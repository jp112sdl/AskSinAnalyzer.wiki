![wiring](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/wiring.png)

Der Schaltplan kann auch als [Fritzing-Datei heruntergeladen](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/wiring.fzz) werden.

- LED1 = Telegramm empfangen<br/>
- LED2 _(GPIO32)_ = AP-Modus aktiv<br/>
- T1 _(GOIO15)_ = beim Booten gedrückt: AP-Modus starten; im Betrieb gedrückt: Systeminformationen auf dem Display anzeigen<br/>
- SW1 _(GPIO12)_ = LOW: detaillierte Displayanzeige, HIGH: einfache Displayanzeige<br/>
- SW3 _(GPIO13)_ = LOW: zeige Linien zwischen Telegrammen, HIGH: keine Linien<br/>
- SW2 _(GPIO14)_ = LOW: Online-Modus, HIGH: Offline-Modus<br/>