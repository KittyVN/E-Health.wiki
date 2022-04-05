Als Word: [Gameing_Aspekte.docx](https://github.com/KittyVN/E-Health/files/8419527/Gameing_Aspekte.docx)


# Puls

### Maximaler Puls  
Der maximale Puls sollte nicht überschritten werden. Grob 220-Alter, desto jünger, desto höher kann der Wert sein.  
### Ruhepuls/Resting Heart Rate rhr  
| Typ  | Alter | Puls
| ------------- | :-------------: | :-------------: |
| Neugeborene	   | 0-1 Monate  | 70-190 bpm |
| Kleinkind	  | 1-11 Monate  | 80-160 bpm |
| Kinder| 1-4 Jahre | 80-130 bpm |
| Kind	  | 5-9 Jahre  | 70-115 bpm |	
| Erwachsene, Jugendliche	| > 10 Jahre  | ~60-100 (besser 60-80) |	
| Athleten	|-  | 40-60 bpm |
				
Die Resting Heart Rate (Rhr) ist der Puls außerhalb von stärkeren körperlichen Aktivitäten (nicht der Puls während dem Schlaf).  
	
https://medlineplus.gov/ency/article/003399.htm  
https://www.netdoktor.at/diagnostik/puls-messen/ruhepuls/  


### Target Heart Rate thr  
Der „gewünschte“ Puls bei körperlichen Aktivitäten, da wo das Herz noch nicht zu stark überlastet, aber trotzdem gefordert ist.  
thr = 220-Alter * 0.7 bis 220-Alter *0.85 (oder 0.5,0.6 – 0.85 je nach Quelle)  

https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/exercise-intensity/art-20046887?p=1

# Teich

![image](https://user-images.githubusercontent.com/43379461/161787281-045e761d-1a7d-4c81-a7fb-e4ff6d193561.png)


Der Teich wird je nach Zustand vom Ruhepuls der letzten Zeit (xx-Tage, zB. letzten 2 Monate, macht keinen Sinn die Werte vor einem Jahr mit einzuberechnen) als GIF geladen. Entweder das GIF bleibt für jeden Start der App dasselbe, oder es wird zusätzlich mit einer Subskription auf den einkommenden Puls bei jedem Wert der neue Zustand berechnet, entspricht der Zustand nicht dem momentanen, wird des GIF vom nächsten Zustand geladen.

Der Zustand ergibt sich je nachdem, wie gut der Ruhepuls der letzten Zeit in Relation zu einem Vergleichswert ist. Mögliche Zustände wären:  

![image](https://user-images.githubusercontent.com/43379461/161787704-07049a4d-ba02-424e-b284-a055611864bb.png)


Der x Wert könnte der Mittelwert von einem entsprechenden Zeitrahmen sein. Die beiden Normal Bereiche könnte man auch zu einem Zustand zusammenfassen, je nachdem wie man will. Es ist fraglich, wie man zu niedrigen Puls wertet. Wenn bpm < 60 und man Sportler ist, dann wäre das ein idealer Puls, für bpm < 60 und man ist kein Sportler, wäre das eher schlecht. Die App muss also die Möglichkeit bieten, entweder Sportzeiten zusätzlich zu tracken/diese einzugeben (so lala -> ab wie vielen „Sporteinheiten“ ist man Sportler …), oder dies in den Einstellungen über True/False (Sportler/kein Sportler) regeln. 
Für den Ruhepuls dürfen keine Schlafzeiten und Zeiten mit größeren körperlichen Aktivitäten mit einberechnet werden, da diese mit dem sehr hohen oder sehr niedrigen Puls das Ergebnis für den Ruhepuls verfälschen würden. Sportzeiten kann man einfach mit einem Toggle Button ignorieren, Schlafzeiten wären wahrscheinlich gescheiter über die Zeit (aber auch nicht ideal). Kommt halt darauf an, ob man die Smartwatch während dem Schlaf überhaupt trägt, möglicherweise kann der Schlaffall einfach ignoriert werden. 
Je nach Zustand wird das GIF anders aussehen, desto schlechter, desto inaktiver, zittriger werden die Tiere, das Wetter wird schlechter, … Je besser, desto aktiver sind Tiere, Wetter ist besser, …

# Laufmodus

Es gibt verschiedene Sportarten, die mit einem oder mehreren Tieren gemacht werden können (zB. Springschnurspringen, Laufen, Radfahren, … macht generell nur für stationäre Sportarten Sinn, weil man sonst nicht aufs Handy schauen kann). Dafür wechselt man auf die entsprechende Sportart und gibt die Dauer der Einheit an. 

![image](https://user-images.githubusercontent.com/43379461/161787521-8186872b-6763-43df-b6a3-7486f418aac9.png)





Dir werden zB nach 25%, 50% 75%, 90% entsprechende Nachrichten angezeigt („90% um, fast geschafft 😊 „, „25% vorbei, nur weiter so😊“, blablabla). Zusätzlich wird der Puls getrackt, das Spiel achtet darauf, ob man sich in der Target Heart Rate Area aufhält. Ist man zu weit darüber oder darunter kommen entsprechende Nachrichten („Oida streng dich mehr an“, „schraub einen Gang runter“, blablabla). Das Tier macht die Sportart auch desto enthusiastischer mit, je besser der Puls ist. Dafür werden wieder entsprechende GIFS geladen. Sinn machen würde eines für unter der thr (Tier wird fauler), eines in der thr (Tier macht gescheit mit) und eines über der thr (Tier strengt sich voll an). Während dem Spiel wird auch automatisch der Sporttoggler angestellt.




[1] https://www.netdoktor.at/diagnostik/puls-messen/ruhepuls/
[2] https://www.onhealth.com/content/1/normal_healthy_heart_rate_charts_health_heart
[3] https://medlineplus.gov/ency/article/003399.htm
[4] https://www.heart.org/en/healthy-living/fitness/fitness-basics/target-heart-rates
[5] https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/exercise-intensity/art-20046887?p=1

