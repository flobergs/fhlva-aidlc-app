# Claude Code im Devcontainer

## Aktueller Stand

Der Devcontainer installiert Claude Code derzeit nicht: In [`.devcontainer/devcontainer.json`](../../.devcontainer/devcontainer.json) ist weder die Claude-Code-Erweiterung noch ein Devcontainer-Feature eingetragen, und das [Dockerfile](../../.devcontainer/Dockerfile) installiert keine Claude-Code-CLI. Projektspezifische Claude-Konfiguration ist bereits in [`.claude/`](../../.claude) vorhanden (Skills, Befehle und Plugin-Einstellungen).

## Empfohlener Weg: Devcontainer-Feature

Das offizielle Feature installiert die CLI im Container und bindet die VS-Code-Erweiterung ein. In `.devcontainer/devcontainer.json` den folgenden Eintrag auf oberster Ebene neben `build` und `customizations` ergänzen:

```json
"features": {
  "ghcr.io/anthropics/devcontainer-features/claude-code:1.0": {}
},
```

Danach in VS Code **Dev Containers: Rebuild Container** ausfuehren. Im neu gebauten Container pruefen und starten:

```bash
claude --version
claude
```

Beim ersten Start der CLI oder Erweiterung anmelden. Anthropic-Konto mit Claude-Abonnement oder Claude Console werden unterstuetzt. Die Anmeldung erfolgt ueber den von Claude Code angezeigten Browser-Flow.

Da fuer minikube ohnehin ein Devcontainer-Rebuild geplant ist, kann die Claude-Code-Installation bei diesem Rebuild mit aufgenommen werden.

## Alternative: nur die VS-Code-Erweiterung

In VS Code die Extensions-Ansicht (`Ctrl+Shift+X`) oeffnen, **Claude Code** von Anthropic suchen und **Install in Dev Container** waehlen. Danach das Claude-Code-Panel oeffnen und anmelden. Die Erweiterung bringt eine eigene CLI fuer das Panel mit; um `claude` direkt im integrierten Terminal aufzurufen, muss die eigenstaendige CLI ebenfalls im Container installiert sein.

## Anmeldung ueber Rebuilds behalten (optional)

Ohne zusaetzliche Konfiguration kann der Anmeldestatus bei einem Rebuild verloren gehen. Claude Code speichert Einstellungen und Authentifizierung unter `/root/.claude`; weitere globale Kontoinformationen liegen standardmaessig in `/root/.claude.json`. Um diese Daten in einem Container-Volume zu behalten, Mount und Umgebungsvariable in die bestehenden `mounts` bzw. `containerEnv` integrieren:

```json
"mounts": [
  "source=${devcontainerId}-claude-config,target=/root/.claude,type=volume"
],
"containerEnv": {
  "CLAUDE_CONFIG_DIR": "/root/.claude"
}
```

Das Volume enthaelt vertrauliche Anmeldedaten. Es sollte nur fuer einen vertrauenswuerdigen Workspace verwendet werden.

## Sicherheit und Projektanweisungen

Dieser Devcontainer laeuft privilegiert als root, und der Workspace kann `.env`, private Schluessel und weitere Secrets enthalten. Claude Code kann Dateien lesen, auf die der Container Zugriff hat. Nur mit vertrauenswuerdigem Repository verwenden und `--dangerously-skip-permissions` nicht aktivieren.

Claude Code laedt Projektanweisungen automatisch aus einer Datei `CLAUDE.md` im Projekt-Root. Der vorhandene Arbeitsstand [`claude.md`](../../claude.md) ist kleingeschrieben und wird unter Linux moeglicherweise nicht automatisch geladen; bei Bedarf in `CLAUDE.md` umbenennen.

## Offizielle Dokumentation

- [Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)
- [Claude Code in Devcontainern](https://code.claude.com/docs/en/devcontainer)
