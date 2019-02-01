### Lösungen zu den letzten Aufgaben
(Alle Lösungen sind nur Beispiele, es gibt viele Wege die zur Lösung führen)

1. Sternenpyramide 
```python
i = 0
while i < 10:
    i += 1
    print("*" * i)
while i > 0:
    i -= 1
    print("*" * i)
```
oder
```bash
for i in range(1, 10):
    print("*" * i)
for i in range(10, 0, -1):
    print("*" * i)
```
2. Zahlenmuster
z.B.
```python
for i in range(1, 10):
    print(str(i) * i)
```
3. Gold finden
```python
sieves = ["stone", "stone", "gold", "stone", "stone", "stone"]

found = False
for sieve in sieves:
    if sieve == "gold":
        found = True

if found:
    print("Gold gefunden")
else:
    print("Kein Gold gefunden")
```
oder noch einfacher (Den Trick habe ich euch noch nicht verraten):
```python
if "gold" in sieves:
    print("Gold gefunden")
else:
    print("Kein Gold gefunden")
```

### Sortieren
Eine Liste alphabetisch oder numerisch zu sortieren kann häufiger mal nützlich sein.
Das kann python bereits:
```python
zahlen = [1, 5, 7, 4, 10, 26, 2, 42]
zahlen.sort()
print(zahlen)
```
Es gibt auch eine builtin-Funktion, die das Ergebnis direkt zurückgibt:
```python
zahlen = [1, 5, 7, 4, 10, 26, 2, 42]
print(sorted(zahlen))
``` 
### Negative Indexe
Wenn man sich für ein Element am Ende einer Liste interessiert (z.B. das vorletzte), kann man dies mit einem negativen Index holen:
```python
#        -8 -7 -6 -5  -4  -3            -2             -1    
zahlen = [1, 5, 7, 4, 10, 26, "interessantes element", 42]
print(zahlen[-2])
```
### Übung
Versucht nun sortieren und negative Indexe zu kombinieren, um die zwei größten Zahlen aus einer Liste herauszufinden.

### Slicing

Wie im letzten Kurs schon kurz angerissen, kann es hilfreich sein nur bestimmte Ausschnitte von Listen zu bearbeiten.

`a[start:end]` Elemente von start bis end-1

`a[start:]`    Elemente ab start 

`a[:end]`      Elemente vom Anfang bis end-1

`a[:]`         Komplette Kopie eines Arrays

`a[start:end:step]` Elemente von start bis end-1 mit Schrittgröße step

```python
zahlen = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

print(zahlen[1:7])
print(zahlen[5:])
print(zahlen[:5])
print(zahlen[1:7:2])
print(zahlen[7:1:-1])
```
### Übung
Ihr schreibt eine Software für einen Supermarkt. In jedem Kassiervorgang kommt die Rechnung für einen Kunden in der folgenden Form: 

`basket = ['cucumber', 12, 'pickles', 4, 'sugar', 8, 'rice', 17]`

D.h. es steht immer Produkt gefolgt von Preis in der Liste.
Berechnet mit einem Python-Programm die Summe der Preise in einer `basket`-Liste. Hinweis: die builtin-funktion `sum` kann da hilfreich sein, sie nimmt eine Liste an Zahlen entgegen und gibt die Summe zurück.

### Funktionen

Funktionen sind wiederverwendbare Codeblöcke mit fest definierten Eingabeparametern und Ausgabewerten. 
Das Schlüsselwort `def` leitet die Funktionsdeklaration ein. Darauf folgt der *Funktionsname* gefolgt von Parametern in geschweifeten Klammern. Parameter sind Platzhalter die erst beim Aufruf einer Funktion durch konkrete Werte ersetzt werden. Eine Funktion kann beliebig viele Parameter (mit Komma getrennt) haben. Im nachfolgenden Codeblock findet die Berechnung der Funktion statt. Wenn es dabei Ergebnisse gibt 
Nachfolgend sind einige Beispiele: 

```python
def greet_user():
    print("Hello World!")

greet_user()
    
def greet_user(username):
    print("Hello " + username + ". Welcome to the Website!")

greet_user("Kurt")

def calculate_prize(prize, versandart):
    if versandart == "premium":
        prize += 5
    else:
        prize += 1
    return prize


gesamtpreis = calculate_prize(prize=12, versandart="premium")
```

Die folgenden Funktionen sind vielleicht etwas überraschend. Warum, was ist der unterschied? 
Und was genau könnte da passieren?

```python
def increment(number):
    number += 1

meine_zahl = 1
increment(meine_zahl)
print(meine_zahl)
```

```python
def increment_list(list_of_nums):
    for i in range(len(list_of_nums)):
        list_of_nums[i] += 1

meine_zahlen_liste = [1, 2, 3, 6, 27, 42, 3]
increment_list(meine_zahlen_liste)
print(meine_zahlen_liste)
```
Dies ist der Unterschied zwischen *Call-By-Reference* und *Call-By-Value*. Im Falle der Zahl wird eine Kopie übergeben, im Falle der Liste aber eine Referenz auf die Liste. 

