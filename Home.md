# Willkommen im Udvide Organisations Wiki

Dieses Repository richtet sich an potentielle Kunden sowie Projektleiter, die dieses Projekt evtl. weiterführen. Tiefergehende technische Dokumentationen entnehmen Sie bitte den jeweiligen Repositories des [Udvide-Clients](https://github.com/derElias/udvide-Client/wiki) und des [Udvide-Servers](https://github.com/derElias/udvide-Server/wiki).

Udvide ist ein Objektinformationssystem, dass aktuell im Rahmen eines Programmierprojekts im Sommersemester an der Fachhochschule Würzburg-Schweinfurt erstellt wird. Es stellt moderne Augmented-Reality-Anwendung dar, die es Nutzern ermöglicht, Informationen zu Objekten in ihrer unmittelbaren Nähe mittels eines mobilen Androidgeräts zu erhalten. <br /> Mögliche Anwendungsgebiete sind dabei der Einsatz in öffentlichen Institutionen, Bürogebäuden, Museen und Ausstellungen.

# Inhaltsverzeichnis
1. [Motivation und Zielsetzung](https://github.com/derElias/udvide-Organisation/wiki/Motivation-und-Zielsetzung)
2. [Featurelist](https://github.com/derElias/udvide-Organisation/wiki/Featurelist)
3. [Projektteam](https://github.com/derElias/udvide-Organisation/wiki/Projektteam)
4. [Vorgehensmodell](https://github.com/derElias/udvide-Organisation/wiki/Vorgehensmodell) <br />
5. [Rollen im System und Userstories](https://github.com/derElias/udvide-Organisation/wiki/Rollen-im-System-und-Userstories)
6. [Anwendungsfälle](https://github.com/derElias/udvide-Organisation/wiki/Anwendungsf%C3%A4lle)
7. [Architektur](https://github.com/derElias/udvide-Organisation/wiki/Architektur) <br />
7.1. [Architekturentscheidung](https://github.com/derElias/udvide-Organisation/wiki/Architekturentscheidung) <br />
7.2. [Benutzerinteraktionen](https://github.com/derElias/udvide-Organisation/wiki/Benutzerinteraktionen) <br />
7.3. [Serveraufbau](https://github.com/derElias/udvide-Organisation/wiki/Serveraufbau) <br />
9. [eingesetzte Software und Werkzeuge](https://github.com/derElias/udvide-Organisation/wiki/eingesetzte-Software-und-Werkzeuge)
10. [Frameworkentscheidung](https://github.com/derElias/udvide-Organisation/wiki/Frameworkentscheidung)
11. [Quellcodeaktualisierung](https://github.com/derElias/udvide-Organisation/wiki/Quellcodeaktualisierung)
12. [Qualitätssicherung](https://github.com/derElias/udvide-Organisation/wiki/Qualit%C3%A4tssicherung)
13. [Benutzerleitfaden](https://github.com/derElias/udvide-Organisation/wiki/Benutzerleitfaden) <br />
13.1. [mobile Android Anwendung](https://github.com/derElias/udvide-Organisation/wiki/Benutzerleitfaden#mobile-android-anwendung) <br />
13.2. [Webschnittstelle](https://github.com/derElias/udvide-Organisation/wiki/Benutzerleitfaden#webschnittstelle)
14. [FAQ](https://github.com/derElias/udvide-Organisation/wiki/Frequently-Asked-Questions)
15. [Projektverlauf](https://github.com/derElias/udvide-Organisation/wiki/Projektverlauf)
16. [Lizenz](https://github.com/derElias/udvide-Organisation/wiki/Lizenz)
17. [Glossar](https://github.com/derElias/udvide-Organisation/wiki/Glossar)


# Abbildungsverzeichnis
1. [Projektteam mit Verantwortungsbereichen](https://github.com/derElias/udvide-Organisation/blob/master/Verantwortlichkeiten.png)
2. [Anwendungsfall Marker scannen](udvide_standard_usecase_01.png)
3. [Anwendungsfall Objekt anlegen](Objekt_anlegen_01.png)
4. [Anwendungsfall Informationen aendern](Informationen_aendern_01.png)
5. [Anwendungsarchitektur](https://github.com/derElias/udvide-Organisation/blob/master/Udvide_Architecture_01.png)
6. [Architekturentscheidung: alternative Architektur](https://github.com/derElias/udvide-Organisation/blob/master/AlternativeArchitecture_01.png)
7. [Benutzerinteraktionen im Lebenszyklus eines Targetobjektes](https://github.com/derElias/udvide-Organisation/wiki/Benutzerinteraktionen)
8. [Serveraufbau: 3-Tier-Architektur](https://github.com/derElias/udvide-Organisation/blob/master/3_Tier.png)
9. [Benutzerleitfade: Marker Scannen](https://github.com/derElias/udvide-Organisation/blob/master/Scanning_a_Marker_klein.png)
10. [Benutzerleitfaden: Marker gescannt](https://github.com/derElias/udvide-Organisation/blob/master/Marker_Scanned_klein.png)
11. [Benutzerleitfaden: History](https://github.com/derElias/udvide-Organisation/blob/master/History_klein.png)
12. [Benutzerleitfaden: History löschen](https://github.com/derElias/udvide-Organisation/blob/master/History_Delete_Window_klein.png)
13. [Benutzerleitfaden: Anmeldebildschirm](https://github.com/derElias/udvide-Organisation/blob/master/Login.png)
14. [Benutzerleitfaden: Administratorsicht](https://github.com/derElias/udvide-Organisation/blob/master/AdminMainView.png)
15. [Benutzerleitfaden: Benutzer ändern](https://github.com/derElias/udvide-Organisation/blob/master/UpdatingAdmin.png)
16. [Benutzerleitfaden: Kartenansicht](https://github.com/derElias/udvide-Organisation/blob/master/MapView.png)
17. [Benutzerleitfaden: Kartenauswahl](https://github.com/derElias/udvide-Organisation/blob/master/SelectingMap.png)
18. [Benutzerleitsfaden: Karten ändern](https://github.com/derElias/udvide-Organisation/blob/master/MapUpdateWindow.png)
19. [Benutzerleitfaden: Editoransicht](https://github.com/derElias/udvide-Organisation/blob/master/EditorView.png)
20. [Benutzerleitfaden: Marker ändern](https://github.com/derElias/udvide-Organisation/blob/master/TargetCreation.png)
21. [Projektverlauf: Zeitplan](https://github.com/derElias/udvide-Organisation/blob/master/udvide_zeitplan_ressourcen_01.png)
22. [Projektverlauf: Gantt Chart](https://github.com/derElias/udvide-Organisation/blob/master/udvide_gantt_resourcen_01.png)

[<div align="right">weiter zu: Motivation und Zielsetzung</div>](https://github.com/derElias/udvide-Organisation/wiki/Motivation-und-Zielsetzung)