---
titel: Spezifikation RMCH · Automatisierung wiederholender Aufgaben
erstellt: 2026-12-14
status: zur Umsetzung im RMCH-Projekt
herkunft: Dezember-Revision 2026, Marketing-Projekt
---

# Spezifikation: Rollierende Termine und Erinnerung für wiederholende Aufgaben

## Ausgangslage

Im RMCH bündeln Dauervorgänge dauerhaft gesteuerte Arbeit ohne Ende, Status und Datum. Die konkrete Arbeit läuft über Aufgaben vom Typ „Wiederholende Aufgabe“ mit rollierendem Termin. Die bisherige Regel in der Nutzerdokumentation lautet: „Wiederholende Aufgaben werden nicht auf Erledigt gesetzt; Termin verschieben, Durchführung in Notizen mit Datum.“

Diese Regel hat sich in der Praxis nicht gehalten. Bei der Dezember-Revision standen die Termine der älteren wiederholenden Aufgaben noch auf dem 02.11.2026 und dem 09.11.2026. Das manuelle Verschieben wird vergessen, und überfällige Termine verlieren ihre Signalwirkung.

Mit der Revision kamen zwei neue Dauervorgänge mit wiederholenden Aufgaben ab 04.01.2027 hinzu. Ab Januar 2027 laufen damit mindestens vier wiederholende Aufgaben parallel.

## Ziel

Sweti setzt eine wiederholende Aufgabe nach der Durchführung auf „Erledigt“. Notion berechnet daraufhin den nächsten Termin, setzt ihn ein und stellt den Status wieder auf „Offen“. Am Fälligkeitstag erhält Sweti eine Notion-Benachrichtigung. Eine E-Mail oder eine Vorab-Erinnerung ist nicht gewünscht.

## Betroffene Datenbank

Aufgaben: collection://3d1e8fa3-3529-8035-9e60-000b9bd0d4aa

