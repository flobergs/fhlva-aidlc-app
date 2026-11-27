# Arbeitsstand: minikube im Devcontainer

## Aktueller Stand (2026-11-27)

minikube laeuft im Devcontainer: Node `Ready`, alle kube-system-Pods laufen, DNS und Internetzugriff aus Node und Pods funktionieren.

Ursache des SSH-Timeouts beim Start war `firewall_driver = "none"`: Netavark hat dadurch keine Portweiterleitung fuer `127.0.0.1` eingerichtet. `iptables` wird von Netavark 2.x nicht mehr unterstuetzt. `.devcontainer/containers.conf` setzt jetzt `firewall_driver = "nftables"`; das ist verifiziert. Details: [`docs/lab4/setup_problems.md`](docs/lab4/setup_problems.md), Abschnitt 4.

Nach jedem `minikube delete` oder Devcontainer-Rebuild:

1. `minikube delete` (der alte Node verweist sonst auf das verlorene Podman-Netz `minikube`), dann `devcontainer-minikube-start`.
2. DNS-Fix erneut anwenden: `podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8` (Abschnitt 2).

## Naechster Schritt

Lab 4 Schritte 1–4 laufen (Variante A, 6 GiB): minikube neu aufgesetzt, DNS-Fix und Ingress aktiv, `setup-gitops.sh` gestartet. Ziel: `kubectl get helmreleases -A` zeigt ueberall `READY True`. Danach im Lab ab Schritt 5. Stand, Erkenntnisse und offene Punkte: [`docs/lab4/setup_problems.md`](docs/lab4/setup_problems.md), Abschnitt 5.

## Weiterer geplanter Arbeitspunkt: Claude Code

Wir moechten Claude Code in diesem Devcontainer verwenden. Die Repository-Konfiguration unter `.claude/` ist vorhanden. Das offizielle Devcontainer-Feature ist in `devcontainer.json` eingebunden, und Claude Code laeuft im Container (2026-11-27). Persistenz der Anmeldung ueber weitere Rebuilds ist optional und noch nicht konfiguriert.

Details und Schritte: [`docs/lab4/claude_inside_devcontainer_setup.md`](docs/lab4/claude_inside_devcontainer_setup.md).
