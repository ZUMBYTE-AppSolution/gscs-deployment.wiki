# Profilformat

Das folgende Beispiel prüft bereits bereitgestellte Originaldateien. Es lädt keine fremden oder unbestätigten Binaries. Ein echtes Profil kann SteamCMD über `steamAppId` verwenden oder eigene Install- und Update-Skripte pro Plattform definieren.

```json
{
  "id": "mein-spiel",
  "name": "Mein Gameserver",
  "version": "1.0.0",
  "approved": false,
  "validationStatus": "requires-review",
  "operatingSystems": [
    "windows",
    "linux"
  ],
  "website": "https://example.org/",
  "executables": {
    "windows": "MyServer.exe",
    "linux": "my-server"
  },
  "arguments": [
    "--name",
    "{SERVER_NAME}",
    "--port",
    "{GAME_PORT}"
  ],
  "ports": [
    {
      "role": "game",
      "default": 27015,
      "protocol": "udp",
      "containerPort": 27015
    }
  ],
  "defaults": {
    "SERVER_PASSWORD": "{RANDOM_SECRET}"
  },
  "installScripts": {
    "windows": "if (!(Test-Path -LiteralPath './MyServer.exe')) { throw 'Zuerst die offiziellen Serverdateien bereitstellen.' }",
    "linux": "test -f ./my-server || { printf '%s\\n' 'Zuerst die offiziellen Serverdateien bereitstellen.' >&2; exit 1; }\nchmod +x ./my-server"
  },
  "query": "none",
  "warnings": [
    "Beispiel. Vor Freigabe auf einem getrennten Testnode prüfen."
  ]
}
```

Wichtige Felder:

- `steamAppId`: Dedicated-Server-App-ID für SteamCMD. `steamGameAppId`: Client-Spiel-ID für die automatische Spielgrafik, falls diese von der Server-ID abweicht.
- `website`: offizielle Hersteller-/Spielwebsite als zusätzliche Quelle für das Spielicon.
- `ports`: jede Spiel-, Query- und Administrationsrolle mit TCP, UDP oder `both`. `offsetFromRole` und `offset` bilden zusammenhängende Portgruppen, beispielsweise Query = Game + 1. Die System-Portpools müssen alle Rollen und Protokolle abdecken.
- `executables` und `platformArguments`: tatsächliche Startdateien und gegebenenfalls plattformspezifische Argumentlisten. `workingDirectory` bleibt relativ innerhalb des Serververzeichnisses.
- `defaults`: sichere Standardvariablen. `{RANDOM_SECRET}` wird bei der Instanzerstellung erzeugt. Weitere Platzhalter sind `{SERVER_NAME}`, `{GAME_PORT}` und `{MEMORY}`. Administrations- und Spielpasswörter gehören in Instanzvariablen und nicht in Git.
- `jsonConfigs`, `iniConfigs`, `textConfigs`: gezielte Konfigurationsvorlagen. JSON-Schlüssel können mit Punkten verschachtelt werden. Textvorlagen überschreiben bestehende Dateien nicht.
- `installScripts` / `updateScripts`: eigene PowerShell- bzw. Shell-Skripte. Jeder fehlerhafte Schritt muss einen Fehler/Exitcode liefern. Skripte besitzen die Rechte des ausführenden Nodes; nur vertrauenswürdige Definitionen freigeben.
- `image`: benötigtes, vorhandenes Laufzeitimage für Linux-Docker. Vor produktiver Nutzung einen überprüften Digest statt eines beweglichen Tags festlegen.
- `approved`: lokale Freigabe. Ein GitHub-Import setzt neue/geänderte Definitionen unabhängig vom Repositorywert zur Prüfung zurück.

Hytale hat ein eigenes GSCS-Profil mit dem offiziellen Downloader, Geräteanmeldung, Java 25 und UDP 5520. Das Profil ersetzt weder einen erforderlichen Hytale-Zugang noch die Herstellerbedingungen.
