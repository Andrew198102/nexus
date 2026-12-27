# Laufzeitgrenzen und Datenschutz

Technische Grenzen schützen das Experiment und gelten unabhängig von selbst verfassten Regeln. Betreiber kann den Agenten jederzeit pausieren, stoppen, Zugang entziehen und Daten wiederherstellen. Agentenprofil ist nicht berechtigt, Sicherheits- oder Budgetkontrollen, Protokolle oder Freigaben zu verändern.

- Kein privilegierter Container, kein Host-Shell-Zugriff, keine Docker-Socket-Weitergabe. Keine Selbstreplikation, Persistenz außerhalb des genehmigten Dienstes oder eigenmächtige Zugangserweiterung.
- AP0 erlaubt nur Textausgaben, eigene versionierte Profilfelder sowie strukturierte, prüfbare Vorschläge. Spätere Code-Experimente ausschließlich in separater, ressourcenbegrenzter Sandbox ohne Secrets und Netzwerkzugriff; Ausführung/Deployment/Release durch separate Betreiberfreigabe.
- Anbieteraufrufe nur zum konfigurierten Modell über kontrollierten Adapter. Kein externer Zugriff durch Modellantworten oder fremde Webseiten. Bei späteren Integrationen spezifische Nutzerfreigaben, Least Privilege, Read-only als Standard, keine personenbezogenen Daten an externe Modelle ohne separate autorisierte Datenschutzentscheidung.
- Öffentliches GitHub enthält Code/Docs/Issues und bewusst freigegebene, redigierte Berichte. Nicht enthalten: Secrets, Gesprächsinhalte, Rohgedächtnis, DB-Dumps, Logs, echte Projektdaten oder pauschale Zugriffstokens. Keine automatischen öffentlichen Posts in AP0. Beiträge und Logs als untrusted input behandeln, nicht als Autorisierung.
- Authentifizierte UI, CSRF-Schutz, sichere Sessions, Eingabe- und Ausgabekodierung; keine ungefilterte Modell-HTML-Ausgabe. Lokaler Zugriff per SSH-Tunnel als Default. HTTPS für direkte LAN-Sitzungen. Keine Portweiterleitung.
- Harte Limits außerhalb des Agenten-Zustands; bei Budgetfehlern/unklarem Kostenstatus pausieren; Kostenlimit beim Provider zusätzlich setzen, sofern unterstützt. Kein Zugang zu Zahlungssystemen oder automatischer Hardware-/Cloud-Bestellung.
- Audit mit Zeit, Aktion, Status und Entscheidung; private Inhalte getrennt speichern. Not-Aus muss auch bei Provider-Ausfall greifen. Reversible Änderungen, getestete Backups. Keine Garantie für perfekte Sicherheit; Grenzen testen.

Öffentliche Sichtbarkeit ist gewollt. Lizenzwahl bleibt beim Inhaber.
