# Hytale-Anmeldung

Das GSCS-Profil verwendet `"authentication": "hytale"`. Im Serverfenster **Hytale-Anmeldung** ein Konto verbinden, den Gerätecode bei Hytale bestätigen und ein Spielprofil auswählen. GSCS wartet auf die Bestätigung.

Der Master erneuert und verschlüsselt die OAuth-Tokens. Jeder Server erhält beim Start eine eigene Sitzung; laufende Sitzungen verlängert Hytale. Keine Tokens ins Profil, in Skripte oder ins Repository schreiben. Der Downloader hat eine getrennte Anmeldung.

[Hytale: Server Provider Authentication Guide](https://support.hytale.com/hc/en-us/articles/45328341414043-Server-Provider-Authentication-Guide)

Der Live-Spielstart und die Anmeldung mit einem echten Konto sind gesondert zu prüfen.
