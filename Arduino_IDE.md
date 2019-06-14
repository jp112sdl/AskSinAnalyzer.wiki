1️⃣ Für den AskSinSniffer (Pro Mini) sind folgende Bibliotheken zu installieren:<br/>
- AskSinPP
- Low-Power
- EnableInterrupt

Man kann die HEX-Datei mit avrdude direkt flashen 
```
avrdude  -patmega328p -carduino -P/dev/ttyUSB0 -b57600 -D -Uflash:w:AskSinSniffer328P.hex:i
```


2️⃣ Für den AskSinSniffer (ESP32) sind folgende Bibliotheken zu installieren:<br/>
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
- [TimeLib](https://github.com/PaulStoffregen/Time)
- [ArduinoJson](https://arduinojson.org)
- SD.h
- Adafruit_GFX.h
- Adafruit_ILI9341.h
- U8g2_for_Adafruit_GFX.h

Boardeinstellungen:

![Settings](https://homematic-forum.de/forum/download/file.php?id=61475&mode=view)