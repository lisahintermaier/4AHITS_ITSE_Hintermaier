Teammitglieder: Jonas Pichler, Jan Gabriel, Lisa Hintermaier           
Datum: 11.12.2026         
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
Bei der Website haben wir für Username und Passwort eine beliebige Eingabe gemacht.   
Ein Logins wurden auf Burp Suite abgefangen.     

Bei den Response:      
Welche Seiten und Formulare gibt es:      
![](https://github.com/user-attachments/assets/740f1ff2-0487-48e6-a990-fbd50ea1d623)     


An welche URL und mit welcher Methode schickt das Login-Formular seine Daten, wie heißen die Parameter:   
Methode: Post         
URL: /login        
![](https://github.com/user-attachments/assets/f62b68f4-62ec-4775-ac32-a9a48882c0dd)      



Wo steckt deine Resource ID in den Requests:   
wird in den Cookies gespeichert       
![](https://github.com/user-attachments/assets/23a01057-d52a-42d8-9383-b5de611c5888)   


Im Eingabefeld ein Hochkomma eintippen:      
![](https://github.com/user-attachments/assets/8cae6fb9-d17b-4e81-8e56-719f6c5b205b)   

Beobachtung:    
Es kommt eine Fehlermeldung, das nur alphabetische Benutzernamen gültig sind.   
![](https://github.com/user-attachments/assets/acc1f438-1496-4561-8812-34cfe35e6400)        

Welche Lücke entsteht, wenn Benutzereingaben ungeprüft in eine Datenbank Abfrage eingebaut werden:           
Die Lücke entsteht, wenn der Entwickler die Eingabe direkt und ungeprüft in den SQL-String zusammenbaut:       
` SELECT * FROM users WHERE name = '<Eingabe>' AND pw = '<Eingabe>'; `         
Tippt man in das Feld ein einzelnes Hochkomma ', dann schließt man den String im Query, die SQL-Syntax wird kaputt. der Server wirft eine Fehlermeldung oder gibt Müll aus.    


### Übung 2.3 (Login-Bypass)    
Die Überprüfung beim Login läuft im login Formular. Eine reine Prüfung im Browser kann man einfach umgehen, man schickst den Request  nicht über das Formular, sondern direkt. Dann wird die JS-Funktion nie ausgeführt.

Wir haben probiert, den Request im Burp abzufangen statt über das Formular. Dabei haben wir herausgefunden, dass der Benutzername stärker geprüft wird als das Passwort: dass es alphabetische Wörter sein müssen + eine bestimmte Länge.  
Das Passwort hat diese Überprüfung der alphabetischen Zeichen nicht, man braucht nur eine bestimmte Länge. 
Deswegen haben wir dann probiert mit dem Passwort in die Website zu kommen, 


Woran erkennen wir den Erfolg: 