Vorhandene Felder, die genutzt werden: Aufgabentyp (Auswahl, Wert „Wiederholende Aufgabe“), Status (Offen, In Arbeit, Warten, Erledigt, Entfällt), Termin (Datum), Notizen, Dauervorgänge (Relation), Verantwortlich (Person, Sweti user://34c001ca-2b82-4013-ae04-fb535619ee84).

## Neue Felder

| Feld | Typ | Zweck |
|---|---|---|
| Rhythmus | Auswahl | Wiederholungsregel der Aufgabe |
| Nächster Termin | Formel | berechnet den Folgetermin aus Termin, Rhythmus und heutigem Datum |
| Zuletzt erledigt | Datum | wird von der Automatisierung auf den Erledigungstag gesetzt |

Werte für „Rhythmus“: „wöchentlich (Montag)“, „monatlich erster Montag“, „monatlich zweiter Montag“, „vierteljährlich erster Montag“. Weitere Werte nur bei Bedarf ergänzen.

## Formel „Nächster Termin“

Grundregel: Der Folgetermin liegt immer nach dem späteren der beiden Daten Termin und heute. Wird eine Aufgabe vorzeitig erledigt, zählt der geplante Termin. Wird sie verspätet erledigt, zählt der Erledigungstag. So entsteht nie ein Folgetermin in der Vergangenheit.

```
lets(
  b, if(prop("Termin") > today(), prop("Termin"), today()),
  r, prop("Rhythmus"),
  m1, dateAdd(dateSubtract(b, date(b) - 1, "days"), 1, "months"),
  m3, dateAdd(dateSubtract(b, date(b) - 1, "days"), 3, "months"),
  mo1, dateAdd(m1, mod(8 - day(m1), 7), "days"),
  mo3, dateAdd(m3, mod(8 - day(m3), 7), "days"),
  ifs(
    r == "wöchentlich (Montag)", dateAdd(b, 8 - day(b), "days"),
    r == "monatlich erster Montag", mo1,
    r == "monatlich zweiter Montag", dateAdd(mo1, 7, "days"),
    r == "vierteljährlich erster Montag", mo3,
    empty()
  )
)
```

Annahmen, die beim Einrichten zu prüfen sind: day() liefert den Wochentag mit 1 für Montag bis 7 für Sonntag, date() den Tag im Monat. Falls Notion day() anders zählt, sind die beiden Ausdrücke mit „8 - day(...)“ anzupassen.

Testfälle (heutiges Datum jeweils vor dem Termin, außer im letzten Fall):

| Rhythmus | Termin | erwarteter nächster Termin |
|---|---|---|
| wöchentlich (Montag) | 04.01.2027 | 11.01.2027 |
| monatlich erster Montag | 04.01.2027 | 01.02.2027 |
| monatlich zweiter Montag | 11.01.2027 | 08.02.2027 |
| vierteljährlich erster Montag | 04.01.2027 | 05.04.2027 |
| wöchentlich (Montag), verspätet erledigt am 14.12.2026 | 09.11.2026 | 21.12.2026 |

## Automatisierung 1: Wiederholung

Auslöser: In der Aufgaben-Datenbank wird „Status“ auf „Erledigt“ gesetzt, mit der Bedingung Aufgabentyp = „Wiederholende Aufgabe“.

Aktionen in dieser Reihenfolge: „Termin“ auf den Wert von „Nächster Termin“ der auslösenden Seite setzen. „Zuletzt erledigt“ auf das Auslösedatum setzen. „Status“ auf „Offen“ setzen.

Prüfpunkt: Die Aktion für „Termin“ muss den Formelwert der auslösenden Seite übernehmen (benutzerdefinierte Formel in der Aktion). Erst danach darf der Status zurückgesetzt werden, damit die Formel noch mit dem alten Termin rechnet.

Aufgaben ohne Rhythmus liefern einen leeren Folgetermin. Für diesen Fall sollte die Automatisierung zusätzlich die Bedingung „Rhythmus ist nicht leer“ erhalten, damit eine Aufgabe nicht ohne Termin auf „Offen“ zurückfällt.

## Automatisierung 2: Erinnerung

Auslöser: täglich um 07:00 Uhr.

Wirkung: Für jede Aufgabe mit Aufgabentyp = „Wiederholende Aufgabe“, Status = „Offen“ und Termin = heute erhält Sweti eine Notion-Benachrichtigung mit Verweis auf die Aufgabe.

Prüfpunkt: Es ist in der Oberfläche zu klären, ob ein zeitgesteuerter Auslöser eine Benachrichtigung je gefilterter Seite verschicken kann. Wenn nicht, ist im RMCH-Projekt eine Ersatzlösung festzulegen. Gewünscht bleibt eine Notion-Benachrichtigung am Fälligkeitstag.

## Voraussetzung

Datenbank-Automatisierungen mit eigenen Auslösern und Aktionen setzen einen kostenpflichtigen Notion-Tarif voraus. Vor der Umsetzung prüfen, ob der Arbeitsbereich das abdeckt.

## Bestehende wiederholende Aufgaben

Nach dem Anlegen der Felder sind alle Aufgaben mit Aufgabentyp = „Wiederholende Aufgabe“ abzufragen, mit Rhythmus zu versehen und auf einen aktuellen Termin zu setzen. Bekannt sind:

| Aufgabe | ID | Rhythmus | Termin neu |
|---|---|---|---|
| Wöchentliches Deploy und Einplanung der Inhalte | 436e8fa3352981ac97adf5f9a40967fa | wöchentlich (Montag) | 04.01.2027 |
| Organisationsanfragen des Monats prüfen | 436e8fa3352981228655f59422faacb2 | monatlich erster Montag | 04.01.2027 |
| Monatliche Marketing-Durchsicht | 3f8e8fa3352981bf80d9fd2a1b9b37a6 | mit Sweti klären | mit Sweti klären |
| Aufgabe im Dauervorgang „Auffindbarkeit pflegen“ | 3f9e8fa33529819999fbe0c783ff83bf | mit Sweti klären | mit Sweti klären |

## Anpassung der Nutzerdokumentation

RMCH-Nutzerdokumentation 3dbe8fa33529809f88a9fc7a7fde08ea, Kapitel 05 „Aufgaben verwalten“ (3dbe8fa33529814fa510d6f25445771c) und Kapitel 06 „Status, Termine und Wiedervorlage“ (3dbe8fa335298147bfdacecf7244fb32).

Die bisherige Regel wird ersetzt durch: „Wiederholende Aufgaben werden nach der Durchführung auf Erledigt gesetzt. Die Automatisierung setzt den nächsten Termin nach dem Rhythmus und stellt den Status auf Offen zurück. Besonderheiten der Durchführung weiterhin in Notizen mit Datum.“ Die Felder Rhythmus, Nächster Termin und Zuletzt erledigt werden in der Feldbeschreibung ergänzt. Auch die Definition des Dauervorgangs ist auf die alte Formulierung „Termin verschieben“ zu prüfen.
