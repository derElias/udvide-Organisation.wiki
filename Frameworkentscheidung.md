Zur Umsetzung der Markertracking Funktion innerhalb der mobilen Augmented Reality Anwendung wurden uns von unserem Projektbetreuer zwei konkurrierende Programmiergerüste vorgeschlagen. Dabei handelt es sich im Einzelnen um:

1. Vuforia
Ein Entwicklungswerkzeug für Augmented Reality Anwendungen, das von Qualcomm für den Einsatz auf mobilen Endgeräten entwickelt und mittlerweile von PTC weitergeführt wird. Vuforia ist mittels Computer-Vision-Methoden in der Lage Marker, Bilder und dreidimensionale Objekte performant, also mit nur geringer Verzögerung, in Echtzeit zu erkennen. Dabei können Maker auch selbst erstellt werden. Das Framwork ist proprietär. Die genutzten Algorithmen können also nicht eingesehen werden. Vuforia ist für IOS, Android, Windows und als Unity-Erweiterung verfügbar.

2. ARToolkit
vertritt einen Open-Source-Ansatz. Das Basispaket bringt eine optische Markererkennung mit und ist beliebig erweiterbar. Die Implementierung der Computer-Vision-Algorithmen kann durch den Entwickler eingesehen werden. ARToolkit ist plattformunabhängig und damit unter Windows, MacOS x, Linux, Android, IOS und als Unity-Erweiterung lauffähig.



2.4.  ARToolKit
Das ARToolKit bietet den Entwicklern ein sogenanntes ”out-of-the-box” Konzept zur
Realisierung von Augmented Reality Applikationen an, womit sich Anwendungen schnell
und einfach realisieren lassen sollen. Der Entwickler muss hier nur eine Kamera an-
geschlossen haben und die im SDK enthaltende Basisanwendung auf dem eigenen
System kompilieren. Diese Anwedung erkennt dann einen optischen Marker, der zuvor
ausgedruckt werden muss, und kann beliebig erweitert werden.
Das ARToolkit besitzt eine Reihe von Tracking-Routinen und Funktionen zur Video-
anbindung für die Darstellung von einfachen virtuellen Objekten. Das ARToolKit ist
plattformunabhängig und ist mit den richtigen Treibern unter Windows, MacOS X und
Linux lauffähig. Allerdings wird in den Anforderungen definiert, dass das Betriebsystem
Windows genutzt werden sollte, da auch die gesammte Videoanbindung für dieses
Betriebssystem ausgelegt ist. Jedoch lässt sich diese Funktionalität auch für andere
Betriebsysteme hinzufügen.

