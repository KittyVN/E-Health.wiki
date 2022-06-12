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
**BPM Pond**  
Der BPM Pond ist eher eine Art Gamifizierung der Pulswerte, das eigentliche Spiel ist das Sport Spiel im nächsten Punkt. Der BPM Pond passt sich an die Ruhepulswerte der letzten 6 Stunden an. Dafür werden die Pulswerte und die Aktivitäten der letzten 6 Stunden vom Google Fit Server geholt, und alle Pulswerte die in einen Aktivitätbereich fallen weggelassen (wir wollen nur den Ruhepuls). Wir teilen den Ruhepuls in 5 Kategorien ein.  

![image](https://user-images.githubusercontent.com/43379461/173254037-fb66b740-c4de-4e62-aa8f-b000502fbe7a.png)

Der Puls unter 60 kann entweder gut sein wenn der Sportlermodus aktiviert ist (man macht oft Sport -> Puls niedriger weil Herz stärker), oder unter 60 kann schlecht sein wenn der Sportlermodus nicht aktiviert ist (zu niedrig -> kann Zeichen für Herzproblem sein). Der Bereich von 60-100 ist ein generell akzeptabler Ruhepuls, wir haben ihn nochmal zweigeteilt für einen besseren und schlechteren. Der letzte Zustand vom Ruhepuls über dem maximalen Puls (220-Alter, wenn Alter nicht angegeben dann Standardwert = 180) ist theoretisch ziemlich unrealistisch und wird wahrscheinlich niemals eintreten, der Form halber haben wir ihn dazugegeben. Je besser der Zustand, desto aktiver und glücklicher werden die Tiere (zB. beginnt der Hase herumzuspringen) und die Landschaft wird schöner (zB. Baum mehr Blätter, mehr Sonne, ..), desto schlechter der Zustand, desto mehr beginnen die Tiere nur herumzuliegen und sind verärgert, die Landschaft wird auch entsprechend schlimmer. Mit dem Infobutton rechts unten vom Mainscreen bekommt man den Puls auch als Zahl angezeigt mit einer kurzen Nachricht, wie gut der Wert ist.

**Sport Spiel**

Das Sportspiel macht nur für stationäre Sportarten Sinn (zB. am Laufband laufen), damit man den Smartphone Bildschirm im Blick behalten kann. Wir haben fürs erste nur ein Spiel mit Laufanimationen gemacht. Zuerst wählt man die Zeit die man laufen will, dann kommt man auf die Spielseite. Jetzt kann nochmal der Startknopf gedrückt werden und das Spiel beginnt. Man sieht die Animation von einem laufenden Hasen, je nachdem wie sehr man sich anstrengt (je nachdem wie hoch die Pulswerte sind), kommt eine andere Animation vom Hasen (zB. Hase schlurft nur dahin bei niedrigen Puls da man anscheinend auch nicht am laufen ist, oder Hase läuft schnell bei hohem Puls, da man sich anscheinend mehr anstrengt). Zusätzlich zu den Animationen bekommt man den Livepuls und die ablaufende Zeit angezeigt. Man bekommt Zeitnachrichten nach 25%, 50%, 75% und 90% der Zeit mit einer kurzen Textnachricht angezeigt (zB. bei 75%: "75% over, Hold on!"). Zusätzlich bekommt man je nach Pulsbereich noch Pulsnachrichten, die sich in regelmäßigen Abständen wiederholen (zB. bei einem Puls unter 100, wo man sich anscheinend nicht besonders anstrengt: "Try harder! Get at least over 100 bpm!"). Die verwendeten Pulsbereich hier sind in folgender Tabelle dargestellt. Wenn der Sportlermodus aktiviert ist, ist der thr_min Wert (Target-Heart-Rate Minimum) gleich 0.65*(220-Alter) und thr_max = 0.85*(220-Alter), ist er nicht aktiviert, dann thr_min = 0.5*(220-Alter) und thr_max = 0.85*(220-Alter). Da man ja anscheinend weniger Sport macht, gilt das Herz schon ab einem niederen Bereich als gut trainiert.

![image](https://user-images.githubusercontent.com/43379461/173254969-801c75f7-35be-4932-8501-5a83ab2f2c44.png)

Die Zeit- und Pulsnachrichten werden immer nur ein paar Sekunden angezeigt.
Das Spielprinzip ist also, den Anwender oder die Anwenderin per Animationen, Zeit- und Pulsnachrichten zu motivieren, das Herz entsprechend gut zu trainieren. Langfristig würden sich dann auch Verbesserungen beim BPM Pond zeigen.

![image](https://user-images.githubusercontent.com/43379461/173254819-9ffa4ee8-99fe-4a56-8862-ab7c0cdd4da3.png)

# Technologien - Niklas

Android 9 / API 28 (Smartwatch App), Android 11 / API x (Smartwatch App)  
Die App wird ausschließlich für das Android Betriebssystem geschrieben. Zur Entwicklung verwenden wir Android Studio. 

Kotlin
Als Programmiersprache ist Kotlin gewählt worden.

Google-Fit-API
Google-Fit wird zur Kopplung der Smartwatch an die App und zur Speicherung von Pulsdaten und Aktivitätsdaten benutzt. Damit ersparen wir uns eine eigene Integration der Smartwatch in der App und beseitigt das Problem unterschiedlicher Anbindungen von unterschiedlichen Smartwatches, da von Google Fit bereits mehrere Watches unterstützt werden. Ebenfalls befreit uns die Kopplung mit Google Fit von der Umsetzung von Speicherung von Pulsdaten und Aktivitätsdaten, da dies schon Google für uns macht. Unsere App kann mit der Google-Fit-API an den gewünschten Google-Fit Account gekoppelt werden und liest von dort die Daten aus.

Messenger-API
Da wir nun doch eine eigene Smartwach App benötigen, müssen wir auch die Datenübertragung für das Sportspiel selber regeln. Für die Bluetoothübertragung der Live-Puls Werte wird die Messenger API benutzt.

Firebase
Für Nice-To-Have Features wird ein weiterer Speicherort benötigt da man in Google Fit nicht einfach beliebig Daten abspeichern kann. Für die Zusatzeinstellungen zur Verfügung zu stellen wird also noch ein andere Speicherort (für Geburtsjahr + Sportlermodus) benötigt. Benutzt wird dafür die Firebase SDK.

Photoshop
Anfällige Bilder und benötigte GIFs für die Animationen von der Teichlandschaft und vom Sportspiel werden selbstständig in Photoshop erstellt.

# Architektur - Niklas/Ruth
TODO: Zeichnung anpassen

**Authentification & Speicherung**

Bei der erstmaligen Anmeldung in der App wird der ausgewählte Google-Fit Account zur Liste aller authentifizierten Accounts in Firebase hinzugefügt. Nur authentifizierte Benutzerinnen und Benutzer haben Zugriff auf die Firebase-Datenbank. Hierbei bekommen sie auch automatisch eine zufällig generierte und eindeutige User-ID zugewiesen, unter welcher ein neuer Eintrag in der Datenbank mit den Eigenschaften "email", "personName", "sportMode" und "yearOfBirth" angelegt wird. Alle zukünftigen Datenbankzugriffe finden mit der User-ID statt, so kann sichergestellt werden, dass alle nur Zugriff auf die eigenen Daten haben. Der Google-Fit Account Zugriff wird zusätzlich über die Google Cloud Platform geregelt, um generell überhaupt die Anmeldung per Google Konto zu ermöglichen. Da sich das Projekt dort in einer "Testphase" befindet, sind momentan nur manuell festgelegte Accounts erlaubt.

Bei jedem Start der App bzw. jeder Änderung des Datensatzes werden die Daten aus Firebase in die App geladen. Somit sind die Daten auch auf unterschiedlichen Geräten immer aktuell. Zur Kommunikation mit Firebase wird eine aktive Internetverbindung benötigt, allerdings speichert Firebase abgerufene Daten und Änderungen auch lokal ab und gleicht diese nach Wiederherstellung einer Internetverbindung mit der Datenbank ab, sodass die App im Falle einer Verbindungsunterbrechung normal weiterverwendet werden kann.

**Pulswerte (Livepuls & Speicherung)**

Pulswerte werden grundsätzlich von der Smartwatch and das Smartphone über eine entsprechende (herstellerabhängige) App per Bluetooth geschickt. Diese App synchronisiert dann die Daten in die Google Fit App (zB. alle 5 Minuten), welche sie auf den Google Fit Server ladet. Wenn man Google Fit auch auf der Smartwatch hat, und die Smartwatch eine Internetverbindung hat, können sie theoretisch auch direkt hochgeladen werden. Unsere App lädt jetzt für den Mainscreen und die Statistik Seite die Pulswerte für einen entsprechenden Zeitbereich vom Google Fit Server herunter (Internetverbindung dafür benötigt).

Für das Sportspiel werden keine im Server abgespeicherten Daten benötigt, sondern Live Puls Werte (standardmäßig werden die Pulswerte nur alle 1-10 Minuten in Google Fit geladen). Dafür greifen wir direkt von der Smartwatch per Google Fit Sensor API auf den Herzratensensor zu und übertragen die Daten per Messenger API über Bluetooth auf unsere Smartphone App. Die Sensor API benötigt auch einen angemeldeten Google Fit Account, also muss man sich auf der Watch auch anmelden (nur in Google, nicht in Firebase). Der Account wird aber nach der ersten Anmeldung zwischengespeichert (wie auf der Smartwatch App), man muss sich also nicht bei jedem Neustart neu anmelden. Die Werte werden auch nicht noch extra im Server abgespeichert (Internetverbindung für das Spiel somit nicht benötigt).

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