detailliertes Issue: https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/issues/3


Entscheidungen:
* Use Case: **einfachen Standardfall** abbilden: simple Tabelle mit Infos, die die meisten Analysen wollen
* nur die Infos aus `MedicationAdministration.dosage.dose` werden berücksichtigt
  * `MedicationAdministration.dosage.route` wird erstmal ignoriert 
  * `MedicationAdministration.dosage.rate[x]` wird erstmal ignoriert
  * `Quell-Element (Code)` wird mit dem Spaltennamen aus der Ursprungs-csv befüllt, aus dem der Code für Spalte `Medikationscode` genommen wurde 
* Zielformat: siehe https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/issues/3, Goal
  * Spalte `Dosierung (Strukturiert) (nicht Pflicht)`: Aufteilung in `value`, `unit` und `code` (ggf. auch `system`)
  * Spalte zur Unterscheidung: Medikationsgabe (MedicationAdministration), Medikationsplan (MedicationStatement) 
  * MedicationRequest wird erstmal nicht verwendet

Zieltabelle:

| Spalte | Bedeutung |
|---|---|
| quellressource | Id der MedicationAdministration/MedicationStatement ressouce, mit Ressourcentyp-Präfix (z.B. `MedicationAdministration/123487`)|
| fall_id | Id des zugeordneten Einreichtungskontakt-Encounters|
| patient_id | Id des zugehörigen Patienten |
| medication_code | Medicationcode, ATC(DE) > ATC(EN) > PZN, wenn in der Quellressource nicht vorhanden dann in verlinkter Medication nachschauen |
| system_version | system-url und version zu `medication_code`, mit `\|` getrennt, z.B. `http://fhir.de/CodeSystem/ifa/pzn\|2020`|
| dosierung_wert | Wert aus `MedicationAdministration_dosage_dose_value` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_value`|
| dosierung_code | Wert aus `MedicationAdministration_dosage_dose_code` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_code`|
| dosierung_system | Wert aus `MedicationAdministration_dosage_dose_system` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_system`|
| dosierung_freitext | Wert aus `MedicationAdministration_dosage_text` bzw. `MedicationStatement_dosage_text`|
| wirkstoff | ASK codes aus einer verlinkten Medication|
| zeitstempel_start | Das jeweilige `effective_X_Effectivedatetime` bzw. `effective_X_Effectiveperiod_start`|
| zeitstempel_end | Das jeweilige `effective_X_Effectiveperiod_end`|
| quelle_medication_code | Spaltenname der csv, aus der `medication_code` entnommen wurde, entweder aus der Tabelle der Quellressource oder aus der verlinkten Medication-Ressource|

Überlegungen:
* Config:
  * Parameter: welche Profile MedicationAdministration, MedicationStatement oder MedicationRequest relevant; Rest wird ignoriert