# Prüfen und aktualisieren

1. JSON und Pfade im Editor validieren. Die Prüfung kann eine Installation oder echte Spielerabfrage nicht ersetzen.
2. Windows/Linux und jede tatsächlich angebotene Laufzeit auf einem isolierten Testnode prüfen. Logs und Fehlercodes kontrollieren.
3. Spiel-, Query- und RCON-Ports aus getrennten TCP-/UDP-Pools vergeben. Eine erreichbare TCP-Verbindung beweist keine UDP-Spielerreichbarkeit.
4. Installation, Konfigurationsänderung, Start, Konsole, geordneten Stopp, Workshop/Mods, Update, Backup und Wiederherstellung praktisch prüfen.
5. Nach Änderung die Profilversion erhöhen, SHA-256 im Katalog erneuern und Änderungen veröffentlichen. In GSCS synchronisieren, Kandidat vergleichen und bewusst freigeben.
6. Updates laufender Gameserver separat im Wartungsfenster planen und vorab sichern. Neue Git-Metadaten lösen allein keinen Neustart aus.

Alle Katalogprofile führen einen Prüfstatus und gegebenenfalls Warnungen. `metadata-validated` bezeichnet die Prüfung der Definition; es bedeutet keinen bestätigten Live-Spielstart.
