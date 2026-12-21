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

- `/` per `GET` wird die Resource ID übergeben
- `/?id` übergibt die guid per `GET`
- `/login` übergibt die Anmeldedaten per `POST`, damit sie nicht in der url sichtbar sind.
- `/signup` auch per `POST` mit dem gleichen Grund wie `/login`
- `/check-username` übergibt per `GET` den angefragen `username 

### Resource ID:
![](https://github.com/user-attachments/assets/aba71590-1b59-4195-b93c-64b784e61f14)        

Die Resource ID wird beim ersten Öffnen der Website in ein Cookie umgewandelt, damit immer die gleiche Datenbank adressiert wird. Sie wird bei jeder weiteren Request übergeben.

```ssh
Cookie: session=
.eJyrVirKTFGyUko1TTZPMzBM1U01MUzRNTG3SNa1NExL0zUxTjK3NDOyTEsySlLSUSpOLS7OzM-LR9ED0gLSAdKAor4WAPKeGsw.axxHjA.c3XMBV5DKss5q_Rp0a_CTw_VmCY
```    

### Erster Test:      

Eingabe von `'` in `username`:        
![](https://github.com/user-attachments/assets/07f4a73a-4b37-43fc-8796-64243baad4ce)         

Eingabe von `'` in `password`:          
 
![](https://github.com/user-attachments/assets/2240dbc7-3e2e-4674-941e-f159e4d52e79)       


### Übung 2.3 (Login-Bypass)    
Die Response zeigt, dass die Eingabe mit der Funktion validateAlphanumeric im Brower per Java-Script überprüft wird. Das Problem dabei ist, dass nur der Browser prüft, ob eine Eingabe erlaubt ist, wobei der Server (und damit die Datenbank) das dann möglicherweise nicht mehr machen, wodurch beliebige Eingaben angenommen werden würden.

![](https://github.com/user-attachments/assets/ea43e6e6-d7ee-4cdb-9281-8d338e01468d)       

### Intercepter: On

![](https://github.com/user-attachments/assets/55da4346-45c8-45ca-b7f9-7ff682e07fbd)     

Wir haben probiert, den Request im Burp abzufangen statt über das Formular. Dabei haben wir herausgefunden, dass der Benutzername stärker geprüft wird als das Passwort: dass es alphanumerische Zeichen sein müssen + eine bestimmte Länge.  
Das Passwort hat diese Überprüfung der alphanumerische Zeichen nicht, man braucht nur eine bestimmte Länge. 
Deswegen haben wir dann probiert mit dem Passwort in die Website zu kommen, 

### password-Feld: 

In der Response ist erkennbar, dass für password keine Überprüfung durch validateAlphanumeric stattfindet.

```ssh
usernameInput.addEventListener('input', () =>
	{
		validateInputLength(usernameInput, 'username-feedback');
		validateAlphanumeric(usernameInput, 'username-feedback');
	});

passwordInput.addEventListener('input', () => 
	validateInputLength(passwordInput, 'password-feedback'));
 ``` 
![](https://github.com/user-attachments/assets/7db7b1c4-0a09-4be9-9299-67098bf53125)       
Anhand der Response ist ersichtlich, dass der Server die Eingabe im password-Feld auch nicht überprüft.     

### Payload: 
 
Die SQL-query sieht vermutlich so aus:   

`WHERE username = 'username' AND password = 'password'`   

Es könnte sein, dass danach noch andere Bedingungen abgefragt wurden, wodurch Klammern gesetzt wurden. Diese muss man dann in der Payload hinzufügen. Anhand der Fehlermeldung "''')" scheint dies der Fall zu sein.     

Daraus wird die Payload konstruiert.

`') OR 1=1 -- `

- ' … schließt den string von password
- ) … schließt die Klammern danach
- OR 1=1 … ist immer true
- -- … Kommentiert den Rest der Zeile (potentielle andere Bedingungen) aus und verhindert Syntax-Fehler. In sqlite ist nach dem -- ein ' ' nötig.

### url-Encoded: 
`%27%29+OR+1%3D1+--+`

- `%27` … `'`
- `%29` … `)`
- `+` … ' '
- `OR` … bleibt `OR`
- `1` … bleibt `1`
- `%3D` … `=`
- `-` … bleibt `-`

### Repeater:   
![](https://github.com/user-attachments/assets/35fca09b-c078-4745-90c6-f9293609a0ca)       

Rechts im Inspector sieht man welche value password hat und was sie decodiert bedeutet.

### HTTP-Statuscode: 

Der HTTP-Statuscode ist nun `HTTP/2 302 Found` , was bedeutet, dass der Login funktioniert hat. Außerdem sieht man im Body ein Redirect (dieser funktioniert natürlich nicht, weil Burp Suite sich nicht weiterleiten lässt), welcher auch bestätigt, dass das Login funktioniert hat.

![](https://github.com/user-attachments/assets/fffe932d-71d0-4eca-9e12-4e48dd07175e)    

Das Login funktioniert nur mit `') OR 1=1 --` , aber nicht mit `%27%29+OR+1%3D1+--+`.       

## Übung 2.4 (Fremde Aufgabenliste)         

![](https://github.com/user-attachments/assets/5a42196d-a016-42fe-acfd-e984aaf82a8f)     

Bei einer Suche wird die Seite `/api/todo` abgefragt mit dem Parameter `?search= (GET)`. Dabei wird (ersichtlich in der Spalte `MIME type`) eine JSON-Datei zurückgegeben, welche `id`, `item`, `item_order`  und die `user_id` beinhaltet.

Da in `/api/todo?search` nach dem `item` gesucht wird und nur items mit `user_id = 1` (unsere ID) angezeigt werden, ist wahrscheinlich eine SQL-Query wieder für die Ausgabe zuständig.

### Alle Inhalte des eigenen users:     
![](https://github.com/user-attachments/assets/c8024393-693a-47af-84ac-a5de330ed320)        

Um alle Inhalte des users zu sehen kann man entweder die Query-Parameter bearbeiten, indem man `' --` einsetzt um den string zu schließen und dann den Rest auszukommentieren, oder man ruft einfach `/api/todo` im Browser auf:    

![](https://github.com/user-attachments/assets/edea7e53-0cef-4f23-a74a-b381a98c4619)       


### Alle Einträge von jedem user: 

Nun gibt man in der url wieder die Payload ein, aber diesmal für den Parameter `search`.

` %27+OR+1%3D1+--+`

#### Burp Suite:  

` HHC-Flag`      

![](https://github.com/user-attachments/assets/109b83b1-611a-4862-8c77-bf1ab2291f3a)           

`X-HHC-Completion: true`     

![](https://github.com/user-attachments/assets/45da7e8d-102b-48e7-bac7-6649ab3a4b93)      

#### Browser: 

` HHC-Flag`      

![](https://github.com/user-attachments/assets/4c389e82-d891-47d6-ae67-4d79026c015b)       

` Grüner Balken`      
![](https://github.com/user-attachments/assets/46818b63-8631-4856-9b4e-5f7f46e79978)       


## Übung 2.5 (Gegenmaßnahmen):     

Vermutete SQL-Abfrage nach dem Einsetzen des Payloads `') OR 1=1 -- ` im Passwort Feld:     

`SELECT * FROM users WHERE username = 'max' AND password = HASH('') OR 1=1 -- ');`     

Die Abfrage nach dem Einsetzen von ` ' OR 1=1 --` :     

`SELECT id, item, item_order, user_id FROM todos WHERE user_id = 1 AND item LIKE '%' OR 1=1 -- %'; ` 


Warum ist die `WHERE` - Bedingung für jede Zeile wahr:     
`AND` bindet stärker als `OR`. Die Bedingung wird als so genommen:     
`(... AND ...) OR 1=1`    

Weil `1=1` immer wahr ist, ist die ganze Bedingung für jede Zeile wahr. `--`  kommentiert den Rest der Abfrage aus.  

Warum ist eine clientseitige Prüfung keine Sicherheitsmaßnahme:        
Die Prüfung läuft im Browser und lässt sich umgehen, zum Beispiel mit Burp Intercept oder über die DevTools. Sie dient nur der Benutzerfreundlichkeit.  
 
Warum hat die serverseitige Prüfung nicht geholfen:    
Geprüft wurde nur der `username`. `password` und `search` wurden nicht geprüft. Ein Filter ist außerdem nie vollständig. Solange die Eingabe per String-Verkettung in die SQL-Abfrage eingebaut wird, bleibt die Lücke bestehen.


Wie können Prepared Statements die Injection verhindern: 
Die SQL-Abfrage wird dabei mit Platzhaltern (?) an die Datenbank geschickt. Die Werte werden getrennt übergeben und immer als Daten behandelt, nie als SQL-Code.

```ssh
import sqlite3, hashlib

def login(username, password):
    conn = sqlite3.connect("app.db")
    cur = conn.cursor()
    pw_hash = hashlib.sha256(password.encode()).hexdigest()
    cur.execute(
        "SELECT id FROM users WHERE username = ? AND password_hash = ?",
        (username, pw_hash),
    )
    user = cur.fetchone()
    conn.close()
    return user is not None
```        
Anmerkung: Der Code wurde mithilfe von Claude erstellt.   
         
Prompt: Schreibe eine Python-Funktion login(username, password) mit sqlite3, die prüft, ob ein Benutzer mit diesem Benutzernamen und Passwort in der Datenbank existiert. Das Passwort soll vor dem Vergleich gehasht werden. Verwende ein Prepared Statement mit Platzhaltern (?), damit SQL Injection nicht möglich ist. Die Funktion soll True zurückgeben, wenn ein passender Eintrag gefunden wird, sonst False.        
 
Erklärung zum Code: 
Das eingegebene Passwort wird zuerst mit SHA-256 gehasht, weil in der Datenbank nur Hashwerte gespeichert sind. Danach wird ein Prepared Statement ausgeführt, bei dem die SQL-Abfrage fest im Code steht und die Benutzereingaben nur über die Platzhalter `?` eingesetzt werden. Die Datenbank behandelt diese Eingaben deshalb immer als Werte und nie als SQL-Code. So kann ein Payload wie `' OR 1=1 --` die Abfrage nicht verändern, sondern zählt einfach als falsches Passwort. Die Funktion gibt nur dann True zurück, wenn ein passender Eintrag gefunden wird, und SQL Injection ist dadurch nicht möglich.          

Mechanismen zur Überprüfung wer du bist und was du sehen darfst: 
	
Beide Prüfungen steckten in derselben angreifbaren SQL-Abfrage wie die Benutzereingabe. Deshalb ließen sich beide auf die gleiche Weise umgehen.

|                | Authentifizierung                     | Autorisierung                     |
|----------------|---------------------------------------|-----------------------------------|
| Frage          | Wer bist du?                          | Was darfst du?                    |
| Hier           | Login                                 | Suche                             |
| Umsetzung      | SQL prüft `username` + `password`     | SQL-Bedingung `WHERE user_id = 1` |
| Umgangen durch | `') OR 1=1 --`                        | `' OR 1=1 --`                     |

