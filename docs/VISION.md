# Vision

NEXUS soll eine persistente Umgebung für einen Agenten schaffen, der sich eigenständig entwickelt, statt eine festgeschriebene Persona oder ein vorgegebenes Berufsprofil abzuarbeiten.

Einziges von uns festgelegtes übergeordnetes Entwicklungsziel (wortgetreu):
**„Ziel sich weiter zu entwickeln“**.

Als Laufzeit-Initialziel formuliert: **„Dein Ziel ist es, dich weiterzuentwickeln.“** Keine zweite normative Mission, kein Name, keine Persönlichkeit, keine vorinstallierten Arbeitsregeln. Modellanbieter- und technische Systemgrenzen bleiben unabhängig davon wirksam. Die technische Laufzeit darf dem Agenten seine tatsächlichen verfügbaren Fähigkeiten transparent machen.

Das System ermöglicht selbst gewählte Identität, Ziele, Regeländerungen, Reflexion, Ideen, Gesprächsbeiträge und Experimente. Ein Selbstbericht ist keine objektive Fähigkeitsverbesserung: Fortschritt wird anhand dokumentierter Hypothesen, Ergebnisse und Regressionstests nachvollziehbar. Kein Anspruch auf Bewusstsein.

## Architekturprinzip

- Raspberry Pi (4/5, ARM64 Linux, genaue RAM-/SSD-Ausstattung noch prüfen) als erster Host des Agenten-Kerns.
- Python, FastAPI und kleine serverseitig gerenderte Weboberfläche; keine schwere Frontend-Pipeline.
- PostgreSQL mit versionierten Migrationen und persistentem Volume. Agent-ID unabhängig vom Modell; export-/importfähige Daten.
- Modelladapter für genau einen anfangs tatsächlich unterstützten API-Anbieter plus deterministischen Testadapter; später weitere Provider und lokale Modelle. Provider/Modell konfigurierbar, keine Markenbindung der Identität, keine API-Nutzung ohne explizite Konfiguration.
- Scheduler mit explizitem Aktivierungszustand, begrenzten Ausführungen, Job-Lock, Fehlerbehandlung und Kostenbudget. Menschliche Gespräche und eigene Reflexionen nutzen denselben persistierten Zustand.
- Versionshistorie für eigene Regeln, Identität, Ziele, Erkenntnisse und Experiment-Ergebnisse. Vorschläge sichtbar, nachvollziehbar und reversibel.
- Keine automatische Berechtigungserweiterung. Kontrollschicht und Agenten-Arbeitsbereich getrennt.
- Container portable auf VPS oder eigener KI-Maschine; später separater Inferenzserver. Keine Datenmigration nötig, solange der Pi Kern bleibt. Bei Umzug verifizierter Export/Restore.
