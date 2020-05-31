# Settings

Op het moment dat je de `Glow2020-Visualizer.exe` hebt gedownload moet je een `Settings.txt` aanmaken in dezelfde folder als waar de  .exe zich bevind.

In de Settings.txt kun je de poort waar je de http request naar moet versturen veranderen en ``convert`` aan of uit zetten.  
Als convert aan staat kun je RGB waardes tussen 0 en 255 versturen. 

Voorbeeld: ``"255,255,255,1"``. 

Convert rekent de 255 om naar een float waarde tussen 0 en 1. Als convert uit staat moet je waardes tussen 0 & 1 sturen met een punt waar de decimaal moet komen. 

Voorbeeld: ``"0.5,0.5,0.5,1"``

## Settings.txt

De Settings.txt bevat het volgende:

```json
{"port":4444,"convert":true}
```