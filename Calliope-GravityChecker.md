Die Codebeispiele im Ordner **Calliope GravityChecker** demonstrieren die Abfrage und Anzeige von Messwerten des Calliope Beschleunigungssensors ([BMX055](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX055-DS000-02.pdf)). Dabei wird das Programm schrittweise solange weiter entwickelt, bis ein Beschleunigungsmessgerät mit einer Auflösung von 0,125g entsteht. Als Anzeige werden sowohl die 5x5 LED-Matrix in Form eines Balkendiagramms, als auch die RGB-LED zur Meßbereichsanzeige verwendet.

### Vorüberlegungen zur Verwendung des Beschleunigungssensors
> Welche Daten liefert der Sensor?

Der Sensor ist standardmäßig auf einen Messbereich von +/-2g eingestellt und liefert Beschleunigungswerte in _mg_. 1g (Erdbeschleunigung) entspricht einem Wert von 1024.

### Repository Inhalt Calliope GravityChecker
Die folgenden Codebeispiele sind im Repository enthalten:
1. `mini-02_GravityChecker-1.hex` - Beschleunigung in X-Achse auf Balkendiagramm darstellen, Skalierung automatisch<br>
![](https://github.com/mistablinky/Calliope/blob/master/Documentation/Calliope%20GravityChecker/mini-02_GravityChecker-1.png)
2. `mini-02_GravityChecker-2.hex` - Änderung der Beschleunigungsmessung auf die Y-Achse (USB-Anschluss und RGB-LED liegen auf dieser Achse, entlang dieser Achse baut sich das Balkendiagramm auf)<br>
![](https://github.com/mistablinky/Calliope/blob/master/Documentation/Calliope%20GravityChecker/mini-02_GravityChecker-2.png)
3. `mini-02_GravityChecker-3.hex` - Messbereich des Balkendiagramms festlegen auf 1g = vier Balken (+Pfeilspitze) -> 1024mg * 1,25 = 1280mg<br>
![](https://github.com/mistablinky/Calliope/blob/master/Documentation/Calliope%20GravityChecker/mini-02_GravityChecker-3.png)
4. Anzeige stabilisieren: Schwellwert für Mindestbeschleunigung einführen (darunter findet keine Anzeige statt) -> z.B. 175mg
5. Anzeige stabilisieren: Nur positive Beschleunigungswerte anzeigen (in Richtung USB-Anschluss)
6. Anzeige eines Minuszeichens bei negativen Beschleunigungswerten