
### Dateien

Bisher wurden alle Daten in unseren Programmen gelöscht, sobald das Programm beendet wurde. (Nur die Konsolenausgabe bleibt im Notebook). 
Um Daten zu persistieren oder einfach Informationen aus einer Datei zu lesen, gibt es in Python eine Built-In Funktion
`open`. 

Diese Funktion liefert eine Referenz auf eure Datei. Ihr könnt eine Datei im Modus `w` für 'write', `a` für 'append',  und `r` für read öffnen.

Es ist dabei wichtig, eine Datei nach Verwendung immer mit `close` zu schließen. Sonst kann es zu Problemen kommen wenn die Datei erneut geöffnet wird, und es werden Ressourcen verschwendet.

Die Methode `write` fügt keinen Zeilenumbruch ein, wie ihr das von `print` gewohnt seid. Ein Zeilenumbruch muss mit der sog. [Escape-Sequenz](https://www.quackit.com/python/reference/python_3_escape_sequences.cfm) `\n` manuell hinzugefügt werden.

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
Dazu sollte euer Python-Skript im *selben* Ordner wie die Textdatei liegen.

### Die Python Standardbibliothek

Viele Dinge muss man in Python-Programmen häufiger tun, z.B. eine Datei herunterladen, einen neuen Ordner anlegen oder eine grafische Oberfläche anzeigen. Für solche Dinge die man nicht jedes mal neu "erfinden" möchte gibt es python - Bibliotheken. Bibliotheken kann man sich grob als Python Code der von anderen Entwicklern einmal geschrieben und in ein Paket verpackt wurde, und den andere Entwickler jetzt beliebig oft wiederverwenden können.


### Die Bibliothek `math`
In dieser Bibliothek findet man alle wichtige mathematische Funktionen. Spätestens wenn man Spiele entwickelt oder einfache Datenanalyse betreiben möchte, braucht man sowas.

Durch den Befehl `import math` können wir in der Syntax `math.<funktion>` auf alle Funktionen zugreifen. Will man sich das `math.` vorneweg sparen, kann man auch `from math import *` schreiben. 

```python
import math

print(math.pi)

from math import *

print(pi)

radius = 20
umfang = radius * 2 * pi
print(umfang)

print(log(1)) # Logarithmus und Exponentialfunktion
print(log(exp(7)))
print(gcd(4, 8)) # Größter gemeinsamer teiler

print(sqrt(2)) # Wurzel
print(sqrt(9))

print(cos(pi)) # cosinus 
print(sin(pi)) # sinus (eigentlich 0, Fehler in der Berechnung)

print(sin(pi/4))
print(sqrt(2)/2)

print(sin(pi/4) == sqrt(2)/2)
print(isclose(sin(pi/4), sqrt(2)/2))
```
### Die Bibliothek `time`

```
import time
 
print ("Sekunden seit 1970 : " + str(time.time()))

#Zeitattribute: 
zeitattribute = time.gmtime()
print(zeitattribute.tm_wday) # Wochentag 1, = dienstag, 2 2= mittwoch 
print(zeitattribute)
# So kann man zum beispiel die Zeit messen
vorher = time.time()
sum = 0
for i in range(1000000):
    sum += -1 * i
    
nachher = time.time()
print(nachher-vorher)


# Mit strptime kann man aus einem String ein Datum machen
birthday = time.strptime("19.08.95", "%d.%m.%y")  
print(birthday.tm_wday)
``` 
### Übung

Schreibt eine Funktion `get_weekday` die ein Datum im üblichen europäischen Format (z.B. "01.02.2013") entgegennimmt, 
und den Wochentag dafür als Zahl zurückgibt.
Wenn noch Zeit ist, erweitert dann die Funktion damit sie den Wochentag als Zeichenkette zurückgibt ("Mittwoch" zum Beispiel)

*Für die Profis:* Schreibt eine Funktion, die euch die Anzahl an Tagen von jetzt bis zu einem gegebenen Datum liefert.

```python3
import time

def get_weekday(date_as_string):
    ...
    return ...
```

### Die Bibliothek `random`

Mit `random` kann man zufällige Zahlen erzeugen. Außerdem gibt es noch einige Funktionen für Listen, die ein zufälliges Element zurückgeben oder die Elemente zufällig neu anordnen.

```python3
import random

print(random.randint(0,8)) # Zufällige Zahl im Bereich 0 bis 8
print(random.random()) # Zufällige Kommazahl im bereich 0 - 1
print(random.random() * 10 + 20) # Zufällige Kommazahl im bereich 20-30

# Welches kleid heute? ;)
print(random.choice(["Das rote", "Das blaue", "Das grüne"]))

sortiert = [1, 2, 3, 4, 5, 6]
random.shuffle(sortiert)
print(sortiert)
```

### Übung

Wir schreiben eine Funktion, die einen Satz als parameter bekommt, und die Reihenfolge der Wörter zufällig verändert.
Der veränderte Satz wird als String zurückgegeben.

Zur Erinnerung: 
- `string.split("trennzeichen")` spaltet einen String in Teile
- `"trennzeichen".join(liste)` fügt eine Liste aus strings wieder zusammen, mit dem Trennzeichen dazwischen.


### Tests schreiben

Tests sind Programme, die programmatisch testen ob die von euch entwickelten Programme die erwarteten Ausgaben liefern. Das hat viele Vorteile:
 - Man ist sich sicher dass das was man programmiert hat, auch tatsächlich funktioniert
 - Wenn man später den Code anpasst, kann man schnell die Tests ausführen um sich zu überzeugen, dass nichts kaputt geht
 - Gut modularisierter und struktrierter code ist einfacher zu testen, also fördert das Schreiben von Tests auch das Schreiben von 'sauberem' code
 
Nehmen wir als Beispiel mal die Funktion "Century from year" aus einem vorherigen Beispiel. Es ist vielleicht nicht sofort aus der Implementierung sichtbar, was diese Funktion denn genau macht. Mit einem Test sollte sich das ändern: Man sieht einige Beispiele für den Funktionsaufruf, und weiss nebenbei auch noch dass diese Aufrufe wirklich so funktionieren. 

```python3
# Implementierung:
def century(year):
    return ((year-1) // 100) +1
    
# Test
import unittest
class CenturyTests(unittest.TestCase):
    
    def test_century(self):
        self.assertEqual(21, century(2018))
        self.assertEqual(0, century(0))
        self.assertEqual(20, century(2000))
        self.assertEqual(21, century(2001))
unittest.main() # Alle tests ausführen
```

Versucht nun mal, die Tests für die Funktion `abbrevName` zu vervollständigen.

```python3
# Implementierung:
def abbrevName(name):
    parts = name.split(" ")
    return parts[0][0].upper() + "." +  parts[1][0].upper()
    
# Test
import unittest
class AbbrevNameTests(unittest.TestCase):
    
    def test_abbrev_name(self):
        # Hier euer code:
        self.assertEqual("...", abbrevName("..."))
```