**Folgender Schaltungsvorschlag betrifft das Original-Projekt von Martin Kompf und nicht meine Variante für digitale Stromzähler.**
**Sein Projekt ist hier gehostet: https://github.com/skaringa/emeir**

Für meine Zwecke habe ich seine Schaltung wie folgt um zwei weitere Bauteile (Transistor und Basiswiderstand) ergänzt

[[images/reflsensor.png|alt=Schaltplan]]

Der Haupt-Vorteil dieser Schaltung ist, dass nun sowohl IR-LED als auch der Fototransistor direkt am 5V-Potential verbunden sind. Vom Sensor zur eigentlichen Schaltung werden so nur noch 3 Leitungen benötigt. Als Nebeneffekt ergibt sich, dass der Strom der IR-LED nicht mehr vom Mikrocontroller bereitgestellt werden muss, weil dieser nun vom Transistor übernommen wird.

Ich habe in meinen Aufbauten so den eigentlichen Sensor von der Schaltung abgesetzt und mit einem zweiadrigen, geschirmten, Kabel angeschlossen. Der Schirm wird dabei auf das gemeinsame 5V-Potential gelegt. Der eigentliche Sensor am Stromzähler kann so sehr kompakt ausfallen und die Steuerschaltung habe ich in ein Hutschienen-Gehäuse verbaut.

[[images/analog_meter.jpg|alt=Analoger Stromzähler mit Sensor]]

Der Sensor selbst besteht aus einem Stück Kunststoff in das die zwei 3mm "LED-Gehäuse" eingepasst sind. Die Lötstellen und das Anschlusskabel habe ich danach einfach mit einem Klecks Heißkleber vergossen.

Angebracht ist die kleine Platte mit "Tesa Powerstrips". Diese halten den Sensor stabil und dauerhaft, können bei einem anstehenden Zählerwechsel aber trotzdem schnell und ohne jegliche Rückstände entfernt werden.

Im schmalen Hutschienengehäuse (1TE) befindet sich der Arduino. Im Hutschienengehäuse daneben ein Rasperry Pi, der die erfassten Pulse verarbeitet.
