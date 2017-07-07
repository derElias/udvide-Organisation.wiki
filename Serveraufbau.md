[zurück zu: Benutzerinteraktionen](https://github.com/derElias/udvide-Organisation/wiki/Benutzerinteraktionen)  

# LAMP
Der Udvide Webserver ist ein sogenanntes LAMP-System. Das heißt er setzt auf eine Softwarkombination aus dem Betriebssystem Linux (hier Ubuntu Server) und den Webserver Apache2 in Verbindung mit einem MySQL Datenbanksystem zum Einsatz kommt. Die Kommunikation zwischen Webserver und Datenbank wird durch einen PHP-Skriptinterpreter realisiert.

Für eine detailiertere Beschreibung einschließlich der eingesetzten Software, siehe [Serverstructure](https://github.com/derElias/udvide-Server/wiki/Serverstructure)

# 3-Tier-Architektur
Beim Aufbau des Servers kam eine Drei-Tier-Architektur zum Einsatz. Diese besteht aus folgenden Schichten:
### Anwenderschicht
In der obersten Schicht wird dem Benutzer ein Webinterface bereitgestellt, über das er Marker erzeugen und Informationen zu Objekten eingeben kann. Über das Webinterface greift der Benutzer auf das Content-Management-System zu. 

### Geschäftslogikschicht
Die mittlere Schicht beherbergt das Content-Management-System, das sämtliche Targets und zugehörige Informationen verwaltet. Ebenso findet hier die Verwaltung der Benutzerkonten und die Rechtevergabe statt. Die dazu benötigten Informationen werden aus der Datenbank entnommen und nach Veränderung wieder dorthin geschrieben. 

### Datenschicht 
Darunter liegt die relationale Udvide Datenbank, welche alle Objekte verwaltet und bei Bedarf der Geschäftslogik zur Verfügung stellt. 





![3_Tier](https://github.com/derElias/udvide-Organisation/blob/master/3_Tier.png)

[<div align="right">weiter zu: eingesetzte Software und Werkzeuge](https://github.com/derElias/udvide-Organisation/wiki/eingesetzte-Software-und-Werkzeuge)