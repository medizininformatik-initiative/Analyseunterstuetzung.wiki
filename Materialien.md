# Vorarbeiten

Sammlung von diversen Vorarbeiten, die ggf. von Interesse sind.

## FDPG Skriptrepo:

* reduce-csvs: This Script removes datapoints in the CSV output relative to a defining criteria (in this case all datapoints after procedure "Somnography")
* reduce_patients_by_age: This Script removes patients in the CSV output if the age of the patient at for instance at the time of condition recording is under a certain threshold
* validate_consent: outputs a output.csv that contains validation wether the datapoints in the TORCH extracted NDJSON are covered by the consent policies

## FHIR-ETL:

### fhircrackR

* Link: https://github.com/POLAR-fhiR/fhircrackr 
* convenient downloading fhir resources in xml format and converting to R data frames
* Beispiel: 
```
request <- fhir_url(url = "http://fhir.hl7.de:8080/baseDstu3", resource = "Patient")
patient_bundles <- fhir_search(request = request, max_bundles = 2, verbose = 0)

table_description <- fhir_table_description(
    resource = "Patient",
    cols     = c(
        id        = "id",
        use_name    = "name/use",
        given_name  = "name/given",
        family_name = "name/family",
        gender      = "gender",
        birthday    = "birthDate"
    ),
    sep           = " ~ ",
    brackets      = c("<<", ">>"),
    rm_empty_cols = FALSE,
    format        = 'compact',
    keep_attr     = FALSE
)

patients <- fhir_crack(bundles = patient_bundles, design = table_description, verbose = 0)
```

### FHIR Pyrate

* Link: https://github.com/UMEssen/FHIR-PYrate 
* high-level API to query FHIR Servers for bundles of resources and return the structured information as pandas DataFrames
* Beispiel:
```
search = ...
# DataFrame containing FHIR patient IDs
patient_df = ...

# Collect all imaging studies defined within df_reports
dr_bundles = search.trade_rows_for_bundles(
  patient_df,
  resource_type="DiagnosticReport",
  request_params={"_count": "100", "status": "final"},
  df_constraints={"subject": "fhir_patient_id"},
)
```

### Aether Pipeline 

* Link: https://medizininformatik-initiative.github.io/dataportal/data-node/overview.html
* Documentation: https://medizininformatik-initiative.github.io/aether/v0.17.0/

Bildet komplette Data Usage Pipeline ab:
* Daten aus dem FHIR Server herunterladen -> TORCH
* FHIR Ressourcen verflachen -> fhir-flattener
* FHIR Ressourcen pseudonymisierung -> DIMP

#### Torch 
* Link: https://github.com/medizininformatik-initiative/torch 
* take a CRTDL and StructureDefinitions to extract specific resources from a FHIR server.
* Beispiel:
```
./execute-crtdl.sh -f queries/<crtdl_file.json>
```

#### fhir-flattener

* Link: https://github.com/medizininformatik-initiative/fhir-flattener 
* flattens MII FHIR resources according to predefined structure definitions

#### CDS tool chain 

* Link: https://github.com/medizininformatik-initiative/INTERPOLAR 
* Hierbei werden FHIR-Ressourcen vom KDS (Kerndatensatz) FHIR Server / Endpunkt heruntergeladen, in eine Tabellenstruktur überführt ([CDS2DB](https://github.com/medizininformatik-initiative/INTERPOLAR#cds2db)) und in eine Posgres-Datenbank (CDS_HUB) geschrieben. In einen nächsten Schritt werden die Daten geprüft, harmonisiert und können mit Hilfe von Algorithmen weiter verarbeitet werden (DataProcessor). Anschließend werden die Daten über ein Frontend (z.B. Redcap) auf einer Benutzeroberfläche sichtbar gemacht (DB2Frontend, Frontend).
* nutzt fhircrackR für Abfragen auf FHIR Server 
* scheinbar spezifisch für INTERPOLAR Kohorte, Generalisierbarkeit unklar (!)


## MII Analyse Projekte:

Liste unvollständig!

| Projekt | Beschreibung | Features | Kommentar |
|---|---|---|---|
| PEDREF | Laborreferenzwerte für Kinder | - Ausführung: per Skript oder Docker<br>- direkter Zugriff auf FHIR Server, „händisches“ Parsen der Ressourcen<br>- Parallelisierung<br>- Analysen / Datenprozessierung in lokaler DB<br>&nbsp;&nbsp;&nbsp;&nbsp;- Queries über Skripte definiert | super Beispiel, ggf. zu komplex für einfache Projekte? |
| Curate | Pretrained models for performing next-day CRP predictions after the start of antibiotic therapy. | - Ausführung: per Skript oder Docker<br>- Zugriff via FHIR Pyrate |  |
| Skoliose | Analyse-Skripte für die retrospektive Studie zur Diagnose, Behandlung und geschlechtsspezifischen Unterschieden wie auch altersabhängigen Aspekten der Skoliose bei Kindern und Jugendlichen | - Ausführung: per Skript oder Docker<br>- Zugriff via fhircrackR |  |
| We-Storm | verteilte Analyse: Zusammenhang Stroke und Wetter | - Ausführung: per Skript oder Docker<br>- Zugriff via fhircrackR |  |
| Somnolink |  | - Ausführung: via DUP Pipeline<br>- zusätzliches Post-processing durch FDPG Skripte:<br>&nbsp;&nbsp;&nbsp;&nbsp;- `validate_consent_v2.py`<br>&nbsp;&nbsp;&nbsp;&nbsp;- `reduce_csvs.py` | kein spezifisches GitHub Repo |
| COMPACT |  | - Ausführung: via DUP Pipeline<br>- zusätzliches Post-processing durch FDPG Skripte:<br>&nbsp;&nbsp;&nbsp;&nbsp;- `validate_consent_v2.py`<br>&nbsp;&nbsp;&nbsp;&nbsp;- `reduce_patients_by_age.py` | kein spezifisches GitHub Repo |

