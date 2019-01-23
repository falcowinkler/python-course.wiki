Beim Lernen von Programmiersprachen ist es eine weit verbreitete Tradition, 
als Erstes ein Programm zu schreiben, welches einfach nur `hello world` ausgibt. 
Diese Tradition wollen wir natürlich nicht brechen, außer dass wir es auf die Hamburger Art machen.

```python
print("Moin world")
```

Alles hinter einem '#' wird von python ignoriert, so können wir Kommentare schreiben um Nachrichten an unser Zukunfts-Ich zu senden (uns Sachen zu merken 😉)

```python
print("Moin world") # Dieser Funktionsaufruf gibt Text auf der Konsole aus.
```

`print` ist eine Funktion, es wird also ein Maschinenbefehl ausgeführt der irgendwas macht.
Funktionen werden wir später genauer kennen lernen, und wir werden auch eigene Funktionen schreiben.

`print` ist eine sogenannte Built-In Funktion,
d.h. sie ist ein fester Bestandteil der Programmiersprache Python
und ihr könnt jederzeit auf sie zugreifen.
Sie gibt das Funktionsargument auf der Konsole ("Shell" in Thonny) aus.

"Moin world" ist mit Gänsefüßchen abgetrennt.
Das bedeutet, dass "Moin world" Daten in Form einer Zeichenkette sind.
Daten können als Literale (wie in diesem Fall) vorliegen.
Oder sie können aus Funktionsaufrufen erhalten werden (dazu später mehr).
Es gibt auch Daten in Form von anderen _Typen_, zum Beispiel Zahlen. Die Literale dazu sehen dann so aus:
```python
print(1)   # Das ist eine Ganzzahl, ein sog. Integer
print(1.2) # Das ist eine Kommazahl, ein sog. Float
```
***
Variablen sind ein weiterer wichtiger Bestandteil von Python - Programmen.
Sie sind Platzhalter.
Zum Beispiel können sie eine Zeichenkette oder Zahl als Wert enthalten.
Werte von Variablen können sich mit der Zeit ändern.
Sie werden mit der Schreibweise
`platzhaltername = wert` deklariert.
Variablennamen dürfen Buchstaben, Unterstriche und Zahlen enthalten
(vobei das erste Zeichen des Variablennamens keine Zahl sein darf).
```python
gruß = "Moin"
name = "World"

print(gruß)   # Aktueller wert ist 'Moin'
print(name)

gruß = "Hallo" # Wert des Platzhalters wird hier verändert

print(gruß) # Jetzt wird 'Hallo' ausgegeben
print(name)
```
Variablen kann man genau so gut mit numerischen Literalen belegen.
```python
zahl = 42.0
print(zahl)
```
Zahlen können auch von Zeichenketten überschrieben werden
```python
zahl = "Dies ist eine Zeichenkette"
print(zahl)
```
Pro-Tipp: Zeichenketten können auch mit dem einfachen Apostroph abgegrenzt werden.
```python
print('Wieder was gelernt')
```
***
Zahlen und Zeichenketten im Program zu haben ist ja schön und gut,
aber was können wir damit anstellen?
Mit Zahlen können wir z.B. rechnen, in der üblichen Schreibweise.

Hier ist es sehr hilfreich mit dem Debugger von Thonny zu arbeiten.
Mit "Step into" (zweiter Pfeil neben dem Käfer)
könnt ihr euch ganz genau ansehen, wie die einzelnen Befehle ausgewertet werden.
```python
x = 10
y = 20

print(x + y)

z = x + y

print(z + 2)      # Addition
print(2 * 2)      # Multiplikation 
print(5 - 2)      # Differenz
print(12 / 4)     # Division
print(12 // 4)    # Division und Abrunden
print(13 % 5)     # Modulo, mehr dazu im Kurs oder unter
                  # https://www.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/what-is-modular-arithmetic
print(4 ** 4)     # Potenz
print(0.1 + 0.2)  # Was passiert hier? Computer können Kommazahlen nur mit begrenzter
                  # Genauigkeit darstellen. Siehe dazu z.B. http://0.30000000000000004.com

print(10 * (20 + 5)) # Ausdrücke können beliebig geklammert werden
```

