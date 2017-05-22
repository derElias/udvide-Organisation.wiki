Neben unserer gewählten Anwendungsarchitektur mit Einbeziehung des Vuforia Cloud Servers stand uns eine konkurrierende Architektur mit einer lokalen Speicherung aller Markerobjekte auf dem mobilen Endgerät zur Auswahl.
Dabei erkennt der mobile vuforia Klient einen Marker, und lädt zugehörigen Informationen direkt aus einer Datei mit Informationsobjekten im lokalen Speicher des mobilen Geräts.



Entscheidung für eine Architektur mit Vuforia Server
+ nur wirklich gescannte Objekte müssen vom Server geladen werden
+ lokaler Cache auf mobilen Endgerät wird klein gehalten
+ vuforia API kann verwendet werden und ist gut Dokumentiert
- Abhängig von Vuforia Server, der für uns eine BlackBox darstellt
- separate Anbindungen für udvide-Server und udvide-Client zu Vuforia-Server

gegen eine Architektur mit lokaler Speicherung aller Markerobjekte
- sämtliche Objekte eines Gebäudes müssen beim ersten Scan vom Server geladen werden
- lokale Datenhaltung auf mobilem Endgerät
- große Downloads für User
- Anbindung der lokalen Datenbank an Vuforia-Client schlecht dokumentiert

+ unabhänig von fremden Servern
+ einfachere Anbindung von Client an Server
+ unabhängig vom Internet

