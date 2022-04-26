### Wie verbinde man das Projekt in Android Studio mit dem Google Cloud Projekt?
=> für Anmeldung mit Google Account notwendig

1. Projekt mit Github in Android Studio laden (File -> New -> Project from Version Control)
2. Auf "Gradle" drücken

![image](https://user-images.githubusercontent.com/43379461/165320699-41d71a2f-eefe-48e6-9e0e-1ae59a17e6fe.png)

3. Auf den Elefanten drücken

![image](https://user-images.githubusercontent.com/43379461/165321192-f4d7780a-3e4d-4415-a022-5b556b44f07f.png)

4. Im Pop Up "gradle signinReport" eingeben und Enter drücken

![image](https://user-images.githubusercontent.com/43379461/165321614-1f7c2247-d30e-4ca7-ae34-d176f7785032.png)

5. SHA1 Key aus der Console rechts unten rauskopieren

![image](https://user-images.githubusercontent.com/43379461/165321857-213a5213-d87e-43a8-be58-76c485e33d4c.png)

6. Ins Google Cloud Projekt gehen (Daniel hat jedem Einladungsemail geschickt)
7. Auf APIs & Services

![image](https://user-images.githubusercontent.com/43379461/165322269-4c01fa18-18e8-4d1b-bb2e-d7939bd6eaf8.png)

8. Credentials -> Create Credentials -> OAuth client ID

![image](https://user-images.githubusercontent.com/43379461/165322484-f2cf45e5-0799-4219-ac08-410861e00b8b.png)

9. Halt alles eingeben und Create drücken  
Application type = "Android"  
Name = "Thomas Brezina xyz"  
Package Name = "com.tuwien.e_health" (steht im AndroidManifest.xml in Android Studio in der 3. Zeile, sollt überall gleich sein)  
SHA1 Key = den vorher rauskopierten  

![image](https://user-images.githubusercontent.com/43379461/165322689-9a1df272-e7e4-4f3b-81a3-ca6de5f1ec27.png)

**FERTIG **  
(das "it may take 5min to few hours to accept isn blödsinn, sollt sofort hinhaun)  
Zusätzliche Emailadressen für Google Fit Accounts könnts im Reiter "oAuth consent screen" im Google Cloud Projekt dazuschreiben  

In Android Studio nicht vergessen oben signinReport wieder auf app zu ändern sonst startets ihr danach immer den signinReport.

![image](https://user-images.githubusercontent.com/43379461/165323590-64524c08-f90f-4a9b-8c0f-f745236b6a73.png)




