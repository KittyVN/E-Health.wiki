# Projektbeschreibung

## Problemstellung
Ein hoher Puls ist gefährlich, besonders wenn er dauerhaft erhöht ist. Die Ursachen für einen erhöhten Puls sind vielfältig, wie zB. Übergewicht, Krankheiten oder Medikamente. Aber auch beeinflussbare Faktoren wie Rauchen, Koffeinkonsum oder Stress können den Puls erhöhen. Ein normaler Ruhepuls (dh. wenn sich der Körper in Ruhe befindet) beträgt bei Erwachsenen 70-80 Schläge pro Minute. Beträgt der Ruhepuls über einen längeren Zeitraum 90 Schlägen pro Minute oder mehr, gilt der Puls als gefährlich erhöht, da die vermehrten Schläge zu einer erhöhten Belastung des Herzmuskels und in Folge zu einer Schwächung des Herzens führen. Je höher der Puls, desto höher die Chancen auf einen Herzinfarkt und damit auch einen früheren Tod. [1] Sollte man einen zu hohen Puls haben macht es also durchaus Sinn zu versuchen, diesen zu senken.

[1] O’Neal, Wesley T., et al. “Heart Rate and Ischemic Stroke: The Reasons for Geographic and Racial Differences in Stroke (Regards) Study.” International Journal of Stroke, vol. 10, no. 8, Dec. 2015, pp. 1229–1235, doi:10.1111/ijs.12620., 13. 04. 2022


## Idee
Die App "BPM-Pond" soll hier zur Hilfe kommen. Das Ziel der Anwendung ist, mittels Gamification- und Serious-Game-Ansätzen eine längerfristige Pulssenkung herbeizuführen. Dabei verwendet sie Pulsdaten aus Google's Health-Anwendung Google Fit, die mithilfe einer Smartwatch aufgezeichnet werden.  
Beim Start der App erwartet die Benutzer\*innen ein Bild eines Teiches. Um den Teich herum befinden sich verschiedene Tiere. (Abb. 1) Das Verhalten der Tiere hängt vom durchschnittlichen Puls der letzten 6 Stunden ab. Ist der Puls zu hoch, beginnen die Tiere, ein gestresstes Verhalten zu zeigen (zB. zittern). Somit bekommen die Nutzer\*innen direkt beim Start der App visuelles Feedback über die Höhe ihres Pulses.  
![stufe_1](https://user-images.githubusercontent.com/43379461/167699652-e6ee7243-77cc-4346-9a61-d0635e7ba060.png)
_Abb. 1: Teich beim Öffnen der App (Skizze ohne Animationen)_  

Ausdauersport ist ideal, um den Herzmuskel zu trainieren und so den Puls längerfristig dauerhaft zu senken. [1] Daher gibt es in der App einen Sport-Modus, der zum Laufen animieren soll. Die Nutzer\*innen wählen hierfür eines der Tiere aus, welches sich dann zu einer Laufbahn bewegt und für eine vorher definierte Zeit zusammen mit den Nutzer\*innen läuft. Neben Ausdauersport sind auch Entspannungsübungen gut dafür geeignet, den Ruhepuls zu senken [2], welche auch in der App auch verfügbar sind.
Zur langfristigen Kontrolle des Pulses gibt es in der App auch die Möglichkeit, sich Statistiken über auswählte Zeiträume anzusehen.

[1] Carter, J.B., Banister, E.W. & Blaber, A.P. Effect of Endurance Exercise on Autonomic Control of Heart Rate. Sports Med 33, 33–46 (2003). https://doi.org/10.2165/00007256-200333010-00003, 15.05.2022

[2] van Dixhoorn, J., White, A., Relaxation therapy for rehabilitation and prevention in ischaemic heart disease: a systematic review and meta-analysis, European journal of cardiovascular prevention and rehabilitation, Volume 12, Issue 3, 1 June 2005, Pages 193–202, https://doi.org/10.1097/01.hjr.0000166451.38593.de, 15.05.2022


## Inovation - Tobi
BPM-Ponds innovative Idee ist es, die Herzrate nicht nur zu überprüfen und den User\*innen Feedback zu geben, sondern durch medizinisch wirksame Übungen (Ausdauersport, Entspannung) mittels Gamifikation dazu zu animieren, den eigenen Puls zu senken. Diese Übungen sind direkt in der App verfügbar und interagieren mit dem User während der Ausführung.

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
In der ursprünglichen Idee war vorgesehen, dass der Puls-Sensor der Smartwatch direkt über das Smartphone auslesbar ist. Leider ist es mit der Google Fit API nicht möglich den Puls-Sensor der Samsung Watch 4 direkt auszulesen. Deswegen wurden das Technologie-Set und die Architektur angepasst. Wie schon beschrieben gibt es eine extra Wear OS App für die Smartwatch, welche mit der Android App am Smartphone via Bluetooth die Live-Puls-Werte überträgt. Durch diese zusätzliche App lässt sich die Live-Puls Funktion im Sport-Spiel nur mit einer Smartwatch mit Wear OS nutzen.

Nur Nutzer mit einem authentifizierten Google-Konto können auf einen Firebase-Server zugreifen. Daher musste die Anmeldung mit einem Google-Konto für die Anwendung angepasst werden, um ein authentifiziertes Google-Konto dem Firebase-Server übergeben zu können.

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