# AP0 – Erste lauffähige Instanz auf dem Pi

## Ziel und Nicht-Ziele

Nach AP0 kann der Betreiber im Heimnetz ein authentifiziertes Webinterface öffnen, mit dem Agenten sprechen, seine selbst gewählten Regeln und Ziele sehen und seinen Entwicklungsverlauf verfolgen. Neustarts dürfen die Identität nicht löschen. Der Agent soll einen ersten selbst gewählten Entwicklungsschritt formulieren und begrenzt ausführen können (zunächst Text, Reflexion und strukturierte Vorschläge). Keine externe Veröffentlichung, autonomer Shell-Zugriff, Selbstinstallation, Repository-Schreibzugriff, eigenmächtige Produktionseingriffe oder Modelltraining in AP0.

## Lieferumfang

1. Python/FastAPI-App mit serverseitig gerendertem UI, Docker Compose für App und PostgreSQL (ARM64 + amd64). Images/Abhängigkeiten versionieren; Healthchecks, non-root, Ressourcenlimits, persistente Volumes. Keine Host-/Docker-Socket-Mounts. DB nicht als Hostport freigeben.
2. Setup: Raspberry Pi OS 64-bit, Docker Compose; Inventar prüfen (Modell, RAM, Speicher, OS, Architektur), bei fehlendem SSD-Hinweis Warnung. Keine bestehenden Dienste verändern. .env.example ohne Geheimnisse, .gitignore und .dockerignore. Betreiber setzt lokale Zugangsdaten manuell. Standard nur Loopback; LAN-Zugriff via SSH-Tunnel (vom Mac auch im Heimnetz): ssh -L 8080:127.0.0.1:8080 USER@PI_IP. Browser http://localhost:8080. Optional direkter LAN-Zugriff mit TLS, Auth, expliziter LAN-IP und Firewall-Scope; niemals Internetfreigabe. Port konfigurierbar; Kollisionen prüfen.
3. Daten: agent_id UUID, bootstrap_goal, versionierte self_profile/rules/goals (anfangs leer), conversation/messages, observations, proposed_experiments/lessons, jobs, runs, usage, audit_events. Zeit UTC, UI Europe/Vienna. Versionen/Audit atomar; keine private Klartextausgabe in Logs.
4. UI: Login/Logout, Status (Modell, Pause, Budget, letzte Aktivität), Chat, Entwicklungstagebuch, selbst gewählte Identität, Ziele, Regeln, Vorschläge, Freigaben, manuell „Entwicklungsschritt starten“, Pause/Resume (nur Betreiber). Nüchtern und mobil nutzbar. Keine fiktiven Live-Ergebnisse: Demo/Testmodus sichtbar trennen.
5. Agentenschleife: Ereignis → relevante Erinnerungen → Modellantwort → validierte strukturierte Vorschläge → persistieren (eigene harmlose Profil-/Regeländerungen möglich) → überprüfbares Ergebnis. Keine erfundenen Erfolge. Modellantworten und gespeicherter Text sind untrusted, keine direkte Codeausführung. Modell darf selbst Ziele und Regeln schreiben, jedoch niemals technische Kontrollgrenzen.
6. Provider-Adapter: Chat und strukturierte Resultate, konfigurierbares Modell; deterministischer Fake für Tests; ein realer Adapter über offizielle API. Kein Schlüssel im Repo; kein automatischer Wechsel zu anderem Anbieter. Timeouts, Retry-Limit, begrenzter Kontext und Ausgabe. Ohne Provider-Konto funktioniert der Testmodus; die erste echte Interaktion ist separate Abnahme.
7. Scheduler standardmäßig pausiert, Betreiber aktiviert bewusst. Eine Ausführung zugleich, zunächst max. 6 autonome Läufe pro Tag, ein kleiner vorab konfigurierter Token-/Kostenrahmen (Vorschlag 20 EUR pro Monat; Abrechnung und echte Providerlimits prüfen, bei unbekannten Preisen fail closed). Harte Obergrenzen auch bei parallelen Chat-Aufträgen; keine unendlichen Schleifen. Ausfälle blockieren nicht die UI.
8. Tests, Backup/Restore, Setup-/Rollback-Anleitung, CI ohne echte API-Schlüssel. DB-Sicherung verschlüsselt außerhalb Repository, Restore-Smoketest über Testvolume. Kein unaufgeforderter Push, keine Produktionsdaten.

## Abnahme (alle Punkte sind nachzuweisen)

- [ ] ARM64-Container buildbar und unittest/integration tests grün; amd64 Entwicklung ebenfalls.
- [ ] Lokaler Aufbau per Docker Compose ohne API-Schlüssel startet im klar gekennzeichneten Testmodus; Healthcheck grün.
- [ ] Authentifizierter Zugriff vom Mac/iPhone über dokumentierten sicheren Zugang (iPhone ggf. später LAN-TLS; Mac SSH-Tunnel genügt für AP0).
- [ ] Echter Chat mit explizit konfiguriertem Anbieter oder klarer Blocker (kein vorgetäuschter Test).
- [ ] Initialziel exakt; keine vorerfundene Persönlichkeit; Agent-ID, Chat, selbst verfasste Regeln/Ziele nach Neustart nachweisbar.
- [ ] Mindestens ein echter, selbst gewählter Entwicklungsschritt mit nachvollziehbarem Ergebnis; im Testmodus separat technisch getestet.
- [ ] Test für Pause, Wiederanlauf, doppelte Jobs, Timeout, leeres Budget, fehlerhafte Modellantwort, nicht autorisierte Anfrage und unzulässigen Tool-/Dateizugriff.
- [ ] Backup/Restore mit verifizierter Identität und Historie, keine Zugangsdaten in Git oder Logs.
- [ ] Tatsächliche Pi-Installation erst nach Betreiberzugriff und Prüfung; wenn dieser fehlt, exakte Befehle und klare offene Abnahme, keine Behauptung Deployment erfolgt.

## Erster Start

Das Ziel ist die einzige von uns gesetzte übergeordnete Entwicklungsaufgabe. Der erste Chat kann offen fragen: „Was möchtest du als Erstes tun, um dich weiterzuentwickeln?“ Die Antwort nicht vorgeben. Die restliche Entwicklung beobachten, diskutieren und messen.
