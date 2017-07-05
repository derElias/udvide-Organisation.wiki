[zurück zu: Eingesetzte Software und Werkzeuge](https://github.com/derElias/udvide-Organisation/wiki/Eingesetzte-Software-und-Werkzeuge)  

Zur Umsetzung der Markertracking Funktion innerhalb der mobilen Augmented Reality Anwendung wurden uns von unserem Projektbetreuer zwei konkurrierende Programmiergerüste vorgeschlagen. Dabei handelt es sich im Einzelnen um:

1. [Vuforia](https://www.vuforia.com/) <br />
ist ein Entwicklungswerkzeug für Augmented Reality Anwendungen, das von Qualcomm für den Einsatz auf mobilen Endgeräten entwickelt und mittlerweile von PTC weitergeführt wird. Vuforia ist mittels Computer-Vision-Methoden in der Lage Marker, Bilder und dreidimensionale Objekte performant, also mit nur geringer Verzögerung, in Echtzeit zu erkennen. Dabei können Maker auch selbst erstellt werden. Das Framwork ist proprietär. Die genutzten Algorithmen können also nicht eingesehen werden. Vuforia ist für IOS, Android, Windows und als Unity-Erweiterung verfügbar.

2. [ARToolkit](https://artoolkit.org/) <br />
vertritt einen Open-Source-Ansatz. Das Basispaket bringt eine optische Markererkennung mit und ist beliebig erweiterbar. Die Implementierung der Computer-Vision-Algorithmen kann durch den Entwickler eingesehen werden. ARToolkit ist plattformunabhängig und damit unter Windows, MacOS x, Linux, Android, IOS und als Unity-Erweiterung lauffähig.

Um eine Entscheidung für ein konkretes Framework zu treffen entwickelte das Projektteam zwei lauffähige Testanwendungen für Androidgeräte mittels der Unity-Grafik-Engine. 

Dabei war es bei der ARToolkit-Anwendung möglich, die Markerdatenbank direkt zu verwalten und eine eigene Schnittstelle zwischen der mobilen Anwendung und dem Webserver zu erstellen. <br />
Allerdings war es nur durch eine aufwändige Lösung möglich, die maximale Kameraauflösung des Testgeräts zu verwenden. Es kam beim Testen zu Performanceproblemen in Form von niedrigen Framerates und Tearing, also einem Zerreißen des Bildes, das sich das Anzeigen der Einzelbilder nicht mit der Bildwiederholfrequenz des Monitorssynchronisieren lies. Im Praxiseinsatz würde ein solches Verhalten die Aktzeptanz der Anwendung beim Kunden senken.  <br />
Des Weiteren erzeugte das Markertracking eine hohe Anzahl an falsch positiven Ergebnissen. D.h. es wurden auch Bilder von Buchstaben und Zahlen, sowie Muster als Maker erkannt, die nicht als solche eingelernt wurden. <br />

Die Testanwendung unter vuforia zeichnete sich durch eine gute Erkennungsrate der Marker aus. Dabei kam es im Test nicht zu falsch positiven Ergebnissen. Auch die Anzahl der falsch negativen Resultate blieb in einem akzeptablen Bereich. Die Kameraauflösung des Endgeräts lies sich ohne Probleme übernehmen. Die Performance war mehr als ausreichend und ein Screen Tearing trat nicht auf. <br />
Da vuforia proprietär ist, stellt der Vuforia Cloud Server für uns eine Blackbox dar. Dieser verwaltet die Marker und sendet verwaltet die darzustellenden Objekte. <br />
Weiterhin ist die Zahl der monatlichen Markerscans auf eintausend und die Anzahl der Marker auf einhundert begrenzt. 

Da die Begrenzungen voraussichtlich nicht den Umfang unseres Projektes einschränken und die Programmierschnittstelle des vuforia Cloud Servers gut dokumentiert ist, überwogen für uns die Vorteile des vuforia Frameworks. Zudem halten wir es für günstig uns im Rahmen unserer Ausbildung mit einem verbreiteten Programmiergerüst zu beschäftigen. Mit vuforia wurden bereits [20 000 Anwendungen](http://www.virtual-reality-magazin.de/augmented-reality-plattform-fuer-unternehmen-verbessert) für mobile Geräte entwickelt. Somit ist das Framework am Markt etabliert und von potentiellen Kunden akzeptiert. 

[<div align="right">weiter zu: Quellcodeaktualisierung](https://github.com/derElias/udvide-Organisation/wiki/Quellcodeaktualisierung)