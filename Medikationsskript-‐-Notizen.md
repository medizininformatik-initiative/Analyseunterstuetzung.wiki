detailliertes Issue: https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/issues/3


Entscheidungen:
* Use Case: **einfachen Standardfall** abbilden: simple Tabelle mit Infos, die die meisten Analysen wollen
* nur die Infos aus `MedicationAdministration.dosage.dose` werden berücksichtigt
  * `MedicationAdministration.dosage.route` wird erstmal ignoriert 
  * `MedicationAdministration.dosage.rate[x]` wird erstmal ignoriert
  * `Quell-Element (Code)` wird mit dem Spaltennamen aus der Ursprungs-csv befüllt, aus dem der Code für Spalte `Medikationscode` genommen wurde 
* Zielformat: siehe https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/issues/3, Goal
  * Spalte `Dosierung (Strukturiert) (nicht Pflicht)`: Aufteilung in `value`, `unit` und `code` (ggf. auch `system`)
  * Spalte zur Unterscheidung: Medikationsgabe (MedicationAdministration), Medikationsplan (MedicationStatement) oder Medikationsanforderung (MedicationRequest)



Überlegungen:
* Config:
  * Parameter: welche Profile MedicationAdministration, MedicationStatement oder MedicationRequest relevant; Rest wird ignoriert