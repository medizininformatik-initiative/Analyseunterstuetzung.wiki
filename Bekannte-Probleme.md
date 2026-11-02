Zum Aufbau von realistischen Testdaten & Priorisieren von Skripten, sammeln wir typische Probleme bei der Durchführung der Analysen.

# Sammlung von Heterogintäten und Problemen

* Unterschiedliche Fallebenen werden referenziert (z.B. MedikationAdm, MedikationStatement) -> siehe DUP Curate, InterPolar
* Encounter Timestamps Aufnahme/Entlass vorhanden, aber Status 'in progress'
* Encounter haben nur start, kein end, sind aber trotzdem finished
* Consentfilter Thematik -> Skript in Code Repo FDPG (verteilt & zentral) -> 1.Version: https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/tree/main/refine_consent_cohort
* Flags/Status von Resourcen wird unterschiedlich umgesetzt und teils in Analyseskripten nicht beachtet (z.B. Condition mit Status: entered-in-error; Encounter mit Status cancelled); evtl. perspektivisch über Torch lösbar?