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