![Call by Reference/Value](http://www.mathwarehouse.com/programming/images/pass-by-reference-vs-pass-by-value-animation.gif)

Grundsätzlich sollte man darauf achten, in Funktionen mit Kopien zu arbeiten und veränderte Werte per `return` als Rückgabewerte zu liefern. Sonst kann der Umgang mit Referenztypen schnell verwirrend werden.

### Wörterbücher

Wörterbücher (englisch Dictionaries) sind praktische Datenstrukturen. Sie speichern Daten unter einem Schlüssel ab (im Gegensatz zu einem Index bei einer Liste. Wichtig ist dabei, dass die Schlüssel eindeutig sind.

Mit einem Wörterbuch können wir zum Beispiel einen Wetterbericht speichern: Eine Zuordnung von Postleitzahl zu Temperatur zum Beispiel. Oder eine Zuordnung von englischen zu deutschen Wörtern, also buchstäblich ein Wörterbuch.

```python
wetterbericht = {"21337" : 22, "20355": 27, "12345": 17} 
woerterbuch = {"cat": "Katze", "platypus": "Schnabeltier", "rain" : "Regen"}

# Zugriff
print(woerterbuch["cat"])

# Verändern oder einfügen
woerterbuch["cat"] = "Tiger"
print(woerterbuch)

# Löschen 
del woerterbuch["cat"]
```
Wenn ein Schlüssel im Wörterbuch nicht gefunden wird, dann stürzt euer Programm mit einem Fehler ab! Dies kann man durch eine vorherige Prüfung absichern.

```python
if "cat" in woerterbuch:
    print(woerterbuch["cat"])
```

### User - Eingaben

User - Input in einem Programm holt man sich in Python ganz einfach mit der Funktion `input()`. Sie lässt einen Blinkenden Cursor im Konsolenfenster erscheinen, und wenn der User mit Enter seine Eingabe bestätigt, liefert sie die Eingabe als Zeichenkette. Zum Beispiel so:

```python
wort = input()
print(wort)
```

Man kann der Funktion input() selbst eine Zeichenkette übergeben, diese wird dann als Hinweis an den Nutzer angezeigt.

```python 
username = input("Bitte geben Sie Ihren Benutzernamen ein: ")
print("Eingegebener Benutzername: " + username)
```
**Übung 1:** Wir schreiben ein interaktives Wörterbuch. Dazu gibt der Nutzer ein gesuchtes Wort ein. Ist das eingegebene Wort im Wörterbuch vorhanden, wird die Übersetzung ausgegeben. Wenn nicht, wird eine Fehlermeldung ausgegeben. In jedem fall wird der Nutzer erneut nach einer Eingabe gefragt, bis er "quit." eingibt.
Dazu definiert ihr euch zunächst ein beliebiges Wörterbuch, zum Beispiel das von vorhin:

```python
woerterbuch = {"cat": "Katze", "platypus": "Schnabeltier", "rain" : "Regen"}
...
```

Vielleicht ist es hier hilfreich, sich erstmal keine Gedanken über den Abbruch der schleife bei `quit.` zu machen.
Ihr könntet erstmal mit einer Endlosschleife Anfangen: 

```python
while True:
    user_input = input("Bitte gesuchtes wort eingeben")
    ...
```

### Übungen dieser Woche 

*1. Funktion* Schreibt euch eine Funktion `combat` mit den Parametern Gesundheit (`health`) eines Spielers und Schaden (`damage`) den der Spieler nimmt. Als Rückgabewert soll die Differenz zwischen `health` und `damage` zurückgeben. Ist diese Differenz allerdings negativ, soll 0 zurückgegeben werden.

*2. Funktion* Die zweite Funktion soll als Parameter einen Namen als Zeichenkette in dem Format “Vorname Nachname” bekommen. Als Rückgabewert liefert sie die Initialien dieses Namens. So wird aus “Gregor Strobel” “G.S” und “Günter Jauch” “G.J”. Ist der Name kleingeschrieben sollen die Initialien trotzdem groß sein!

*3. Funktion* Die dritte funktion bekommt eine Jahreszahl als Integer und gibt das Jahrhundert zurück. Merke: Das erste Jahrhundert spannt von Jahr 1 - 100, das zweite von 101 - 200 usw. Ein paar Beispiele: 
centuryFromYear(1705)  ergibt 18
centuryFromYear(1900)  ergibt 19
centuryFromYear(1601)  ergibt 17

**Weiterführend** Implementiert ein Number Guessing game.

Definiert euch eine geheime Zahl mit beliebigem Wert. Der User soll jetzt in einer Schleife nach einer Zahl gefragt werden. Hat er richtig geraten, bricht die Schleife ab. Wenn er zu klein oder zu groß rät, bekommt er einen Hinweis und darf erneut raten. Zum Beispiel könnte eine Beispielsitzung mit dem Programm so aussehen:
```
Rate eine Zahl
5
Falsch, zahl zu klein geraten!
Rate eine Zahl
72
Falsch, zu groß geraten
Rate eine Zahl
40
Falsch, zahl zu klein geraten!
Rate eine Zahl
42
Richtig!
```
Übrigends: Mit `break` könnt ihr eine Schleife bedingungslos abbrechen.