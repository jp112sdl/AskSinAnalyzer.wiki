Um die Umwandlung _Adresse->Seriennummer(->Gerätename)_ nutzen zu können, muss auf der CCU ein Skript ausgeführt werden.</br>

**Zum Skript gehts [>>>hier<<<](https://raw.githubusercontent.com/jp112sdl/AskSinAnalyzer/master/additional/ccu_create_devlist.txt)**

Es empfiehlt sich, das Skript zeitgesteuert ausführen zu lassen, damit Veränderungen am Gerätebestand (ab-/anlernen) in der SV erfasst werden.

![ccusv](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/CCU_Programm.png)


Dabei wird **automatisch** die Systemvariable `AskSinAnalyzerDevList` angelegt.
![ccusv](https://github.com/jp112sdl/AskSinAnalyzer/blob/master/Images/CCU_SV.png)

Sie ist standardmäßig "nicht sichtbar" und taucht somit nicht unter "Status und Bedienung"->"Systemvariablen" auf.

_In dieser SV sind alle physischen Geräteadressen, Seriennummern und Namen JSON-formatiert hinterlegt._