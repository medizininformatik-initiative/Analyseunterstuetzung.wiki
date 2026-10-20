Annahme: data discovery auf flattened Ressourcen von aether Pipeline

Beispiel für DUP-Pipeline: https://github.com/juliangruendner/dup-pipeline-example-analysis

Beispiel-csv-Dateien: https://github.com/medizininformatik-initiative/fdpg-analysis-kit/tree/main/test-data 

TODOs:
* flattened Output verstehen:
  * Logik für Generierung der Feldnamen https://github.com/medizininformatik-initiative/fhir-ontology-generator/blob/406-generate-fhir-flattening-viewdefintion-lookup-file/flattening/README.md
  * eine Zeile = ?
    * `Cardinality handling, when flattening, can be done through the use of forEach keyword from the ViewDefinition syntax, which creates a new row (Explodes downwards) for each occurrence / instance of the element, specified by a given path.` -> mehrfache Codings hinterlegt, beispielsweise bei Laborwerten: lokaler Code + LOINC Code -> 2 Zeilen (redundante Infos)
  * mehrere Profile = mehrere .csv Dateien? Join über welche IDs?
* ggf. post-processing:
  * redundante Infos/Zeilen entfernen (z.B. doppelte Laborresourcen)
  * Join versch. Tabellen
* data quality Skripte implementieren:
  * missingness 
  * duplicate patients / encounters
  * impossible values (e.g. dates in future)
  * inconsistent units
  * constant columns
  * outliers
* generische Lösung? Oder Beispielumsetzungen für 2-3 Anwendungsfälle?


output:
* cohort summary table: demographic table (overall + each outcome separately)
* missingness report: NaNs per feature
* time coverage: how much data exists over time (row counts, unique patients/encounters, missingness/feature availability, ggf. outcome/target variable) 
* data quality report: impossible values, inconsistent units, outliers, invalid dates
* for predictions (ML/stat. analysis): target prevalence overall + by certain groups (depending on research question)
* 


