# Systembeschreibung – Bewässerung im Aussenbereich (A1)

**Dokumentstand der Ausgangslage: 12. Oktober 2026**

## 1. Zweck und Zielsetzung

Dieses Dokument beschreibt das Bewässerungssystem des Aussenbereichs A1 eines Gartencenters. Der Bereich umfasst ungefähr 180 Topfpflanzen, hauptsächlich Stauden und junge Sträucher, die tagsüber im Freien zum Verkauf präsentiert werden.

Das System versorgt die Pflanzen über bodennah angeordnete Mikrosprühdüsen mit Wasser. Ziel ist es, die Pflanzen bis zum Verkauf ausreichend zu versorgen und gleichzeitig unnötigen Wasserverbrauch sowie dauerhaft nasse Töpfe zu vermeiden.

## 2. Geltungsbereich und Abgrenzung

Die Beschreibung gilt ausschliesslich für die Bewässerung des Aussenbereichs A1.

Andere Verkaufsflächen sind nicht Bestandteil dieses Systems und werden getrennt betreut.

Der beschriebene Wasserweg gilt für alle automatischen und manuellen Bewässerungsläufe.

Die Pflanzen stehen im Freien und sind Sonne, Wind und Regen ausgesetzt. Die Töpfe können je nach Standort unterschiedlich schnell austrocknen.

## 3. Systemübersicht

Das Bewässerungssystem besteht aus einem Wasseranschluss, einem elektrisch schaltbaren Ventil, einer Düsengruppe und einem Controller.

### 3.1 Komponenten

| Kennung | Komponente | Funktion |
|---|---|---|
| W1 | Wasseranschluss | Stellt das Wasser für den Aussenbereich A1 bereit. |
| V1 | Elektrisch schaltbares Ventil | Öffnet oder schliesst die Wasserzufuhr zur Düsengruppe D1. |
| D1 | Düsengruppe | Mehrere bodennah angeordnete Mikrosprühdüsen bringen Wasser auf das Substrat in Wurzelnähe aus. |
| C1 | Controller | Steuert V1 anhand eines festen Zeitprogramms oder eines manuellen Bedienbefehls und protokolliert die gesendeten Ventilbefehle. |

### 3.2 Wasser- und Steuerweg

**Wasserweg:**

W1 (Wasseranschluss) → V1 (Ventil) → D1 (Mikrosprühdüsen) → Substrat der Topfpflanzen

**Steuerweg:**

C1 (Controller) → Öffnungs- oder Schliessbefehl → V1 (Ventil)

Die Düsen sind so ausgerichtet, dass sie das Substrat in der Nähe der Wurzeln besprühen. Eine gezielte Benetzung der Blätter ist nicht vorgesehen.

## 4. Betriebsarten und Ablauf

Das System verfügt über einen automatischen und einen manuellen Betrieb.

### 4.1 Automatischer Betrieb

C1 enthält ein festes tägliches Zeitprogramm. Es startet jeden Tag zwei Bewässerungsläufe:

| Geplanter Start | Laufdauer | Vorgesehener Ablauf |
|---|---|---|
| 06:00 Uhr | 10 Minuten | C1 sendet zu Beginn den Öffnungsbefehl und nach zehn Minuten den Schliessbefehl an V1. |
| 18:00 Uhr | 10 Minuten | C1 sendet zu Beginn den Öffnungsbefehl und nach zehn Minuten den Schliessbefehl an V1. |

Die geplanten Startzeiten und Laufdauern sind fest eingestellt. C1 berücksichtigt bei den geplanten Läufen die Regenbeobachtung von M1. Der individuelle Wasserbedarf der Pflanzen wird weiterhin nicht berücksichtigt.

### 4.2 Manueller Betrieb

Eine verantwortliche Person kann über eine Handtaste am Steuergerät einen zusätzlichen Bewässerungslauf starten und beenden.

- Der manuelle Lauf verwendet denselben Wasserweg wie der automatische Lauf.
- Der manuelle Lauf verändert die nächsten programmierten Termine nicht.
- Anlass und Beobachtung zur manuellen Betätigung sollen von der bedienenden Person im papiergebundenen Betriebsjournal festgehalten werden.

Die genaue Dauer eines manuellen Laufs ist in der vorliegenden Beschreibung nicht festgelegt.

## 5. Protokollierung und Beobachtung

### 5.1 Geräteprotokoll

C1 führt automatisch ein Geräteprotokoll. Für jeden an V1 gesendeten Befehl werden folgende Angaben gespeichert:

- Datum
- Uhrzeit
- Betriebsart (automatisch oder manuell)

Das Geräteprotokoll dokumentiert damit die vom Controller gesendeten Schaltbefehle.

Es enthält ausdrücklich keine:

- gemessene Wassermenge
- Rückmeldung über den tatsächlichen Wasseraustritt an den Düsen von D1
- Pflanzen- oder Substratbeobachtungen

Ein protokollierter Öffnungsbefehl belegt deshalb nur, dass C1 den Befehl an V1 gesendet hat. Er beweist nicht, dass an jeder Düse tatsächlich Wasser ausgetreten ist.

### 5.2 Betriebsjournal

Pflanzenbeobachtungen werden handschriftlich im papiergebundenen Betriebsjournal des Gartencenters festgehalten.

Beispiele für mögliche Einträge sind:

- nasse Topfoberflächen
- trockene Erde
- hängende Blätter
- Anlass und Beobachtung bei einer manuellen Bedienung

