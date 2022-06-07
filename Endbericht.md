# Projektbeschreibung

## Problemstellung
fertig

## Idee
fertig

## Inovation - Tobi
TODO: Kurz die inovativen Aspekte der Idee hervorheben.

# User Storys
In den Tabellen dazu muss markiert werden welche abgeschlossen wurden. (Wird nur im Word Dokument gemacht.)

# Game mechanics - Niklas
TODO: Genau Beschreibung von Funktion.

# Technologien - Niklas
TODO: Ergänzen mit den Technologien für den Live-Puls

# Architektur - Niklas/Ruth
TODO: Zeichnung anpassen
TODO: Beschreibung hinzufügen

**Authentification & Speicherung in Firebase**

Bei der erstmaligen Anmeldung in der App wird der\*die User\*in in Firebase zur Liste aller authentifizierten Nutzer\*innen hinzugefügt. Nur authentifizierte Nutzer\*innen haben Zugriff auf die Firebase-Datenbank. Hierbei bekommen sie auch automatisch eine zufällig generierte und eindeutige User-ID zugewiesen, unter welcher ein neuer Eintrag in der Datenbank mit den Eigenschaften "email", "personName", "sportMode" und "yearOfBirth" angelegt wird. Alle zukünftigen Datenbankzugriffe finden mit der User-ID statt, so kann sichergestellt werden, dass jede\*r Nutzer\*in nur Zugriff auf die eigenen Daten hat.

Bei jedem Start der App bzw. jeder Änderung des Datensatzes werden die Daten aus Firebase in die App geladen. Somit sind die Daten auch auf unterschiedlichen Geräten immer aktuell. Zur Kommunikation mit Firebase wird eine aktive Internetverbindung benötigt, allerdings speichert Firebase abgerufene Daten und Änderungen auch lokal ab und gleicht diese nach Wiederherstellung einer Internetverbindung mit der Datenbank ab, sodass die App im Falle einer Verbindungsunterbrechung normal weiterverwendet werden kann.

# Code Basis
https://github.com/KittyVN/E-Health

Unser Projekt ist ganz grundsätzlich in zwei Android Apps aufgetrennt. Unsere Main App und eine Hilfsapp, welche auf der Smartwatch direkt läuft und die Live Pulsdaten an unsere App schickt. Das Github Projekt selbst ist für die Main App und der Unterordner "wearOS" ist für die Hilfsapp. Unter "app/src/main" findet man den eigentlichen Appcode. Der "res" Ordner beinhaltet dabei alle Ressourcen und Layout files der App und die Ordnerstruktur "java/com/tuwien/e_health/" beinhaltet den eigentlichen Kotlin code. Dort sieht man auch die Aufteilung nach den Aktivitäten oder auch Seiten, welche unsere App besitzt. MainActivity is z.B.: der Homescreen der App, StatisticsActivity die Statistikseite, SettingsActivity die Einstellungsseite und SportsGameActivity die Sportspielseite. 

# Änderungen - Ruth
TODO: Unterschiede zur Ursprünglichen Idee erklären.

es ist eine extra Smartwatch App notwendig. (Nur Wear OS unterstützt)
Dadurch Anpassung der Technologien

# Verbesserungen - Ruth
TODO: Welche Punkte sind verbesserungs würdig oder was wäre noch wichtig zu ergänzen. 
Security

Datenschutz

Smart-App nicht unbedingt nötig

Weiterer Ausbau der Smartwatch App

Konzept trotzdem noch allgemein für alle Smart-watches möglich - nur dann geht der Live Puls nicht mehr. Dafür könnte mein im Code noch eine Option einbauen.

Wenn wirklich marktreif - iOS

Bessere Grafik

Alle anderen Nice-To-Have Stories

# Lessons-Learned - Ruth
TODO: Was ist gut gelaufen?

Wir haben alle Basis-Storys geschafft

Zeitplan wurde meist eingehalten

Gute Kommunikation

Gute Arbeitsaufteilung


TODO: was ist weniger gut gelaufen?

wenig Recherche

kein Prototyp

keine Layout festlegung

Doppelgleisigkeiten im Code

Nicht ganz sauberer Code

Nur eine Smartwatch zum Testen

TODO: Was nehmen wir für zukünftige Projekte mit?

Architektur im vorhinein

Farbschema am Anfang festlegen/ Ordnerstruktur

Weniger pfuschen (besserer Code)

mehr Android-Erfahrung