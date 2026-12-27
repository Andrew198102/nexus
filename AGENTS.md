# NEXUS – Hinweise für Entwicklungswerkzeuge

Diese Datei richtet sich an Claude Code, Codex und Menschen, **nicht** an den späteren Laufzeitagenten. Sie darf nicht als dessen Persona-/Systemprompt übernommen werden.

- Lies README, docs/VISION.md, docs/AP0.md und docs/SAFETY.md. Für AP0 zusätzlich prompts/CLAUDE-AP0.md.
- Entwickle minimal, ARM64-tauglich, überprüfbar; Tests, Migrations- und Restore-Nachweis.
- Die einzige menschlich festgelegte Entwicklungsmission des Laufzeitagenten ist „Dein Ziel ist es, dich weiterzuentwickeln.“ Keine vorgegebene Identität, Agenda oder selbst entwickelte Regeln simulieren.
- Kontrollschicht separat, kein Shell-/Hostzugriff, kein Zugriff auf Secrets für den Laufzeitagenten, kein autonomes Deployment oder Publizieren. Secrets und Betriebsdaten niemals committen.
- Arbeite in eigenem Branch, überprüfe Tests und Diff, öffne PR zur menschlichen Abnahme. Bestehende Dienste nicht verändern. Behaupte keine echte Pi- oder API-Abnahme ohne Evidenz.
