1️⃣ Für den AskSinSniffer (Pro Mini) sind folgende Bibliotheken zu installieren:<br/>
- AskSinPP
- Low-Power
- EnableInterrupt


2️⃣ Für den AskSinSniffer (ESP32) sind folgende Bibliotheken zu installieren:<br/>
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
  - benötigt zusätzlich [AsyncTCP](https://github.com/me-no-dev/AsyncTCP)
  - Achtung :heavy_exclamation_mark: unbedingt den WDT deaktivieren.
  `#define CONFIG_ASYNC_TCP_USE_WDT 1` auf `0` ändern
- [TimeLib](https://github.com/PaulStoffregen/Time)
- [ArduinoJson](https://arduinojson.org)
- [ESP32httpUpdate](https://github.com/suculent/esp32-http-update)
- Nur bei Verwendung mit Display notwendig:
  - [Adafruit_GFX](https://github.com/adafruit/Adafruit-GFX-Library)
  - [Adafruit_ILI9341](https://github.com/adafruit/Adafruit_ILI9341)
  - [U8g2_for_Adafruit_GFX](https://github.com/olikraus/U8g2_for_Adafruit_GFX)

3️⃣ Anmerkungen für Platform.IO<br/>
- Die Bibliothek Time lokal installieren
- Die Datei "Time.h" umbenennen nach "_Time.h", siehe [esp8266/Arduino#2341](https://github.com/esp8266/Arduino/issues/2341)
- siehe auch [#68](https://github.com/jp112sdl/AskSinAnalyzer/issues/68)


Soll kein Display verwendet werden, ist [Zeile 9](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/AskSinAnalyzerESP32/AskSinAnalyzerESP32.ino#L9) in der `AskSinAnalyzerESP32.ino` auszukommentieren.

Boardeinstellungen:

![Settings](https://homematic-forum.de/forum/download/file.php?id=61475&mode=view)