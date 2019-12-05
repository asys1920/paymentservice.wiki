# Payment Service

## Funktionsbeschreibung

Dieser Service ist für die Zahlungsabwicklung zuständig. Bietet dem Nutzer die Möglichkeit offene Rechnungen und Mahnungen über verschiedene Dummyzahlungsmöglichkeiten zu begleichen.

Der Vorgang läuft folgendermaßen ab:
1. Angabe der Rechnungsnummer
2. Auswahl der Zahlungsmöglichkeit
3. Abwicklung der Zahlung 
4. Accountingservice melden, dass Rechnung beglichen wurde

*Weiterführende Gedanken:*
- Zahlung muss idempotent sein
- Wie die Zahlung durchgeführt wird ist egal, da nur ein Dummy implementiert wird

## Schnittstellen

Befindet sich in der Subdomäne *Zahlungsverkehr* und kommuniziert mit der Subdomäne *Business-Logik*.

Rechnungen werden über den Bounded Context "Accounting" gebucht (Push-Prinzip).

**#TODO: Welche Schnittstellen sollen beschrieben werden??**
- zwischen den Services
- zu Nutzergruppen (Kunde, Mitarbeiter, Admin, ...)
- REST Schnittstelle?

## #TODO: Datenmodell