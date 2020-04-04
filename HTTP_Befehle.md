| Aufruf<br>`http://<ip>...` | Bedeutung | Typ |
|----------|-------------|----------|
| `/reboot` | Startet den ESP neu | POST |
| `/rebootInConfigMode` | Startet den ESP im Konfigurationsmodus neu | POST |
| `/formatspiffs` | formatiert das SPIFFS | POST |
| `/deletecsv` | löscht die tagesaktuelle CSV Datei von der SD Karte (wenn verfügbar) | POST |
| `/downloadcsv` | lädt die tagesaktuelle CSV Datei von der SD Karte (wenn verfügbar) | GET |
| `/setConfig` | Setzt einen Parameter neu | POST |
| `/getConfig` | Gibt die Systemdaten im JSON Format aus | GET |
| `/getAskSinAnalyzerDevListJSON` | holt die Geräteliste von der CCU, aktualisiert sie auf dem ESP und gibt sie aus | GET |
| `/httpupdate?url=...` | Lädt eine Firmwaredatei von `url` und führt ein Update durch | GET |
| `/download?filename=yyyymmdd.csv` | Lädt die CSV Datei vom DD.MM.YYYY herunter | GET |


- mögliche `/setConfig`-Parameter:
  - `ccuip` (IP der CCU)
  - `hostname` (Hostname des ESP)
  - `ntp` (zu verwendender NTP Server)
  - `ip` (statische IP)
  - `netmask` (statische Netzmaske)
  - `gw` (statisches Gateway)
- mögliche `/deletecsv`-Parameter:
  - `backup` mit Wert `1`, erstellt eine Backup-Datei der CSV vor dem Löschen 