Die Notizen beruhen auf der Prüfung einzelner Töpfe. Ohne eine weitergehende Untersuchung erlauben sie keine sichere Aussage über den Zustand aller ungefähr 180 Pflanzen im Bereich A1.

### 5.3 Vor-Ort-Kontrolle

Ob an den Düsen tatsächlich Wasser ausgetreten ist, kann das Team nur durch eine Beobachtung vor Ort bestätigen.

Das Verkaufsteam ist regelmässig am frühen Morgen und gegen Abend im Aussenbereich. Eine durchgehende Beobachtung während des Tages ist nicht gewährleistet.

## 6. Umgebungsbedingungen und Einflussgrössen

Die Pflanzen stehen im Freien und sind wechselnden Umgebungsbedingungen ausgesetzt:

- Sonneneinstrahlung
- Wind
- Regen
- unterschiedliche Austrocknungsgeschwindigkeit je nach Standort

Zum Stand der Ausgangslage vom 12. Oktober 2026 verarbeitete C1 keine Wetterdaten, Bodenfeuchtemesswerte oder Lufttemperaturwerte.

Die programmierten Bewässerungszeiten bleiben daher unabhängig davon, ob es geregnet hat oder ob die Töpfe zwischen den Bewässerungsterminen austrocknen.

Seit dem 21. Oktober 2026 berücksichtigt der Controller C1 die Wetterdaten des Wetterdienstes M1 bei den geplanten Bewässerungsläufen.

Wenn in der vergangenen Stunde Regen beobachtet wurde, fällt der geplante Bewässerungslauf aus. Wenn kein Regen beobachtet wurde, findet der normale Lauf von zehn Minuten statt. Die Regenprognose dient nur als zusätzliche Information.

## 7. Systemgrenzen und Einschränkungen

Das bestehende System weist folgende Grenzen auf:

- **Zeitgesteuerte Bewässerung:** Die automatischen Läufe erfolgen zu festen Uhrzeiten und nicht aufgrund eines festgestellten Pflanzenbedarfs.
- **Begrenzte Wetterberücksichtigung:** C1 berücksichtigt die Regenbeobachtung von M1. Regenprognosen führen nicht automatisch zur Absage eines Bewässerungslaufs. Sonne, Wind und Bodenfeuchtigkeit werden weiterhin nicht berücksichtigt.
- **Keine Feuchtemessung:** C1 erhält keine Messwerte zur Boden- oder Substratfeuchte.
- **Keine Temperaturmessung:** Die Lufttemperatur wird vom Controller nicht erfasst.
- **Keine Mengenmessung:** Das System misst nicht, wie viel Wasser während eines Laufs abgegeben wird.
- **Keine Durchfluss- oder Austrittsbestätigung:** C1 erhält keine Rückmeldung darüber, ob Wasser tatsächlich an den Düsen von D1 austritt.
- **Keine individuelle Pflanzensteuerung:** Der Controller kann den Bedarf einzelner Pflanzen nicht erkennen und steuert nicht einzelne Töpfe.
- **Keine Ursachenanalyse:** C1 kann sichtbare Veränderungen an den Pflanzen, beispielsweise hängende Blätter, nicht selbst erkennen oder deren Ursache bestimmen.
- **Begrenzte Beobachtungsabdeckung:** Das Team kann den Bereich nicht während des gesamten Tages durchgehend beobachten. Handschriftliche Notizen beziehen sich auf einzelne geprüfte Töpfe.

## 8. Verantwortlichkeiten und betriebliche Aufgaben

| Rolle | Aufgabe |
|---|---|
| Controller C1 | Führt das feste Zeitprogramm aus, verarbeitet manuelle Bedienbefehle und protokolliert die an V1 gesendeten Befehle. |
| Verantwortliche Person | Kann einen zusätzlichen Lauf über die Handtaste starten und beenden und dokumentiert Anlass sowie Beobachtung im Betriebsjournal. |
| Verkaufsteam | Beobachtet Pflanzen und Substrat bei Anwesenheit vor Ort und hält relevante Feststellungen im Betriebsjournal fest. |

## 9. Zusammenfassung

Die Bewässerung des Aussenbereichs A1 erfolgt über den Wasseranschluss W1, das elektrisch schaltbare Ventil V1 und die bodennah angeordnete Düsengruppe D1. Gesteuert wird das Ventil durch den Controller C1.

C1 führt täglich um 06:00 Uhr und 18:00 Uhr je einen zehnminütigen automatischen Bewässerungslauf aus. Zusätzlich sind manuelle Läufe über eine Handtaste möglich.

Das Geräteprotokoll erfasst die an V1 gesendeten Befehle mit Datum, Uhrzeit und Betriebsart. Die tatsächliche Wasserabgabe und der Zustand der Pflanzen werden dadurch nicht automatisch erfasst. Entsprechende Beobachtungen erfolgen vor Ort und werden im papiergebundenen Betriebsjournal dokumentiert.

Das System ist eine zeitgesteuerte Bewässerung mit ergänzender manueller Bedienung und menschlicher Beobachtung. Seit dem 21. Oktober 2026 berücksichtigt C1 zusätzlich die Regenbeobachtung von M1. Eine pflanzenindividuelle Steuerung und eine bedarfsgerechte Steuerung anhand der Bodenfeuchtigkeit sind weiterhin nicht vorhanden.

## Weiterführende Dokumentation

[Vorfallbericht 01 – Bewässerung nach Regen](berichte/vorfall-01.md)

[ADR-001 – Wetterregel für die Bewässerung](entscheidungen/ADR-001.md)