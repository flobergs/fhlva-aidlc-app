# Arbeitsstand: minikube im Devcontainer

## Aktueller Stand (2026-11-27)

minikube laeuft im Devcontainer: Node `Ready`, alle kube-system-Pods laufen, DNS und Internetzugriff aus Node und Pods funktionieren.

Ursache des SSH-Timeouts beim Start war `firewall_driver = "none"`: Netavark hat dadurch keine Portweiterleitung fuer `127.0.0.1` eingerichtet. `iptables` wird von Netavark 2.x nicht mehr unterstuetzt. `.devcontainer/containers.conf` setzt jetzt `firewall_driver = "nftables"`; das ist verifiziert. Details: [`docs/lab4/setup_problems.md`](docs/lab4/setup_problems.md), Abschnitt 4.

Nach jedem `minikube delete` oder Devcontainer-Rebuild:

1. `minikube delete` (der alte Node verweist sonst auf das verlorene Podman-Netz `minikube`), dann `devcontainer-minikube-start`.
2. DNS-Fix erneut anwenden: `podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8` (Abschnitt 2).

## Naechster Schritt

Lab 4 Schritte 1–10 inkl. 10.6 sind erledigt (2026-12-07): prod (Rev. 17) laeuft `health-notification-service:v5` mit `FEATURE_LIVE_WARNINGS` aus, staging (Rev. 13) `v6` mit Flag an und Cache 30 s (`LIVE_WARNINGS_CACHE_SECONDS`); `statistics-service:v2`; beide HelmReleases `READY True`. SLO `notifications_list` p95 < 30 ms (`load/slo.json`). Offen: A3 (Abgabeformat); optional `v6` nach prod. Pause und Fortsetzen (Details: [`docs/lab4/setup_insights.md`](docs/lab4/setup_insights.md), Abschnitt „Pause“). Nie `minikube delete` oder „Rebuild Container“, sonst sind Cluster-Zustand und DNS-Fix weg.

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

## Offene Punkte Lab 4 (Stand 2026-12-01)

**Hinweis an Claude:** Zu Beginn der naechsten Lab-4-Sitzung den Nutzer aktiv auf die noch offenen Punkte (A3) hinweisen. Vor jedem weiteren Release Gate-Logs sichern: der Gate-Pod wird bei jedem Lauf ersetzt (`before-hook-creation`). Erledigte Punkte hier abhaken.

Rahmen: Jedes Teammitglied hat einen **eigenen Fork** mit eigenem Cluster. Pushes auf `flobergs/fhlva-aidlc-app` betreffen nur diesen Cluster, Abstimmung ueber Pushes ist nicht noetig. Gruppen-Service: `health-notification-service`, Flag `FEATURE_LIVE_WARNINGS` (Code schon im Fork, kein `git pull` noetig). Die Feature-Wirkung (~8 → ~31 ms auf `notifications_list`) liegt weit unter dem SLO p95 < 500 ms in `load/slo.json`: Der Gate bleibt gruen, Teil 10.4 (Gate verschaerfen) ist der Kern.

### A. Luecken Schritte 1–9

- [x] **A1 Gate-Logs sichern** (erledigt 2026-12-07): `docs/lab4/gate-step6-staging-v2.log` und `docs/lab4/gate-step8-prod-v3.log`, verlinkt in `docs/lab4/exercise_insights.md` (Schritt 6 und 8). Baseline `notifications_list` p95 = 4,64 ms (staging, Schritt 6).
- [x] **A2 Rueckmeldung Schritte 1–4** an die Lehrveranstaltung (erledigt, bestaetigt 2026-12-07).
- [ ] **A3 Abgabeformat klaeren:** Fuer Lab 4 liegt kein `Lab_4-SRE3.pdf` in `docs/` (Lab 1–3 haben eines). Falls es eine Lab-4-Aufgabe in Moodle/PDF gibt, deren Vorgaben gegen `docs/lab4/` pruefen. Inhaltlich sind Schritte 1–9 durch `setup_*.md`, `exercise_insights.md` und `helm_insights.md` abgedeckt. Schritt 5 (Umsehen) ist nur als erledigt vermerkt.

### B. Schritt 10: eigenes SLO brechen (`docs/lab-4-slow-features.md`) — erledigt 2026-12-07 (10.1–10.5 + Doku; Verlauf und Zusammenfassung in `docs/lab4/exercise_insights.md`). 10.6 (Cache, `v6`) erledigt 2026-12-07, nur staging

| Teil | Inhalt | Zeit |
|---|---|---|
| Vorbereitung | Cluster starten (siehe oben), A1 | 10 min |
| 10.1 | `./scripts/build-images.sh v4 health-notification-service`, staging `image.tag: v4`, Gate gruen; Baseline p95 `notifications_list` aus dem Gate-Log notieren | 10 min |
| 10.2 | **Vorhersage aufschreiben (Team)**, Flag in staging `env: FEATURE_LIVE_WARNINGS: "true"`, Gate-Log je Schritt lesen | 10 min |
| 10.3 | prod: `test.enable: true`, Canary `v4` mit Flag in `canary.env`; k6-Job `load/k8s/job.yaml` (2 min), p50 vs. p95 vergleichen | 15 min |
| 10.4 | SLO in `load/slo.json` verschaerfen (z. B. p95 20–25 ms, je nach Baseline), dann Flag `"false"` committen und `"true"` committen (SLO-Aenderung allein loest keinen Gate aus) → erwartet Rollback, `Stalled`; zurueck per Revert wie Schritt 9 | 20 min |
| 10.5 | **Entscheidung mit Begruendung (Team):** SLO aendern / schneller machen / nur Canary / Code ohne Feature ausliefern; passenden Commit pushen | 15–30 min |
| Doku | Abschnitt Schritt 10 in `docs/lab4/exercise_insights.md` | 20 min |
| 10.6 Stretch (optional) | Regler hochdrehen oder eigenes langsames Feature | +30–60 min |

Summe Schritt 10 ohne Stretch: **ca. 1,5–2 h**. Jeder Push braucht 2–4 min bis zum Ergebnis.

### C. Schritt 11: Traffic auf prod (optional)

Derselbe k6-Job wie in 10.3; **mit 10.3 erledigt** (2026-12-07, `docs/lab4/k6-load-step10-3-prod.log`).

## Weiterer geplanter Arbeitspunkt: Claude Code

Wir moechten Claude Code in diesem Devcontainer verwenden. Die Repository-Konfiguration unter `.claude/` ist vorhanden. Das offizielle Devcontainer-Feature ist in `devcontainer.json` eingebunden, und Claude Code laeuft im Container (2026-11-27). Persistenz der Anmeldung ueber weitere Rebuilds ist optional und noch nicht konfiguriert.

Details und Schritte: [`docs/lab4/claude_inside_devcontainer_setup.md`](docs/lab4/claude_inside_devcontainer_setup.md).
