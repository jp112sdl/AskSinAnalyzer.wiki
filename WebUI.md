# WebUI

## Zugriffz

### mDNS

Der ESP implementiert das mDNS Protokoll, je nach lokaler Umgebung (Router etc) kann man ihn direkt über den Hostname (default: `asksinanalyzer`) aufrufen: 
* [http://asksinanalyzer](http://asksinanalyzer)
* [http://asksinanalyzer.local](http://asksinanalyzer.local)
* [http://asksinanalyzer.speedport](http://asksinanalyzer.speedport)https://github.com/jp112sdl/AskSinAnalyzer/wiki/WebUI#zugriffz

### IP
Per default holt sich der ESP eine IP per DHCP aus dem lokalen Netz. Diese wird auch im seriellen Monitor ausgegeben oder kann oft aus der _Geräteliste_ des Routers ermittelt werden.


## Demo (ggf. nicht ganz aktuell!!)

Die Applikation kann auch direkt über Github geladen und gestartet werden:
https://jp112sdl.github.io/AskSinAnalyzer/master/index.html

Nun kann über `Einstellungen > Analyzer IP überschreiben` eine alternative URL angegeben werden. Es kann z.B. ein ESP im lokalen Netz sein oder zu Demozwecken der der Mock-Service unter **`psi.cx:18024`** welcher zufällige Telegramm-Daten erzeugt.

![main](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/web_main.png)

Es ist wahrscheinlich, dass der Browser das Abrufen der Daten blockiert da die ESP-API nicht unter einer verschlüsselten Verbindung angeboten wird. Hierzu muss im Browser das Laden explizit erlaubt werden. Stichwort ist  `Allow mixed content`:

[[https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/Mixed-Content_Chrome.png|alt=Mixed-Content Chrome]]