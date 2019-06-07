Mit dem AskSinAnalyzer ist es möglich, Funktelegramme zu dekodieren und
- den Absender
- den Empfänger
- die Empfangsstärke
- die Nachrichtenlänge
- den Nachrichten-Counter
- den Nachrichten-Typ
  - `DEVINFO`
  - `CONFIG`
  - `RESPONSE`
  - `RESPONSE_AES`
  - `KEY_EXCHANGE`
  - `INFO`
  - `ACTION`
  - `HAVE_DATA`
  - `SWITCH_EVENT`
  - `TIMESTAMP`
  - `REMOTE_EVENT`
  - `SENSOR_EVENT`
  - `SENSOR_DATA`
  - `CLIMATE_EVENT`
  - `CLIMATECTRL_EVENT`
  - `POWER_EVENT`
  - `POWER_EVENT_CYCLIC`
  - `WEATHER_EVENT`
- die gesetzten Kommunikations-Flags
  - `WKUP`
  - `WKMEUP`
  - `BCAST`
  - `BURST`
  - `BIDI`
  - `RPTED` 
  - `RPTEN`


ausgeben zu lassen.

▶️ Weiterhin besteht die Möglichkeit, statt der Geräteadresse (3 Bytes, Hexadezimal), die entsprechende 10-stellige Seriennummer, wie man sie in der CCU angezeigt bekommt, ausgeben zu lassen.

▶️ Das Gerät lässt sich auch komplett offline (ohne WLAN-Verbindung) nutzen. _(Dann jedoch ohne die eben genannte Adressumwandlung.)_

▶️ Auf einem (optionalen) TFT-Display sind immer die letzten 5 (Lang-Ausgabe) oder 15 (Kurz-Ausgabe) Telegramme ersichtlich.

▶️ Besteht eine WLAN-Verbindung, so kann man sich die Inhalte im Browser, optisch gut aufbereitet, [anschauen](WebUI).

▶️ Die dekodierten Informationen werden auf einer (optionalen) SD-Karte in Form einer CSV-Datei gespeichert. Ist die SD nicht vorhanden, wird die CSV Datei im (stark begrenzten) SPI Flash File System des ESP32 abgelegt.
Die CSV lässt sich über einen Browser herunterladen.