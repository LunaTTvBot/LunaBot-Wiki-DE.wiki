# Umfragen Plugin
von Patrick Conrad (SuNflOw1991)

## Funktionsweise:
Moderatoren und der Streamer selber können Umfragen anlegen. Diese können, mit diesem Umfragen Plugin, einfach verwaltet werden. Leider ist es nicht möglich eine einmal angelegte Umfrage zu bearbeiten, da die Syntax für das Kommando zu kompliziert werden würde. Dafür kannst du aber so viele Umfragen anlegen wie du möchtest :speak_no_evil:. Die meisten Kommandos kannst du, via privat Chat (whisper), direkt an den Bot senden. Die einzige Ausnahme ist das Anlegekommando. Dies funktioniert nur öffentlich weil der Bot sonst nicht weiß, in welchen Channel er die Chatter auffordern soll abzustimmen. Im Gegensatz dazu funktionieren alle Kommandos via öffentlichen Chat in einem Channel.  Lass uns einem Blick auf die Funktionsweise werfen:

### Umfrage anlegen
Zu aller erst musst du mindestens eine Umfrage anlegen. Dies kannst du mit oder ohne einem Titel (Welcher in der Regel eine Frage ist) tun.  
Um eine Umfrage mit Titel anzulegen musst du folgendes Kommando ausführen:
```
!poll create(TITLE) OPT1|OPT2|...
```
Die Syntax für eine Umfrage ohne Titel lautet:
```
!poll create OPT1|OPT2|...
```
Wie du bestimmt schon erkannt hast kannst du am Ende so viele Optionen hinzufügen wie du magst. Du musst sie nur mit dem sogenannten "Pipe Character" trennen `|`. Der Bot wird dir im Channel dann sagen dass er die Umfrage angelegt hat mit einer zugehörigen Nummer. Diese Nummer musst du dir merken da du sie für die weiteren Kommandos brauchst.

### Auflistung aller Umfragen
Solltest du einmal die Nummer für eine Umfrage vergessen haben oder sehen wollen welche Umfragen derzeit angelegt sind und in welchem Status sie sich befinden, dann kannst du dies mit dem folgenden Kommando erfahren:
```
!poll list
```
 
### Die einzelnen [Status](http://www.duden.de/rechtschreibung/Status)
Eine Umfrage kann sich in einem der 4 [Status](http://www.duden.de/rechtschreibung/Status) befinden:
* __Created__ (angelegt) - Die Umfrage wurde angelegt und kann gestartet werden
* __Started__ (gestartet) - Die Umfrage wurde gestartet. Die Zuschauer können abstimmen. Du kannst die Umfrage abbrechen.
* __Aborted__ (abgebrochen) - Die Umfrage wurde abgebrochen. Du kannst die Umfrage nun zurücksetzen und später neu starten oder direkt neu starten.
* __Finished__ (abgeschlossen) - Eine Umfrage ist bis zum Ende gelaufen. Du kannst die Ergebnisse einsehen.

### Umfrage starten
Wenn du eine Umfrage starten möchtest dann brauchst du die Nummer der Umfrage. Wenn du möchtest kannst du dem Bot auch mitteilen (in Minuten) wie lange die Umfrage dauern soll. Bestimmst du keine genaue Dauer, dann läuft die Umfrage für 5 Minuten.  
Um also die Umfrage Nummer 1 für 2 Minuten zu starten gibst du ein:
```
!poll start 1 2
```
Um die Umfrage Nummer 2 für 5 Minuten zu starten genügt:
```
!poll start 2
```

### Umfrage abbrechen
Manchmal kann es sein, dass du eine laufende(!) Umfrage abbrechen möchtest. Auch hier musst du die Nummer der Umfrage wissen:
```
!poll abort 1
```
Die Umfrage ist nun im "Aborted" (abgebrochen) Status. Um die Umfrage weiter zu verwenden musst du sie entweder zurücksetzen und später neu starten oder, mit dem Neustartkommando direkt neu starten. Eine abgebrochene Umfrage enthält keine Ergebnisse.

### Umfrage neu starten
Wenn du eine Umfrage abgebrochen hast, funktioniert das Startkommando nicht mehr. Stattdessen musst du dieses Kommando benutzen welches genauso funktioniert wie das Startkommando.  
Um also die Umfrage Nummer 1 für 2 Minuten erneut zu starten gibst du ein:
```
!poll restart 1 2
```
und bei 5 Minuten einfach nur die Nummer der Umfrage:
```
!poll restart 1
```

### Umfrage zurücksetzen
Wenn eine Umfrage abgebrochen oder beendet wurde, dann kann sie entweder direkt neu gestartet oder erst zurückgesetzt und dann gestartet werden. Mit diesem Kommando kannst du eine Umfrage zurück setzen. Für beendete Umfragen werden beim Zurücksetzen die Ergebnisse gelöscht.  
Um die Umfrage Nummer 1 zurückzusetzen brauchst du folgendes Kommando:
```
!poll reset 1
```

### Umfrage löschen
Umfragen können mit ihrer Nummer gelöscht werden:
```
!poll delete 1
```

### Ergebnisse und detaillierte Informationen erhalten
Wenn eine Umfrage beendet wurde, wird der Bot im Chat mitteilen welche Option, mit wie vielen Stimmen und Prozent, gewonnen hat. Wenn du genauer wissen möchtest wie die einzelnen Optionen abgeschnitten haben, dann kannst du dies mit diesem Kommando.  
Um also detaillierte Ergebnisse für die Umfrage 1 zu erhalten:
```
!poll result 1
```

### Abstimmen
Die Zuschauer in einem Channel können mithilfe der Nummer der Umfrage und der Nummer der Option abstimmen.  
Um bei der Umfrage 2 für Option 1 zu stimmen, muss der Zuschauer folgendes in den Chat schreiben:
```
!vote 2 1
```
der erste Wert steht für die Umfrage und der zweite Wert für die Option in dieser Umfrage.

## Änderungen:
| Datum | Beschreibung |
| -------------- | --- |
| __2016.05.02__ | Kommandos vereinfacht (alte Schreibweise mit ``:` ist aber noch möglich).<br>Beschreibung für das Abstimmen hinzugefügt. |
| __2016.04.29__ | Erste Veröffentlichung |