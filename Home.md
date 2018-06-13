# GhostAR am GeoSummit 2018

## Vorbereitung

Um die App vorzubereiten braucht es sogenannte "Image Targets". Auf diesen werden die Geister erscheinen. Dafür mussten wir in der Messe Bilder machen, von Dingen, die stationär sind. 

Hier ein Beispiel des HSR Rucksacks von der Messe:

<img src="https://image.ibb.co/gVGbZd/hsr_Rucksack.jpg" width="250">

## Vuforia Target Manager

Diese Bilder werden danach auf der Vuforia Developer Seite im Target Manager hochgeladen. Mit diesem Service wird die Wiedererkennung des Bilds berechnet.

Danach werden die berechneten Bilder als Unity-Datei vom Service heruntergeladen und dem Projekt hinzugefügt.

## Unity

In Unity wird dann ein Objekt "Image" von Vuforia erstellt und das berechnete Bild dem "Image" hinzugefügt. Danach muss nur noch der Geist als Kind dem "Image" hinzugefügt werden.


Vorteil an diesem Vorgehen ist, dass man sehr agil arbeiten kann und einfach vor Ort das Programm abgeändert werden kann. Besser wäre, wenn man diese App so erweitert, dass die Geister Georeferenziert platziert werden und somit die Bilderkennung komplett weggelassen werden könnte.