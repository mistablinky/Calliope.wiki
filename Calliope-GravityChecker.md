Die Codebeispiele im Ordner **Calliope GravityChecker** demonstrieren die Abfrage und Anzeige von Messwerten des Calliope Beschleunigungssensors ([BMX055](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX055-DS000-02.pdf)). Dabei wird das Programm schrittweise solange weiter entwickelt, bis ein Beschleunigungsmessgerät mit einer Auflösung von 0,125g entsteht. Als Anzeige werden sowohl die 5x5 LED-Matrix in Form eines Balkendiagramms, als auch die RGB-LED zur Meßbereichsanzeige verwendet.

### Vorüberlegungen zur Verwendung des Beschleunigungssensors
> Welche Daten liefert der Sensor?

Der Messbereich des Sensors ist standardmäßig auf +/-2g voreingestellt und kann bis auf einen Messbereich von +/-8g erhöht werden.<br>
![](https://github.com/mistablinky/Calliope/blob/master/Documentation/Calliope%20GravityChecker/acc-messbereich.png)

### Repository Inhalt Calliope GravityChecker
Die folgenden Codebeispiele sind im Repository enthalten:
1. `mini-02_GravityChecker-1.hex` - Beschleunigung in X-Achse auf Balkendiagramm darstellen, Skalierung und Sensorempfindlichkeit automatisch<br>
![](https://github.com/mistablinky/Calliope/blob/master/Documentation/Calliope%20GravityChecker/mini-02_GravityChecker-1.png)
2. `mini-02_GravityChecker-2.hex` - Änderung der Beschleunigungsmessung auf die Y-Achse (USB-Anschluss und RGB-LED liegen auf dieser Achse, entlang dieser Achse baut sich das Balkendiagramm auf)
3. `mini-02_GravityChecker-3.hex` - Skalierung des Balkendiagramms folgendermaßen festlegen:<br>
0g ohne Anzeige<br>
ab 0,25g ein Balken<br>
ab 0,5g zwei Balken<br>
ab 0,75g drei Balken<br>
ab 1g vier Balken (+Pfeilspitze)