[zurück zu: Architekturentscheidung](https://github.com/derElias/udvide-Organisation/wiki/Architekturentscheidung)  

![Benutzerinteraktionen](https://github.com/derElias/udvide-Organisation/blob/master/Sequenzdiagram.png)

Die Grafik zeigt einen möglichen verlauf des Lebenszyklus' eines Objekts zu dem Informationen angezeigt werden sollen im Lebenszyklus und dessen Interaktionen mit den Benutzern der Udvide-App. <br />
## Erzeugung
Der Verantwortliche für die Objekte in einem Gebäude ist am Udvide-Webinterface über seinen Browser angemeldet. Er erstellt von dort ein Benutzerkonto und weist diesem die Rechte zu ein Objekt zu erzeugen und zu verwalten. Somit übernimmt das Konto die Rolle des Objekteigners. <br />
## Anwendung/Zugriff
Der Besitzer des Kontos erstellt daraufhin ein Markerobjekt, intern als Target bezeichnet. Der zugehörige Marker wird physisch am realen Objekt im Gebäude angebracht. So kann jeder Benutzer der Androidanwendung Udvide den Marker scannen und erhält daraufhin Informationen, die ihm auf seinem mobilen Gerät angezeigt werden. <br />
## Aktualisierung
Der Objekteigner kann diese Informationen jederzeit aktualisieren. <br />
Ebenso kann er ein Zurücksetzen seines Passworts beim Gebäudeverantwortlichen beantragen. <br />
## Entfernung
Entschließt sich der Gebäudeverantwortliche das Benutzerkonto eines Objekteigners wieder zu entfernen, prüft das Content-Management-System, ob noch Targetobjekte existieren, die diesem Konto zugeordnet sind. In diesem Fall wird der Gebäudeverantwortliche explizit gefragt, ob auch das betreffende Target mitgelöscht werden soll.




[<div align="right">weiter zu: Serveraufbau](https://github.com/derElias/udvide-Organisation/wiki/Serveraufbau)