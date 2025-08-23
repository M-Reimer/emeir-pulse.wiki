[This page in English](Home)

![Photo of the mounted sensor](images/digital_meter.jpg)

Moderne digitale Stromzähler haben normalerweise eine LED die den Energieverbrauch darstellt. Normalerweise ist die Anzahl von Impulsen in der Nähe dieser LED vermerkt. Zum Beispiel "1000 Pulse / kWh". Sollte die LED scheinbar keine Pulse ausgeben, dann ist es möglich, dass diese unsichtbares infrarotes Licht abgibt. Mit einem Arduino ist es möglich diese Impulse auszuwerten.

## Arduino Lichtimpuls-Sensor

![Circuit diagram](images/pulsesensor.png)

Die Lichtimpulse werden mit einem Fototransistor erfasst. In meinem Fall der SFH309FA, welcher ausschließlich Infrarotlicht erfasst. Ich habe dieses Bauteil gewählt, weil mein Stromzähler seine Impulse mit Infrarotlicht abgibt. Für einen Stromzähler, der die Lichtpulse mit sichtbarem Licht abgibt (zum Beispiel Rot) muss ein entsprechender Fototransistor genutzt werden, der auch für sichtbares Licht empfindlich ist.Der 2k2 Ohm Widerstand wandelt den Strom durch den Fototransistor um in eine Spannung die am analogen Pin A7 erfasst werden kann.

Die LED und der 560 Ohm Widerstand werden für eine sichtbare Rückmeldung verwendet um zu erkennen ob die Kalibrierung korrekt ist und Impulse erkannt werden. Diese Anzeige-LED "spiegelt" Impulse die tatsächlich verarbeitet werden. Das bedeutet, dass "übersprungene" Impulse (Konfigurations-Konstante "pulsesToSkip" im Quellcode) hier nicht dargestellt werden.

Pin D2 wurde im Original Projekt genutzt um einen Infrarot-LED anzusteuern. Mein Fork braucht diesen Pin nicht. Um rückwärtskompatibel zum Original Projekt zu bleiben sollte dieser aber nicht für etwas anderes genutzt werden.

## Software

Die Software ist vorkonfiguriert für einen 5000 Impulse pro kWh Stromzähler um diese mit 100 Pulsen pro kWh zu senden. Um dies zu verändern kann die Variable "pulsesToSkip" am Anfang des Arduino-Sketches angepasst werden.

Sobald die Software auf den Arduino geflasht ist, ist der Start-Zustand immer der "Trigger-Mode" welcher erkannte Impulse (abzüglich übersprungener Impulse) sendet. Wenn "C" mit dem Arduino Serial Monitor gesendet wird können folgende Befehle eingegeben werden:

* __D__ - Raw Data Modus: Rohe Messwerte ausgeben
* __T__ - Trigger Mode. Gibt Trigger-Werte aus (0/1)
* __S__ _low_ _high_ - Setzen der Triggerpegel (z.B. 85 90)
* __C__ - Datenerfassung abbrechen und in Befehls-Modus wechseln

Im Modus "D" werden rohe Werte ausgegeben. Das wird hauptsächlich für die Kalibrierung verwendet. "T" schaltet zurück in den "Trigger Mode" (Standard). "S" gefolgt von den gewünschten Triggerpegeln speichert diese ins EEPROM.

## Kalibrierung

Wenn der Stromzähler eine hohe Impulsrate hat, wie 5000 Impulse pro kWh in meinem Fall, dann kann es nötig sein, dass die serielle Baud-Rate erhöht werden muss damit keine Information im "Raw Data Mode" verloren geht. Eine alternative "Serial.begin"-Zeile ist im Quellcode vorbereitet.

Den Sensor an seiner Position anbringen und mit der Arduino-Schaltung verbinden. Nun den Arduino mit einem PC verbinden und den Arduino Serial Monitor öffnen. Zunächst ein "C" senden um in den Befehlsmodus zu wechseln. Dann ein "D" senden um rohe Daten zu erhalten. Wenn "Auto Scroll" deaktiviert wird können die Werte mit Copy&Paste in eine Tabellenkalkulation wie LibreOffice Calc übernommen werden um ein Diagramm daraus zu erstellen.

![Trigger levels diagram](images/triggerlevels.png)

Wenn der Stromzähler läuft sollten deutlich sichtbare Pulse im Diagramm erkennbar sein. Nun einen oberen und unteren Triggerpegel, mit etwas Sicherheitsreserve, festlegen. In meinem Fall habe ich mich für 200 als unteren und 550 als oberen Pegel entschieden. Um diesen Wert festzulegen wird zunächst der "Raw Data Mode" durch Senden von "C" abgebrochen und dann der Befehl "S 200 550" gesendet (Zahlen durch die ermittelten Zahlen ersetzen) um die Werte ins EEPROM zu speichern.

## Mit den Trigger-Ereignissen arbeiten

Nach korrekter Kalibrierung des Sensors wird am seriellen Ausgang eine "0" für eine steigende Flanke in der LED-Helligkeit ausgegebe und eine "1" für eine fallende Flanke. Beispiel-Software Auswertung dieser Ereignisse ist in diesem Repository bereitgestellt (geschrieben von Martin Kompf).

