Herzlich wilkommen zum zweiten Teil des Kurses!

Nachdem wir die Grundlagen des Programmierens kennengelernt haben, 
liegt der Fokus in diesem Abschnitt auf dem Sammeln von Erfahrungen und dem Entdecken von coolen Dingen die man mit Python tun kann.

An den letzten zwei Terminen implementieren wir ein richtiges Projekt!
Welches Projekt das sein soll könnt ihr selber über eine Abstimmung in Slack festlegen. 
Eigene Ideen könnt ihr auch gerne an mich senden.

### Wiederholung

Wiederholung ist wichtig fürs erfolgreiche Lernen! 
Deshalb findet ihr zu den Themen aus dem ersten Kurs eine Aufgabe.. ahem. _**Challenge**_ die eure Fähigkeiten als Code Warrior auf die Probe stellt!!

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

Und jetzt die *Ultimative challenge*

In dieser Aufgabe implementieren wir eine Variante des Spiels "Hangman" (in Deutsch kennt man es glaub ich unter "Galgenmännchen" oder so). Der Spiellogik ist wie folgt: Es gibt ein geheimes Wort (z.B. in Python in einer Variable geschrieben.) Der Spieler bekommt 10 Möglichkeiten Buchstaben von dem Wort aufzudecken.

```
Rate einen Buchstaben: s
s___________
Rate einen Buchstaben: c
sc__________
Rate einen Buchstaben: e
sc____e___e_
Rate einen Buchstaben: t
sc____e_t_e_
Rate einen Buchstaben: y
sc____e_t_e_
Rate einen Buchstaben: x
sc____e_t_e_
Rate einen Buchstaben: q
sc____e_t_e_
Rate einen Buchstaben: h
sch___e_t_e_
Rate einen Buchstaben: r
sch___e_t_er
Rate einen Buchstaben: n
schn__e_t_er

Alle Rateversuche aufgebraucht
Rate jetzt das wort: 
schnabeltier
gewonnen!!
```

Ein paar Tipps dazu,
 - Speichert euch die aufzudeckenden Buchstaben in einer Liste
 - Zeichenketten können mit einer `for` schleife iteriert werden
 - mit `print("mein_text",end="")` könnt ihr etwas auf die Konsole ohne Zeilenumbruch schreiben
 - Die Anzahl der Versuche könnt ihr mit einer Klassischen Zählschleife, wie wir es schon häufig gemacht haben, abgearbeitet werden

### Dateien

Bisher wurden alle Daten in unseren Programmen gelöscht, sobald das Programm beendet wurde. (Nur die Konsolenausgabe bleibt im Notebook). 
Um Daten zu persistieren oder einfach Informationen aus einer Datei zu lesen, gibt es in Python eine Built-In Funktion
`open`. 

Diese Funktion liefert eine Referenz auf eure Datei. Ihr könnt eine Datei im Modus `w` für 'write', `a` für 'append',  und `r` für read öffnen.

Es ist dabei wichtig, eine Datei nach Verwendung immer mit `close` zu schließen. Sonst kann es zu Problemen kommen wenn die Datei erneut geöffnet wird, und es werden Ressourcen verschwendet.

Die Methode `write` fügt keinen Zeilenumbruch ein, wie ihr das von `print` gewohnt seid. Ein Zeilenumbruch muss mit der sog. Escape-Sequenz `\n` manuell hinzugefügt werden.

```python3
# Schreiben in eine Datei

file_object = open("kundendaten.txt", "w")
file_object.write("Herr Meier, 42, Angestellt\nHerr Müller, 32, Selbstständig")
file_object.close()

# Lesen einer Datei
file_object = open("kundendaten.txt", "r") # read-mode
# Zeile für zeile in einer Schleife
for line in file_object:
    print(line)

# Die Referenz sollte geschlossen werden, damit andere Programme
# Wissen, dass wir die Datei nicht mehr brauchen
file_object.close()
```
Die Sache mit dem `close` könnt ihr euch mit dem `with` Schlüsselwort einfacher machen. Dieses definiert einen Codeblock, nach dessen Ausführung die geöffnete Datei immer geschlossen wird.
```python3
with open("kundendaten.txt", "r") as file_object, open("ausgabe.txt", "a") as out:
    for line in file_object:
        print(line)
```

### Übung: Umgang mit Dateien

In dieser Übung ist eine Textdatei nötig, in der ein paar Textzeilen mit Wörtern drin stehen.
Diese Datei könnt ihr zum Beispiel mit Thonny erstellen: `New` anklicken und unter Format `text files` auswählen.
Dann könnt ihr euch zum Beispiel den Inhalt dieser Website (oder sonst irgend einen Quatsch 😉) dort reinkopieren.

Danach sollt ihr ein Python-Programm schreiben, welches die Wörter in eurer neuen Textdatei zählt.
Dazu muss euer Python-Skript im *selben* Ordner wie die Textdatei liegen.

### Die Python Standardbibliothek

Viele Dinge muss man in Python-Programmen häufiger tun, z.B. eine Datei herunterladen, einen neuen Ordner anlegen oder eine grafische Oberfläche anzeigen. Für solche Dinge die man nicht jedes mal neu "erfinden" möchte gibt es python - Bibliotheken. Bibliotheken kann man sich grob als Python Code der von anderen Entwicklern einmal geschrieben und in ein Paket verpackt wurde, und den andere Entwickler jetzt beliebig oft wiederverwenden können.