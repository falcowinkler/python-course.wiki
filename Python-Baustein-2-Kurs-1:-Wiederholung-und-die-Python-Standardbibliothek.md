Herzlich wilkommen zum zweiten Teil des Kurses!

Nachdem wir die Grundlagen des Programmierens kennengelernt haben, 
liegt der Fokus in diesem Abschnitt auf dem Sammeln von Erfahrungen und dem Entdecken von coolen Dingen die man mit Python tun kann.

An den letzten zwei Terminen implementieren wir ein richtiges Projekt!
Welches Projekt das sein soll könnt ihr selber über eine Abstimmung in Slack festlegen. 
Eigene Ideen könnt ihr auch gerne an mich senden.

### Wiederholung

Wiederholung ist wichtig fürs erfolgreiche Lernen! 
Deshalb findet ihr zu jedem Thema aus dem ersten Kurs eine Aufgabe.. ahem. _**Challenge**_ die eure Fähigkeiten als Code Warrior auf die Probe stellt!!

*Challenge 1:* Variablen und Datentypen, Rechnen

Die erste Zeile ist vorgegeben: Ihr findet eine Variable temperatur_c mit einer Kommazahl als string vor.
Rechnet diese Temperatur in Kelvin um (+ 273.15) und gebt in einer lesbaren Nachricht die Temperatur in Kelvin aus,
zum Beispiel: Die aktuelle Temperatur ist x Kelvin.


```python3
temperatur = "19.5"
... Hier könnte ihr code stehen
```

*Challenge 2*: while - Schleife, Bedingungen

Gegeben sei eine Zahl n. 
Schreibt eine while - Schleife, die solange Folgendes ausführen soll, bis n den Wert 1 bekommt:
 - wenn n ungerade ist, multipliziere n mit 3 und addiere 1
 - wenn n gerade ist, teile n durch 2

Hier auch nochmal der *Pseudocode*, falls ihr Hilfestellung braucht.
```
n ist 17
solange n nicht 1 ist:
   gebe n aus
   wenn n ungerade bekommt n den neuen wert n*3 + 1
   sonst bekommt n den neuen wert n / 2
```

Versucht nun eine der beiden vorangegangenen Aufgaben in eine Funktion zu giessen.
Was sind sinnvolle Eingabe und -Rückgabeparameter?

*Challenge 3*: Objektorientierte Programmierung
    
Schreibt euch eine Klasse `Container`, die bei Initialisierung die Höhe, Länge und Breite des Containers als Parameter bekommt.
Für diese Klasse schreibt ihr dann eine Methode `volumen`, die das Volumen des Containers ausrechnet (Höhe x Breite x Länge).
```python3
class Container:
    
    def __init__(self, ...):
        ...
    
    def volumen(self):
        return ...
    
mein_container = Container(10,20,30)
print(mein_container.volumen())
```