Um die Umwandlung Adresse->Seriennummer nutzen zu können, benötigt man auf der CCU<br/>
- **2 Systemvariablen vom Typ "Zeichenkette"**:<br/>
![webuisv](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/CCU_SV.png)

- ein neues **Programm**, mit folgendem Aufbau:
![webuiprog](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/Images/CCU_Programm.png)
_Achtung: 'bei Aktualisierung auslösen' und 'Aktivität: SONST' (DANN bleibt leer) !_


Das Skript:
```
string SV_Input  = "Analyzer_Input";
string SV_Output = "Analyzer_Output";
string stderr;
string stdout;
string addr = dom.GetObject(SV_Input).Value();
string cmd = "cd /etc/config/rfd;grep -i \"\\" address=\\"0x"#addr#"\\"\" *.dev|awk -F\".\" '{print $1}'";
system.Exec(cmd, &stdout, &stderr);
dom.GetObject(SV_Output).State(addr#","#stdout);
```