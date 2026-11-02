# Eigenes GSCS-Repository

1. Auf GitHub ein Repository mit einem `templates`-Verzeichnis und einer `catalog.json` im Hauptverzeichnis anlegen.
2. Im GSCS-Deployment-Editor eine eigene Definition erstellen und als UTF-8-JSON unter `templates/mein-spiel.json` speichern. Keine Passwörter oder Steam-Login-Daten ins Repository schreiben.
3. Einen SHA-256-Wert über die exakten Dateibytes bilden. Das Profil im Katalog eintragen:

```json
{"schemaVersion":1,"profiles":[{"id":"mein-spiel","name":"Mein Gameserver","path":"templates/mein-spiel.json","sha256":"HIER_DIE_64_HEXZEICHEN"}]}
```

PowerShell: `(Get-FileHash -Algorithm SHA256 -LiteralPath templates/mein-spiel.json).Hash.ToLowerInvariant()`

Linux: `sha256sum templates/mein-spiel.json`

4. Dateien committen und zu GitHub übertragen. Für eine nachvollziehbare Freigabe einen Tag oder einen vollständigen Commit-Hash verwenden.
5. In GSCS unter Deployments > GitHub-Synchronisierung `BENUTZER/REPOSITORY` und Referenz eintragen. Ein öffentliches Repository wird über HTTPS gelesen. Für private Inhalte ist ein separater authentifizierter Transport erforderlich; der öffentliche Katalogimport nimmt keinen GitHub-Token entgegen.
6. Die importierte Definition im Editor prüfen, auf einem getrennten Testnode installieren und erst danach freigeben. Bei einem existierenden Profil wird ein Änderungskandidat angelegt. Eine laufende Instanz wird durch den Import nicht automatisch ersetzt oder neu gestartet.
