# 0.30.3 – Foundry 14.371 und D&D5e 6.1.2

Nutzer bestätigt am 28.11.2026 funktionierende Anwendung. Manifest und interne Freigaben gezielt auf 14.371/6.1.2 erweitert. Warnungen für unbekannte Folgeversionen bleiben erhalten. Keine Exportformat-, Datenbank- oder Transportänderungen; Testprogramm bleibt 0.29.0. DDB Importer zuletzt 7.6.3 gemeldet.

## Prüfung
- Foundry: https://foundryvtt.com/releases/14.371 – neue Einschränkungen für Dokumenterstellung, Setting-Neuzuordnung und fremde Script-Makros betreffen keine vom Exporter verwendeten Schreiboperationen. Der Exporter liest Dokumente; keine neuen Erstellungs-/Makroaufrufe nötig.
- System: https://github.com/foundryvtt/dnd5e/compare/release-6.1.1...release-6.1.2 – alle 35 geänderten Dateien erfasst, Änderungen unter module/ geprüft. Async-Änderung an _finalizeMessageConfig betrifft keine Exporteraufrufe. Forward-Aktivitäten behalten nun eigene Aktivierungskosten; Exporter liest vorbereitete activation-Werte. AC-Änderungen betreffen Attributionen, Export liest fertigen RK-Wert. Spell-prepared erhält ein Label ohne Typänderung. HP-Advancement, Containerbewegungen und Compendium-Erstellung werden nicht ausgeführt. Keine erforderliche Anpassung der verwendeten Datenfelder festgestellt.
- Grundlage: offizieller Quellvergleich, Core-Release-Notes, synthetische Regressionstests und gemeldeter Nutzer-Praxistest. Keine pauschale Abnahme jedes Inhalts/Sonderfalls.

Nach Modulupdate Welt neu laden; Versionshinweis und gewohnte Exporte prüfen.
