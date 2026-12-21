Teammitglieder: Jonas Pichler, Jan Gabriel, Lisa Hintermaier           
Datum: 11.12.2026, 18.12.2026, 21.12.2026              
Fach: ITSE5-Übungen                 
Link: https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lecture/05_sqli_task_tracker.html                 
 

# SQL Injection - North Pole Task Tracker         
 
### Übung 2.1 (Resource ID) 

UUIDv4 erzeugen:     
```ssh
187hahaxd@Mac ~ % python3 -c 'import uuid; print(uuid.uuid4())' 
95edc8cd-02e0-4134-89d1-33538281b08c
```     

![](https://github.com/user-attachments/assets/855d4c1c-b5be-4200-a07e-62b437870bd3)     
 


### Übung 2.2 (Erkennung) 

HTTP-History:     

![](https://github.com/user-attachments/assets/c653d59d-a4e0-46f0-b16c-a5aa07e3a0ba)       

### Seiten, Formulare und Methoden

### Seiten:    
- `/` … erstmaliges Aufrufen, wodurch die Datenbank erstellt wird. Sie ist für den Exploit irrelevant.         

- `/login` … zum Einloggen         

- `/signup` … zum erstmaligen Anmelden (für uns irrelevant, da ein Invite Code benötigt wird)       

- `/check-username` … überprüft, ob der username noch frei oder schon vergeben ist

### Formulare         
Sowohl `/login` , `/signup` als auch `/check-username` haben Formulare. Die Basis-url `/` wird in Resource ID genauer erklärt.         

`/login` :     

![](https://github.com/user-attachments/assets/2aa85af7-8954-40f0-8e04-e88c2fdaf0c0)       

`/login` hat die Übergabeparameter username und password, welche in der Request (links unten) sowie im Inspector unter Request body parameters (rechts unten) zu sehen sind.   

`/signup` :    

![](https://github.com/user-attachments/assets/04290277-7bf5-4eee-8e7c-3e1754fbb64f)      

`/signup` hat diesmal drei Übergabeparameter. Sowohl username und password wie `/login`, aber diesmal auch invite_code. Die Validierungs-Funktion ist jedoch nicht mehr auf der Client-Seite und eine SQL-Injection funktioniert hier nicht.

`/check-username` :        

![](https://github.com/user-attachments/assets/257f3902-4cc3-419c-96bc-a7d16465860f)          

`/check-username` hat nur einen Übergabe-Parameter, aber diesmal mit GET. Die Response gibt eine Rückmeldung, ob der username noch frei ist.  

`{"available":true}`     


### Methoden: 

- / per GET wird die Resource ID übergeben
- /?id übergibt die guid per GET
- /login übergibt die Anmeldedaten per POST, damit sie nicht in der url sichtbar sind.
- /signup auch per POST mit dem gleichen Grund wie /login
- /check-username übergibt per GET den angefragen username


### Übung 2.3 (Login-Bypass)    
Die Überprüfung beim Login läuft im login Formular. Eine reine Prüfung im Browser kann man einfach umgehen, man schickst den Request  nicht über das Formular, sondern direkt. Dann wird die JS-Funktion nie ausgeführt.

Wir haben probiert, den Request im Burp abzufangen statt über das Formular. Dabei haben wir herausgefunden, dass der Benutzername stärker geprüft wird als das Passwort: dass es alphabetische Wörter sein müssen + eine bestimmte Länge.  
Das Passwort hat diese Überprüfung der alphabetischen Zeichen nicht, man braucht nur eine bestimmte Länge. 
Deswegen haben wir dann probiert mit dem Passwort in die Website zu kommen, 


Woran erkennen wir den Erfolg: 
