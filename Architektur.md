udvide gliedert sich in in zwei Komponenten: 

[1. Der udvide-Webserver](https://github.com/derElias/udvide-Server/wiki)<br />
udvide bietet einen aktuellen Debianserver ein, der Inhalte für den Client bereitstellt. Darauf kommt eine My-SQL-Datenbank zum Einsatz, die Informationen zu allen Objekten enthält, die dem System bekannt sind. Ein Apache2-Server stellt sowohl ein Content-Management-System für die Verwaltung von Objekten als auch ein Webinterface zur Verfügung, in das ein Gebäudeverantwortlicher neue Objekte eintragen und Informationen zu bestehenden Objekten hinzufügen kann.

1.1. Anbindung zum Vuforia-Server
Vom udvide-Webserver werden Markeridentifikatoren an die Vuforia-Cloud übermittelt. 

[2. Die udvide-Mobilapplikation](https://github.com/derElias/udvide-Client/wiki)<br />
Auf dem mobilen Androidgerät wird mittels der integrierten Kamera ein am jeweiligen Objekt angebrachter Marker fokussiert. Dieser wird von mobilem Vuforia



