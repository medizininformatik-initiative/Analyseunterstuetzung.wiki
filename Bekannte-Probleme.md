Zum Aufbau von realistischen Testdaten & Priorisieren von Skripten, sammeln wir typische Probleme bei der Durchführung der Analysen.

# Sammlung von Heterogintäten und Problemen

* Unterschiedliche Fallebenen werden referenziert (z.B. MedikationAdm, MedikationStatement) -> siehe DUP Curate, InterPolar
* Encounter Timestamps Aufnahme/Entlass vorhanden, aber Status 'in progress'
* Encounter haben nur start, kein end, sind aber trotzdem finished
* Consentfilter Thematik -> Skript in Code Repo FDPG (verteilt & zentral) -> 1.Version: https://github.com/medizininformatik-initiative/Skriptlibrary-FDPG/tree/main/refine_consent_cohort
* Performance kann problematisch sein -> größer Testdatenmenge generieren
* Teilweise Sonderzeichen (z.B. ',') in Display oder Freitextfeldern oder auch z.B. Leerzeichen in Diagnose Code Feld (DIMP Tool bricht ab)
* 

# Priorisierung für die Umsetzung im AP
