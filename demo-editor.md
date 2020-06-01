# Demo editor

![image](uploads/72654dd9fa25360040b72fd7a13994ce/image.png)

De demoe editor is een soort afstandbediening waarmee je makkelijk de lamp in de visualizer kunt beinvloeden.

De editor is in de [`/demo`](https://git.fhict.nl/delta-projecten/glow/glow2020/Visualizer/-/tree/master/demo) folder te vinden. Het is een html bestand die gebruik maakt van de vue CDN.

De editor stuurt `xhrhttprequests` naar `localhost:4444`.

## Functionaliteit

In het menu rechts boven kun je de kleur instellen. Dit doe je door de schuifjes `R`,`G`,`B` en `A` aan te passen. Onder de schuifjes zie je welke kleur waarde is geselecteert met een handig vierkantje waar de kleur woord getoont. 

Als je hierna op een bolletje klikt of je linker muisknop inhoud en over meerdere bolletjes heen beweegt kleur je de lampen in. Na 1 seconde stuurt de editor de HTTP post request naar localhost:4444. Als de visualizer is geopent zie je de lamp kleuren veranderen.