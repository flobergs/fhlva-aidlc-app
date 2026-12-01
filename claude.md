# Arbeitsstand: minikube im Devcontainer

## Aktueller Stand (2026-11-27)

minikube laeuft im Devcontainer: Node `Ready`, alle kube-system-Pods laufen, DNS und Internetzugriff aus Node und Pods funktionieren.

Ursache des SSH-Timeouts beim Start war `firewall_driver = "none"`: Netavark hat dadurch keine Portweiterleitung fuer `127.0.0.1` eingerichtet. `iptables` wird von Netavark 2.x nicht mehr unterstuetzt. `.devcontainer/containers.conf` setzt jetzt `firewall_driver = "nftables"`; das ist verifiziert. Details: [`docs/lab4/setup_problems.md`](docs/lab4/setup_problems.md), Abschnitt 4.

Nach jedem `minikube delete` oder Devcontainer-Rebuild:

1. `minikube delete` (der alte Node verweist sonst auf das verlorene Podman-Netz `minikube`), dann `devcontainer-minikube-start`.
2. DNS-Fix erneut anwenden: `podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8` (Abschnitt 2).

## Naechster Schritt

Lab 4 Schritte 1–9 sind erledigt (2026-12-01): staging und prod laufen `statistics-service:v2`, beide HelmReleases `READY True`. Offen ist Schritt 10 (`docs/lab-4-slow-features.md`, eigenes SLO brechen). Pause und Fortsetzen (Details: [`docs/lab4/setup_insights.md`](docs/lab4/setup_insights.md), Abschnitt „Pause“). Nie `minikube delete` oder „Rebuild Container“, sonst sind Cluster-Zustand und DNS-Fix weg.

- Herunterfahren: `minikube stop`, dann VS Code schliessen. Optional Podman Desktop beenden oder `wsl --shutdown`.
- Fortsetzen: Podman Desktop starten, VS Code oeffnen, „Reopen in Container“ (nicht Rebuild), dann im Devcontainer:

  ```bash
  rm -rf /run/libpod /run/containers/storage /run/containers/networks   # veralteten Laufzeit-Zustand entfernen, harmlos
  devcontainer-minikube-start --memory=6144
  kubectl get nodes                     # Ready
  kubectl get helmreleases -A           # nach 1–3 min beide READY True
  ```

  Pods starten neu (Java-Services ~1–2 min), Flux gleicht von selbst mit Git ab.

Verlauf der Uebung: [`docs/lab4/exercise_insights.md`](docs/lab4/exercise_insights.md), Konzepte: [`docs/lab4/helm_insights.md`](docs/lab4/helm_insights.md).

## Weiterer geplanter Arbeitspunkt: Claude Code

Wir moechten Claude Code in diesem Devcontainer verwenden. Die Repository-Konfiguration unter `.claude/` ist vorhanden. Das offizielle Devcontainer-Feature ist in `devcontainer.json` eingebunden, und Claude Code laeuft im Container (2026-11-27). Persistenz der Anmeldung ueber weitere Rebuilds ist optional und noch nicht konfiguriert.

Details und Schritte: [`docs/lab4/claude_inside_devcontainer_setup.md`](docs/lab4/claude_inside_devcontainer_setup.md).
