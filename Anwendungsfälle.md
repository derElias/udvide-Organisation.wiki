# Standardanwendungsfall Marker scannen
Kernaufgabe der Anwendung ist es zusätzliche Informationen zu mit Markern versehenen Objekten, beispielweise Bürotüren oder Exponate einer Ausstellung auf mobilen Androidgeräten anzuzeigen.

Dafür ist es nötig, dass der Appnutzer den Marker, der direkt am Objekt angebracht ist, mit der Kamera seines Geräts scannt. Anschließend werden in der grafischen Benutzerschnittstelle der App die zuvor in der Webschnittstelle des Udvideservers hinterlegten Informationen angezeigt. 
Sollte hier ein HTTP-Link zu einer Webseite oder einer E-Mail-Adresse hinterlegt sein, kann der Anwender diesen direkt in seinem Standardwebbrowser oder Standardemailprogramm öffnen, um weitere Inforamtionen einzuholen oder einen Objektverantwortlichen zu kontaktieren. <br />
[Use Case Diagram](https://github.com/derElias/udvide-Organisation/blob/master/udvide_standard_usecase.pdf)

# Standardanwendungsfall Objekt anlegen
Objekt- und Gebäudeverantwortliche müssen in der Lage sein, neue Objekte in der Datenbank anzulegen. Dies erfordert die Eingabe eines eindeutig identifizierenden Namens. Ist dieser schon in der Datenbank vorhanden, wird er vom System um einen Zahlenwert ergänzt, um eine eindeutige Zuordnung zum Objekt herstellen zu können. Zusätzlich wird ein Informationsobjekt angelegt, in das der Nutzer anschließend Informationen eintragen kann. Es müssen nich zwangsläufig Informationen beim Anlegen des Objekts eingetragen werden. Dies kann später nachgeholt werden. 
Zu jedem Ojbekt muss ein Marker zugeordnet werden. Dieser kann entweder vom Benutzer selbst hochgeladen oder in der Webschnittstelle direkt generiert werden. <br />
[Use Case Diagram](https://github.com/derElias/udvide-Organisation/blob/master/Objekt_anlegen.pdf)

# Anwendungsfall Objektinformationen ändern
Die zusätzlichen Informationen eines Objekts werden in dessen Lebenszyklus voraussichtlich mehrfach geändert. Damit nicht jedesmal ein neuer Marker erstellt und angebracht werden muss, ist es nötig, die Informationen, welche mit einem Marker verknüpft sind getrennt zu ändern. Dabei kann ein Objekt- oder Gebäudeverantwortlicher Texte, Bilder und Links zu Webseiten oder E-Mailadressen hinzufügen. <br />
[Use Case Diagram](https://github.com/derElias/udvide-Organisation/blob/master/Informationen_aendern.pdf)


[Use Case Diagram](https://github.com/derElias/udvide-Organisation/blob/master/Informationen_aendern.pdf)
