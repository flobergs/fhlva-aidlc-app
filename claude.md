# Arbeitsstand: minikube im Devcontainer

## Aktueller Befund

minikube kann den Node-Container starten, aber nicht per SSH ueber den von Podman veroeffentlichten Loopback-Port erreichen. `sshd` laeuft im Node und lauscht auf Port 22; der direkte Zugriff auf `192.168.49.2:22` funktioniert, waehrend die Weiterleitung auf `127.0.0.1:38479` mit `Connection refused` scheitert. minikube bricht deshalb beim Host-Start nach sechs Minuten ab.

Die aktuelle Einstellung `firewall_driver = "none"` in `.devcontainer/containers.conf` ist eine wahrscheinliche Ursache fuer die fehlende Portweiterleitung. Der `iptables`-Workaround ist fuer diese Kombination noch nicht verifiziert.

## Naechster Schritt

Den Devcontainer neu bauen, damit eine Anpassung des Firewall-Treibers auf `iptables` wirksam wird, und danach minikube erneut starten. Anschliessend pruefen, ob der von `podman port minikube 22/tcp` angezeigte Port vom Devcontainer aus erreichbar ist. Der Rebuild und dieser Verifikationstest stehen noch aus.

## Weiterer geplanter Arbeitspunkt: Claude Code

Wir moechten Claude Code in diesem Devcontainer verwenden. Die Repository-Konfiguration unter `.claude/` ist bereits vorhanden, die Claude-Code-CLI und VS-Code-Erweiterung sind aber noch nicht im Devcontainer eingerichtet. Beim naechsten ohnehin geplanten Rebuild soll das offizielle Devcontainer-Feature fuer Claude Code geprueft und gegebenenfalls eingebunden werden. Danach Installation und Anmeldung im Container testen; Persistenz der Anmeldung ueber weitere Rebuilds ist optional und noch nicht konfiguriert.

Details und Schritte: [`docs/lab4/claude_inside_devcontainer_setup.md`](docs/lab4/claude_inside_devcontainer_setup.md).
