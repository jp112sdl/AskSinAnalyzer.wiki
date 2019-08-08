Wird das Gerät bei **gedrückt gehaltenem Taster (T1)** gestartet, leuchtet die **gelbe LED2** dauerhaft.<br/><br/>
Der AP-Modus ist jetzt aktiv.
Es ist nun am Handy/Notebook nach WLANs in der Umgebung zu suchen und sich mit dem `AskSinAnalyzer-AP` zu verbinden.<br/>
![apname](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/apmode-name.png)<br/><br/>

Ist die Verbindung hergestellt, kann in einem Browser die URL `http://192.168.4.1` aufgerufen werden.<br/>
Es erscheint:<br/>
![apentry](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/apmode-entry.png)<br/><br/>
Nach einem Klick auf **AskSinAnalyzer konfigurieren** gelangt man auf die Konfigurationsseite.<br/>
![apconfig](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/apmode.png)<br/><br/>
Folgende Angaben sind dabei zu tätigen:
- **SSID / Passwort** = WLAN Zugangsdaten _(SSID kann auch durch Klick auf einen Eintrag der darüber liegenden Liste gewählt werden!)_
- **IP der CCU** = IP der CCU 😄 
- **SV Analyze Input** = Name der Input-Systemvariable (in meinem Beispiel `Analyzer_Input`)
- **SV Analyze Output** = Name der Output-Systemvariable (in meinem Beispiel `Analyzer_Output`)
- **_IP-Adressse / Netzmaske / Gateway_** sind optional und nur auszufüllen, wenn der AskSinAnalyzer eine **statische IP** bekommen soll.

Anschließend kann die [[WebUI|WebUI]] aufgerufen werden