Eine gute Übung ist hier den obigen Code Zeile für Zeile durchzugehen und die Ausgabe zu verstehen. 
Spielt auch mal mit den Zahlen herum und schaut, wie sich die Ausgabe verändert!

Zeichenketten unterstützen übrigens auch die Operationen `*` und `+`.

`*` Wiederholt eine Zeichenkette x-mal und `+` verkettet Zeichenketten.
```python
name = "Jürgen"
print("moin " * 5 + name)

name = "Jürgen"
print("moin " + name)
```
Funktioniert das `+` auch mit Zahlen und Zeichenketten?
Probiert das mal aus:
```python
zahl = 42
zeichenkette = "72"
print(zahl + zeichenkette)
```
***
Häufig möchte man, dass sich ein Programm verschieden verhält je nachdem ob eine bestimmte Bedingung wahr ist,
oder nicht. Eine Wahrheitsaussage wird in Python über einen besonderen Datentypen modelliert,
den sogenannten 'Boolean' (benannt nach dem Mathematiker George Boole).
Dieser Datentyp kann nur zwei Werte annehmen: `True` und `False`.

Eine if-Anweisung nimmt einen Wahrheitswert entgegen,
und führt den darauffolgenden eingerückten Code-Block nur aus,
wenn dieser Wert `True` ist. In einer else - Anweisung kann der
Codeblock angegeben werden, der alternativ ausgeführt werden soll.
```python
es_ist_heiss = True

if es_ist_heiss: 
    print("Sonne")
```
```python
es_ist_heiss = True

if es_ist_heiss: 
    print("Sonne")
else:
    print("Schnee")
```
Wahrheitswerte lassen sich auch aus Vorbedingungen berechnen.
Zum Beispiel durch einen Zahlenvergleich.
Angenommen, ihr möchtet in einem Programm eine Sonne anzeigen,
wenn die Temperatur über 20 Grad ist. Ganz einfach:

```python    
temperatur = 40
if temperatur <= 0:
    print ("Schnee")

if temperatur > 0 and temperatur < 20:
    print("Regen")
    
if temperatur >= 20:
    print("Sonne")
```

Es gibt noch weitere Operatoren zum Vergleichen von Zahlen: <, <=, >, >=, != und ==.
Kleiner, kleiner gleich, größer, größer gleich ungleich und gleich.
(Doppelt-gleich weil das einfache = für Variablenzuweisung belegt ist).

Mit der elif Anweisung können wir beliebig viele Bedingungen hintereinander prüfen.
So lässt sich das Temperatur-Beispiel von eben viel einfacher Aufschreiben.
Detaillierte Erklärung dazu im Kurs!

```python
temperatur = 8
if temperatur < 10:
    print("Temperatur ist kleiner als 10")
elif temperatur < 20:
    print("Temperatur ist kleiner als 20")
else:
    print("Temperatur ist größer oder gleich 20")
```

Wir können Bedingungen auch verknüpfen:
```python
if sonne_scheint and is_sunday:
    print("It's an awesome day")
```
Hier ist eine Übersicht dazu:
![Wahrheitstabellen für and / or](https://introcs.cs.princeton.edu/python/appendix_cheatsheet/images/BoolOperators.png)
***
Schleifen sind immer nützlich, wenn ihr Dinge wiederholt tun wollt.
Zum Beispiel wäre es ziemlich nervig eine Codezeile für jeden User zu schreiben, dem ihr eine E-Mail schicken wollt. Mit Schleifen ist sowas aber kein Problem.
while- Schleifen führen einen Codeblock solange eine Bedingung wahr ist aus.
```python
i = 1
while i <= 10: # während i kleiner ist als 10
    i += 1 # erhöht i um 1. Kurzschreibweise für i = i + 1
    print(i)
```

```python
b = 1
while b <= 10:
    print(b)
    b += 2
```
    
Für die obige schleife gibt es eine anschauliche Animation:
[*Klick*](https://goo.gl/images/sdRMLZ)
```python
a = 1
while a < 7:
    if a % 2 == 0:
        print(a, "ist gerade")
    else:
        print(a, "ist ungerade")
    a += 1
``` 
Animation [hier](https://goo.gl/images/bE3Mpq)
Hier ist es wieder nützlich den Debugger zu verwenden, um alles Zeile für Zeile nachzuvollziehen.

