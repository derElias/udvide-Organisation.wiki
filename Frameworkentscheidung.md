Zur Umsetzung der Markertracking Funktion innerhalb der mobilen Augmented Reality Anwendung wurden uns von unserem Projektbetreuer zwei konkurrierende Programmiergerüste vorgeschlagen. Dabei handelt es sich im Einzelnen um:

1. Vuforia <br />
ist ein Entwicklungswerkzeug für Augmented Reality Anwendungen, das von Qualcomm für den Einsatz auf mobilen Endgeräten entwickelt und mittlerweile von PTC weitergeführt wird. Vuforia ist mittels Computer-Vision-Methoden in der Lage Marker, Bilder und dreidimensionale Objekte performant, also mit nur geringer Verzögerung, in Echtzeit zu erkennen. Dabei können Maker auch selbst erstellt werden. Das Framwork ist proprietär. Die genutzten Algorithmen können also nicht eingesehen werden. Vuforia ist für IOS, Android, Windows und als Unity-Erweiterung verfügbar.

2. ARToolkit <br />
vertritt einen Open-Source-Ansatz. Das Basispaket bringt eine optische Markererkennung mit und ist beliebig erweiterbar. Die Implementierung der Computer-Vision-Algorithmen kann durch den Entwickler eingesehen werden. ARToolkit ist plattformunabhängig und damit unter Windows, MacOS x, Linux, Android, IOS und als Unity-Erweiterung lauffähig.

Um eine Entscheidung für ein konkretes Framework zu treffen entwickelte das Projektteam zwei lauffähige Testanwendungen für Androidgeräte mittels der Unity-Grafik-Engine. 

Dabei war es bei ARToolkit möglich, die Markerdatenbank direkt zu verwalten und eine eigene Schnittstelle zwischen der mobilen Anwendung und dem Webserver zu erstellen. <br />
Allerdings war es nur durch eine aufwändige Lösung möglich, die maximale Kameraauflösung des Testgeräts zu verwenden. Es kam beim Testen zu Performanceproblemen in Form von niedrigen Framerates und Tearing, also einem Zerreißen des Bildes, das sich das Anzeigen der Einzelbilder nicht mit der Bildwiederholfrequenz des Monitorssynchronisieren lies. Im Praxiseinsatz würde ein solches Verhalten die Aktzeptanz der Anwendung beim Kunden senken.  <br />
Des Weiteren erzeugte das Markertracking eine hohe Anzahl an falsch positiven Ergebnissen. D.h. es wurden auch Bilder von Buchstaben und Zahlen, sowie Muster als Maker erkannt, die nicht als solche eingelernt wurden. <br />
 

u diesem Effekt kann es kommen, wenn der Aufbau und das Anzeigen der Einzelbilder nicht mit der Bildwiederholfrequenz des Monitors synchronisiert sind

Entscheidung für vuforia
- vuforia Server als BlackBox
+ gute Erkennungsrate bei Markern
+ Auflösung der Kamera problemlos übernommen
+ gute Performance
(+ Vorkenntnisse bei einem Teammate vorhanden)


gegen ARToolkit
+ Open Source
+ eigene Datenbank direkt integrierbar
- Performanceprobleme -> Akzeptanz beim Kunden sinkt
- Tearing
- Auflösung der Kamera
- Tracking: Erkennungsrate zu hoch -> auch gewöhnliche Texte wurden als Marker erkannt.
