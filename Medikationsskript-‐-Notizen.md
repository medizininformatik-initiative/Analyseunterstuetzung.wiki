Detailliertes Issue: https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/issues/3

Profile: https://www.medizininformatik-initiative.de/Kerndatensatz/KDS_Medikation_2026/MIIIGModulMedikation-TechnischeImplementierung-FHIR-Profile.html


Entscheidungen:
* Use Case: **einfachen Standardfall** abbilden: simple Tabelle mit Infos, die die meisten Analysen wollen
* nur die Infos aus `MedicationAdministration.dosage.dose` werden berücksichtigt
  * `MedicationAdministration.dosage.route` wird erstmal ignoriert 
  * `MedicationAdministration.dosage.rate[x]` wird erstmal ignoriert
* MedicationRequest wird erstmal nicht verwendet
* Mehrere Codes des gleichen Codesystems aus der gleichen Ressource (z.B ATC medication Codes oder ASK ingredient codes) werden in mehrere Zeilen geschrieben, nicht in die gleiche 
* Wir filtern auf MedicationAdministration/Statement Ressourcen mit status `active` oder `completed`
* Bei Medication werfen wir ingredients weg, die `Medication_ingredient_isActive` auf `false` haben, missing und `true` lassen wir drin
* Auswahl der Codesysteme für medication.code und ingredient.code: Es wird jeweils nur ein festes Codesystem verwendet. Welches Codesystem verwendet wird ist konfigurierbar, ATC-DE als default für medication.code, ASK als default für ingredient.code. 
* Wenn kein Encounter verlinkt ist, matchen wir über Zeitpunkt und Pat ID und wenn ein Encounter verlinkt ist, der kein Einrichtungskontakt ist, suchen wir den passenden Einrichtungskontakt raus.


Zieltabelle:

| Spalte | Bedeutung |
|---|---|
| `resource_id` | Id der MedicationAdministration/MedicationStatement ressouce, mit Ressourcentyp-Präfix (z.B. `MedicationAdministration/123487`)|
| `patient_id` | Id des zugehörigen Patienten |
| `encounter_id` | Id des zugeordneten Encounters|
| `medication_code` |Codesystem konfigurierbar, ATC(DE) ist default, wenn in der Quellressource nicht vorhanden dann in verlinkter Medication nachschauen |
| `medication_code_system_version` | system-url und version zu `medication_code`, mit `\|` getrennt, z.B. `http://fhir.de/CodeSystem/ifa/pzn\|2020`|
| `medication_code_source` | Spaltenname der csv, aus der `medication_code` entnommen wurde, entweder aus der Tabelle der Quellressource oder aus der verlinkten Medication-Ressource|
| `dosage_value` | Wert aus `MedicationAdministration_dosage_dose_value` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_value`|
| `dosage_code` | Wert aus `MedicationAdministration_dosage_dose_code` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_code`|
| `dosage_system` | Wert aus `MedicationAdministration_dosage_dose_system` bzw. `MedicationStatement_dosage_doseAndRate_dose_X_Dosequantity_system`|
| `dosage_text` | Wert aus `MedicationAdministration_dosage_text` bzw. `MedicationStatement_dosage_text`|
| `ingredient_code` | Codesystem konfigurierbar, ASK ist default. Wird genommen aus dem ingredient.item einer verlinkten Medication wenn hier wiederung eine Medication referenziert ist, dann dort nachschauen|
| `ingredient_code_system_version` | system-url und version zu `ingredient_code`, mit `\|` getrennt|
| `start_date` | Das jeweilige `effective_X_Effectivedatetime` bzw. `effective_X_Effectiveperiod_start`|
| `end_date` | Das jeweilige `effective_X_Effectiveperiod_end`|


Überlegungen:
* Config:
  * Parameter: 
     * welche Profile MedicationAdministration und/oder MedicationStatement relevant; Rest wird ignoriert
     * Codesystem für medication.code (default ATC-DE) und ingredient.code (default ASK)
  * man könnte auch die Aufschlüsselung der Wirkstoffe optional in der config machen; dann würde man am Ende des Skripts einfach alle mehrfachen Einträge droppen oder gar nicht erst in die Wirkstoff-Logik abspringen.
