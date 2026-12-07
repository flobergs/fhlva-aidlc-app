# Lab 4 – Verlauf der Uebungsschritte (ab Schritt 6)

Was in den Schritten nach dem Setup aus [`docs/lab-4-student-guide.md`](../lab-4-student-guide.md) passiert ist: Ablauf, Zeiten, Befunde, Logs. Konzepte und Befehle stehen in [`helm_insights.md`](helm_insights.md), das Setup in [`setup_insights.md`](setup_insights.md).

Ausgangslage nach Schritt 1–5 (2026-11-27): beide Stages `READY True` mit Revision 2. Alle Services auf `latest`. Gate in staging an, in prod aus.

## Ueberblick

| Schritt | Commit | Stage | Ergebnis | Helm-Revision |
|---|---|---|---|---|
| 6 Release nach staging | `83d1d3b` statistics-service tag update to v2 | staging | Gate gruen, `statistics-service:v2` laeuft | 3 (2026-11-28 17:22) |
| 7 Canary in prod | `b039998` canary statistics-service v2 in prod | prod | stable `latest` + Canary `v2` | 3 (2026-11-30 12:30) |
| 8 Kaputter Canary | `fcc2c7c` canary statistics-service v3 | prod | Gate rot, 2× Rollback, `Stalled` | 4–7 (2026-12-01 17:21–17:23) |
| 9 Revert, promote/abort | `db57a6a` Revert "canary statistics-service v3" | prod | `READY True`; Promote `ca8c588`: nur noch stable `v2` | 8 Revert, 9 (siehe Befund), 10 Promote (2026-12-01 18:50) |
| 10 Eigenes SLO brechen | 10.1 `e50806d`…`fc56838`, 10.2 `870009a`, 10.3 `7fb6ebf`, 10.4 `a65debd` `85c29ce` `984e1a8`, 10.5 `45a1900` `5bf41fa` `e02a943` `6c2a4b5` | staging, prod | Baseline p95 ca. 8 ms; Flag an 39–51 ms, Gate (500 ms) gruen; SLO 20 ms → Flag an 2× rot, `Stalled`; `v5` (2 statt 7 Aufrufe) + SLO 25 ms noch rot; **Ship the code, not the feature**: `v5` Flag aus, beide gruen ; 10.6 (`5d744bb`, `37d2f8b`): `v6` mit Cache 30 s, Flag an, SLO 30 ms, Gate gruen (p95 14 ms) ; prod Canary `20f3d78` (p95 12,5 ms) und Promote `e0fd633` (p95 13,3 ms): **`v6` mit Feature in beiden Stages** | staging 13, prod 21 (2026-12-07) |

## Schritt 6: Release nach staging

**Was man tut:** `./scripts/build-images.sh v2 statistics-service`, dann in `deploy/stages/staging/helmrelease.yaml` `statistics-service.image.tag: v2` setzen, committen und pushen.

**Was passiert:**

1. `build-images.sh` baut mit Podman und laedt das Image als `docker.io/library/statistics-service:v2` in minikube. Am Cluster aendert sich dadurch **nichts**: Ein Image im Node ist nur verfuegbar, es wird erst durch eine geaenderte HelmRelease benutzt.
2. Ohne Code-Aenderung hat `v2` dieselbe Image-ID wie `latest` (`c1a1fec4d1e3c`). Es ist nur ein zweiter Name fuer denselben Inhalt.
3. Flux holt den Commit (≤ 1 min) → `helm upgrade` (Revision 3) → Deployment-Rolling-Update. Wegen `maxSurge: 0, maxUnavailable: 1` (`values-minikube.yaml`) stoppt erst der alte Pod, dann startet der neue. Das bedeutet einige Sekunden Ausfall, `Startup probe failed` waehrend des Spring-Boot-Starts ist normal.
4. Danach `helm test`: Der `beer-tracker-k6-gate`-Pod wird neu angelegt (`before-hook-creation`), laeuft ~1 min und endet `Completed`. HelmRelease: `Helm test succeeded … 1 test hook completed successfully`.

**Befunde:**

- Auch der k6-Gate-Pod wird bei jedem Upgrade „erneuert“, obwohl sich an ihm nichts aendert. Er ist ein Test-Hook und wird bei jedem `helm test` neu erzeugt.
- Die anderen Services laufen weiter, weil ihr gerendertes Deployment gleich bleibt. Kubernetes tauscht nur Pods aus, deren Pod-Template sich geaendert hat.
- Der Gate prueft die SLOs aus `load/slo.json` (Lab 3, `health-notification-service`): `notifications_list` und `notifications_acknowledge` mit p95 < 500 ms und Fehlerquote, plus eine Gesamt-Fehlerquote < 1 % ueber **alle** Requests (auch an andere Services, z. B. statistics).

**Gate-Log gesichert:** [`gate-step6-staging-v2.log`](gate-step6-staging-v2.log) (Lauf `helm-test-beer-tracker-r3`, Pod vom 2026-11-29 13:16 UTC, gesichert 2026-12-07). Kernzahlen: alle Schwellen ✓, `http_req_failed` 0,00 % (0 von 659), `notifications_list` p95 = **4,64 ms** (121 Requests). Das ist zugleich die **Baseline** fuer Schritt 10: `health-notification-service` laeuft dort noch unveraendert auf `latest`.

## Schritt 7: Canary in prod

**Was man tut:** In `deploy/stages/prod/helmrelease.yaml` unter `statistics-service` `canary: {enabled: true, tag: v2, replicas: 1, env: {}}`, committen und pushen. Gate in prod bleibt aus.

**Was passiert:** Upgrade auf prod-Revision 3. Das Chart rendert ein zweites Deployment `beer-tracker-statistics-service-canary` mit Pod-Label `track: canary` und einen zweiten Service `beer-tracker-statistics-service-canary`. Kein Test, weil `test.enable: false`.

**Befunde:**

- `kubectl get pods -n beer-tracker-prod -L track,app.kubernetes.io/version`: ein Pod `stable`/`latest` und ein Pod `canary`/`v2`.
- `kubectl get endpoints`: Der normale Service zeigt auf **2** Pod-IPs (stable + canary), der Canary-Service auf **1**. Echte Nutzer landen also zu ≈ 50 % auf v2 (`canary.replicas : replicaCount` = 1 : 1). Der Canary-Service ist fuer gezielte Tests (Gate) da.
- Der stable-Pod wurde **nicht** neu gestartet: Sein Deployment ist unveraendert.
- Die beiden Canary-Bloecke: `charts/statistics-service/values.yaml` definiert ihn (aus), die HelmRelease schaltet ihn ein. Siehe [`helm_insights.md`](helm_insights.md), Abschnitt Canary.

## Schritt 8: Kaputter Canary, vom Gate gestoppt

**Was man tut** (ein Commit, `fcc2c7c`):

```diff
   test:
-    enable: false
+    enable: true
 …
       canary:
         enabled: true
-        tag: v2
+        tag: v3
         replicas: 1
-        env: {}
+        env:
+          BEER_TRACKING_INTERNAL_URL: "http://beer-tracker-beer-tracking-service:9999"
```

Vorher `./scripts/build-images.sh v3 statistics-service`. Wieder dieselbe Image-ID: **Kaputt ist nur die Konfiguration**, nicht der Code. `canary.env` wird im Template per `merge` nur ueber das `env` des Canary-Tracks gelegt; der stable-Pod behaelt `:8082`.

**Ablauf** (beobachtet mit einer Poll-Schleife auf HelmRelease-Conditions und Pods):

| Zeit | HelmRelease-Conditions | Pods (Canary, Gate) | Revision |
|---|---|---|---|
| 17:21:20 | Commit geholt, `Progressing` | v2-Canary gestoppt (`maxSurge: 0`), v3 startet | 4 Upgrade |
| 17:21:47 | `AwaitingTests` | v3 Ready, `k6-gate` Running | |
| 17:22:05 | | `k6-gate` Failed nach ~15 s | |
| 17:22:08 | `Ready=False/TestFailed` | Rollback: v2 startet, v3 wird beendet | 5 „Rollback to 3“ |
| 17:22:33 | `Remediated=True/RollbackSucceeded`, `ProgressingWithRetry` | nur v2 | |
| 17:22:42 | Retry | v3 startet erneut | 6 Upgrade |
| 17:23:22 | `TestFailed` | `k6-gate` Failed | |
| 17:23:26 | Rollback | v2 zurueck | 7 „Rollback to 5“ |
| 17:23:50 | **`Stalled=True/RetriesExceeded`** | stable `latest` + Canary `v2` | |

Gesamt ab Push ca. **2,5 Minuten**. Pro Durchlauf: Upgrade → Pod Ready (~25 s) → Gate (~15 s) → Rollback.

**Gate-Log** (`kubectl logs -n beer-tracker-prod beer-tracker-k6-gate`, zweiter Lauf; vollstaendig gesichert in [`gate-step8-prod-v3.log`](gate-step8-prod-v3.log), 2026-12-07):

```
level=warning msg="Request Failed" error="Get \"http://beer-tracker-statistics-service-canary:8084/statistics/me\": request timeout"
http_req_failed  ✗ 'rate<0.01' rate=14.28%      (1 out of 7)
http_req_duration  max=10s  p(95)=7.01s
{name:notifications_list}       0 out of 0
level=error msg="thresholds on metrics 'http_req_failed' were crossed; at least one has abortOnFail enabled, stopping test prematurely"
Run [100%] setup()   gate [0%]
```

- Der Gate testet ueber den **Canary-Service** (`…-canary:8084`): Das Template `k6-gate.yaml` setzt `STATISTICS_URL` automatisch auf den `-canary`-Service, wenn `canary.enabled` ist.
- Die Ursache sieht man direkt: `/statistics/me` auf dem Canary laeuft in den **Timeout** (10 s). Der Canary ruft intern beer-tracking-service auf Port 9999 auf, den es nicht gibt.
- Der Test brach schon in `setup()` ab (`gate [0%]`). Deshalb haben die SLO-Schritte `0 out of 0` Requests und die Latenz-Schwellen sind gruen (`p(95)=0s`). **Gruen heisst hier nicht „in Ordnung“.** Entscheidend war die Gesamt-Fehlerquote mit `abortOnFail`.

**Befunde:**

- `helm history` zeigt die Upgrades 4 und 6 als `superseded` / „Upgrade complete“, **nicht** als `failed`: Das Upgrade hat geklappt, gescheitert ist der Test danach. Den Fehlschlag sieht man in den Events (`TestFailed`) und Conditions, nicht in der History.
- Ein Rollback ist eine **neue Revision** (5, 7) mit altem Inhalt. Revisionen werden nie ueberschrieben.
- Zwei Fehlschlaege pro schlechtem Commit kommen von `upgrade.remediation.retries: 1`: Versuch plus ein Retry.
- Der zurueckgekehrte v2-Canary hat denselben ReplicaSet-Hash `d778954cb` wie in Schritt 7: Gleiches Pod-Template ergibt dasselbe ReplicaSet, Kubernetes skaliert es wieder hoch.
- **Nutzerauswirkung:** Waehrend v3 je ~40 s lief, schickte der normale Service einen Teil echter Anfragen an den kaputten Pod. Der Gate verhindert, dass eine schlechte Version **bleibt**, nicht den kurzen Kontakt. Fuer weniger Auswirkung braucht man kleinere Canary-Anteile (Service-Mesh, Flagger) oder einen Test vor dem Einhaengen in den normalen Service.
- **Git ≠ Cluster:** In Git steht v3, im Cluster laeuft v2 (Revision 7). Flux versucht es nicht mehr, bis ein neuer Commit kommt. `Stalled` ist das Signal: „Git reparieren“.

## Schritt 9: Zurueck in einen guten Zustand

**Revert erledigt (2026-12-01):** Doku-Commit `a977529`, dann Revert `db57a6a`. Ergebnis 17:56:32: prod-Revision 8 „Upgrade complete“, `READY True`, kein Gate-Lauf (Gate wieder aus). Pods unveraendert (stable `latest`, Canary `v2` …`5nh5l`), weil Revision 8 inhaltlich Revision 3/7 entspricht. Der alte Gate-Pod (`Error`) bleibt stehen, bis wieder ein `helm test` laeuft.

Vorgehen: Doku zuerst committen, dann den v3-Commit per **Commit-ID** zuruecknehmen. Der Revert stellt Gate aus, Canary `v2` und `env: {}` wieder her. Erwartet: `READY True` mit einer neuen Revision 8, ohne Test. Danach Canary **promoten** (`image.tag: v2`, `canary.enabled: false`) oder **abbrechen** (`canary.enabled: false`).

```bash
# 1. Doku committen und pushen (loest kein Upgrade aus: ChartVersion, HelmReleases unveraendert)
git add docs/lab4/helm_insights.md docs/lab4/exercise_insights.md
git status -sb                         # nur diese 2 Dateien staged
git commit -m "lab4 exercise insights"
git push

# 2. Pruefen, welcher Commit zurueckgenommen wird
git log --oneline -3                   # <neu> Doku, fcc2c7c canary statistics-service v3, 794cdb5 …

# 3. Genau diesen Commit zuruecknehmen – per ID, NICHT HEAD (HEAD waere jetzt der Doku-Commit)
git revert --no-edit fcc2c7c
git show --stat HEAD                   # "Revert "canary statistics-service v3"", nur helmrelease.yaml
git show HEAD                          # Diff: enable true→false, tag v3→v2, env → {}

# 4. Pushen
git push
```

**Promote erledigt (2026-12-01):** Commit `ca8c588` „promote v2“ (`image.tag: v2`, `canary.enabled: false`). Flux 18:50:52 `release config values changed` → Revision 10 → `READY True` ohne Test. Danach laeuft nur noch **ein** Pod `stable`/`v2` (`…b764c4d5-8stvr`), Canary-Deployment und Canary-Service sind geloescht, der normale Service hat eine Endpoint-IP. Damit ist prod auf v2.

**Befund: „leere“ Revision 9 (18:01:24).** Zwischen Revert (Rev. 8) und Promote (Rev. 10) gab es ein Upgrade ohne Git-Aenderung an den HelmReleases. Der Doku-Commit `52f80b3` kam erst 2 s spaeter und war es nicht. Ursache laut Logs: Der kustomize-controller wendet `./deploy/stages` alle 5 min erneut an (`next run in 5m0s`). Nach dem Revert stand im HelmRelease-Objekt `canary.env: null` (Rev. 8, `helm get values --revision 8`), beim naechsten periodischen Server-Side-Apply wurde daraus `env: {}` wie in Git (Rev. 9). Der helm-controller meldet dann `release config values changed` und macht ein Upgrade, das am Manifest nichts aendert. Vermutlich ein Server-Side-Apply-Effekt beim Leeren einer Map (`{KEY: …}` → `{}`). Harmlos, zeigt aber: Revisionen zaehlen Werte-Aenderungen, nicht nur Git-Commits. Untersucht mit:

```bash
diff <(helm get values beer-tracker -n beer-tracker-prod --revision 8 -o json) \
     <(helm get values beer-tracker -n beer-tracker-prod --revision 9 -o json)
kubectl logs -n flux-system deploy/helm-controller --since=2h | grep beer-tracker-prod | grep -v in-sync
kubectl logs -n flux-system deploy/kustomize-controller --since=2h | grep -E 'apply|Reconciliation'
```

Hinweise zu `git revert`:

- `git revert <commit>` legt einen **neuen** Commit mit dem Gegenteil genau dieses Commits an. Die Historie bleibt erhalten (anders als `git reset`, das Commits entfernt und einen Force-Push braeuchte).
- Er beruehrt nur die Dateien des zurueckgenommenen Commits. Nicht committete Aenderungen an anderen Dateien bleiben unangetastet und landen nicht im Revert-Commit. Git verweigert nur, wenn eine betroffene Datei selbst lokal geaendert ist.
- `--no-edit` uebernimmt die Standard-Nachricht `Revert "<alte Nachricht>"` ohne Editor.
- `HEAD` = letzter Commit, `HEAD~1` = der davor. Die Commit-ID ist eindeutig, unabhaengig davon, was danach committet wurde.

## Schritt 10: Eigenes SLO brechen (`health-notification-service`, `FEATURE_LIVE_WARNINGS`)

Vorgabe: [`docs/lab-4-slow-features.md`](../lab-4-slow-features.md). Gruppe: notification-service. Flag `FEATURE_LIVE_WARNINGS` (`WarningController.java`): Jeder `GET /notifications/warnings` bewertet den Nutzer zuerst live (7 Aufrufe an beer-tracking-service plus DB-Schreibzugriffe), statt auf den Scheduler (alle 5 min) zu warten. Vorgabe-Messung: `notifications_list` 8 → 31 ms.

### Baseline (Flag aus)

Aus dem Gate-Lauf von Schritt 6 ([`gate-step6-staging-v2.log`](gate-step6-staging-v2.log), staging, 1 min Gate-Profil). `health-notification-service:latest` wurde am 2026-11-27 gebaut und enthaelt den Feature-Code (vom 2026-11-26) bereits, mit Flag aus. Die Werte sind also eine gueltige Baseline.

| Schritt | Requests | p50 | p95 | p99 | max | Fehler | SLO (`load/slo.json`) |
|---|---|---|---|---|---|---|---|
| `notifications_list` | 121 | 3 ms | **4,64 ms** | 7,6 ms | 86,6 ms | 0 % | p95 < 500 ms, Fehler < 1 % |
| `notifications_acknowledge` | **0** | – | – | – | – | – | p95 < 500 ms, Fehler < 0,5 % |

Befund: `notifications_acknowledge` wird im Gate **nie** aufgerufen. `load/script.js` quittiert nur eine **aktive** Warnung. Warnungen entstehen ohne Flag erst durch den Scheduler (alle 5 min), ein 1-min-Gate mit frischen Testnutzern sieht also keine. Das SLO `successfull-acknowledge-rate` ist im Gate damit derzeit **nicht wirksam getestet**.

### 10.1 Deploy `v4` nach staging, Flag aus (2026-12-07)

Commit `e50806d` (staging `health-notification-service.image.tag: v4`, kein `env`). `v4` hat dieselbe Image-ID wie `latest` (Podman-Cache, Code unveraendert), der Build dauerte Sekunden. Ergebnis: staging-Revision 4, neuer Pod `…69bdc6c7bb-fz78h` mit `v4`, Gate um 10:32 UTC `Succeeded`, HelmRelease `Helm test succeeded … v4`. Fuer Nutzer aendert sich nichts: **Deploy ≠ Release**.

Gate-Log gesichert: [`gate-step10-1-staging-v4.log`](gate-step10-1-staging-v4.log).

| Lauf | `notifications_list` Requests | p50 | p95 | p99 | max | Fehler gesamt | `notifications_acknowledge` |
|---|---|---|---|---|---|---|---|
| Schritt 6 (`latest`, Flag aus) | 121 | 3 ms | 4,64 ms | 7,6 ms | 86,6 ms | 0 % (0/659) | 0 Requests |
| 10.1 (`v4`, Flag aus) | 121 | 6,21 ms | **9,13 ms** | 14,19 ms | 237,7 ms | 0 % (0/663) | 0 Requests |

Befund: **Gleicher Code, aber p95 doppelt so hoch.** Wahrscheinliche Ursache: Der Gate lief ca. 1 min nach dem Start des neuen Pods. Die JVM ist da noch nicht aufgewaermt (JIT-Kompilierung, Connection-Pools), das zeigt auch der Ausreisser `max` = 238 ms. Dazu kommt der frisch neu gestartete Cluster. Folgerungen:

- Die Baseline ist eine **Spanne von ca. 5–9 ms**, kein fester Wert. Einzelne Gate-Laeufe (1 min, 121 Requests) streuen.
- Eine verschaerfte p95-Schwelle in 10.4 muss deutlich ueber dieser Streuung liegen, sonst wird der Gate auch ohne Feature rot (Fehlalarm). Sie muss zugleich unter dem Wert mit Flag liegen. Den Wert mit Flag misst 10.2.
- Ein Gate direkt nach dem Pod-Start misst immer einen „kalten“ Service. Das betrifft auch die Messung mit Flag.

### 10.1b Cold-Start-Fix im k6-Skript (2026-12-07)

Ziel: Die Streuung der Baseline verkleinern, damit die Schwelle in 10.4 enger gesetzt werden kann.

| Commit | Aenderung |
|---|---|
| `ac7cd13` | `load/script.js`, `setup()`: pro Testnutzer ein zusaetzlicher Aufruf `GET /notifications/warnings` (Tag `setup_notifications_list`), neben dem schon vorhandenen Aufwaerm-Aufruf fuer `/statistics/me` |
| `a67772f` | staging `health-notification-service.image.tag: v5` (gleicher Code, neuer Tag erzwingt neuen Pod und neuen Gate-Lauf), staging-Revision 5 |
| `d53b13b` | Gate-Log [`gate-step10-1-staging-v5.log`](gate-step10-1-staging-v5.log) |
| `fc56838` | Gleiches Skript mit Fix wie bei `v5`, nur der Tag heisst jetzt `v4x`: In der Aufgabe sind `v4` (Feature-Release) und `v5` (Option „Make it faster“ in 10.5) schon belegt, staging-Revision 6, Pod `…7f4b674758-r529x` Start 13:47:39 UTC, Gate 13:49:44 UTC `Succeeded` |

Wie das Skript in den Cluster kommt: `deploy/stages/*/load-scripts.yaml` legt `load/` per Kustomize als ConfigMap in staging **und** prod ab, der Gate-Pod mountet sie unter `/load`. Die Skript-Aenderung gilt also nach dem naechsten Flux-Abgleich in beiden Stages, loest aber selbst keinen Gate-Lauf aus (erst eine HelmRelease-Aenderung, hier der neue Tag).

Die `setup()`-Requests tragen einen eigenen Tag und zaehlen nicht fuer die `notifications_list`-Schwellen; die gemessenen 121 Requests bleiben vergleichbar.

Gate-Log gesichert: [`gate-step10-1-staging-v4x.log`](gate-step10-1-staging-v4x.log).

| Lauf | `notifications_list` Requests | p50 | p95 | p99 | max | Fehler gesamt | `notifications_acknowledge` |
|---|---|---|---|---|---|---|---|
| Schritt 6 (`latest`, ohne Fix) | 121 | 3 ms | 4,64 ms | 7,6 ms | 86,6 ms | 0 % (0/659) | 0 Requests |
| 10.1 (`v4`, ohne Fix) | 121 | 6,21 ms | 9,13 ms | 14,19 ms | 237,7 ms | 0 % (0/663) | 0 Requests |
| 10.1b (`v5`, mit Fix) | 121 | 6,71 ms | 11,92 ms | 19,98 ms | 24,93 ms | 0 % | 0 Requests |
| 10.1b (`v4x`, mit Fix) | 121 | 5,58 ms | **7,61 ms** | 9,31 ms | **10,64 ms** | 0 % (0/662) | 0 Requests |

Befund:

- Der Fix wirkt auf die **Ausreisser**: `max` faellt von 238 ms auf 25 bzw. 11 ms, `p99` von 14–20 auf 9 ms. Der erste `warnings`-Aufruf pro Nutzer bzw. nach Pod-Start ist teuer und liegt jetzt in `setup()`, nicht mehr in der Messung.
- `p95` streut weiterhin zwischen Laeufen (`v5` 11,9 ms vs. `v4x` 7,6 ms bei gleichem Code). Arbeitswert fuer die Baseline: **ca. 5–12 ms**, `v4x` = 7,6 ms als Referenz fuer 10.2.
- Folge fuer 10.2: Mit Flag ruft auch der `setup()`-Aufruf die Live-Bewertung auf. Er kann also schon vor der Messung Warnungen erzeugen. Das kann `notifications_acknowledge` erstmals Requests bescheren und macht die Werte nicht 1:1 mit der Vorgabe (8 → 31 ms, ohne Fix) vergleichbar.

### 10.2 Flag in staging einschalten (2026-12-07)

Aenderung: staging `health-notification-service.env.FEATURE_LIVE_WARNINGS: "true"`, Tag bleibt `v4x` (gleiches Image wie die Baseline, nur das Flag aendert sich).

**Vorhersage (vor dem Push festgehalten):** Mit dem frischen Laden der Warnungen statt der Rueckgabe eines (vom Scheduler) vorberechneten Wertes sollten die `GET /notifications/warnings`-Abfragen (`notifications_list`) eine hoehere Laufzeit haben.

Ergebnis: Commit `870009a`, Flux-Abgleich 14:34 UTC, staging-Revision 7, neuer Pod `…6c979cb76-hzb6t` (Start 14:34:08 UTC), Gate 14:34:33 UTC `Succeeded`, **Gate gruen**.

Gate-Log sichern: `kubectl logs -n beer-tracker-staging beer-tracker-k6-gate > docs/lab4/gate-step10-2-staging-v4x-flag.log`

| Lauf | Schritt | Requests | p50 | p95 | p99 | max | Fehler |
|---|---|---|---|---|---|---|---|
| 10.1b `v4x`, Flag aus | `notifications_list` | 121 | 5,58 ms | 7,61 ms | 9,31 ms | 10,64 ms | 0 % |
| 10.2 `v4x`, Flag an | `notifications_list` | 121 | **21,66 ms** | **50,76 ms** | 60,81 ms | 72,31 ms | 0 % |
| 10.1b `v4x`, Flag aus | `notifications_acknowledge` | 0 | – | – | – | – | – |
| 10.2 `v4x`, Flag an | `notifications_acknowledge` | **121** | 5,68 ms | 8,44 ms | 10,23 ms | 34,92 ms | 0 % |

Gesamt: `http_req_failed` 0,00 % (0 von 781, vorher 662), Checks 756/756.

Befund:

- **Vorhersage bestaetigt:** `notifications_list` wird deutlich langsamer, p50 ca. Faktor 4 (5,6 → 21,7 ms), p95 ca. Faktor 6,7 (7,6 → 50,8 ms). Das ist mehr als in der Vorgabe (8 → 31 ms); der Tail waechst staerker als der Median.
- **Der Gate faengt es nicht:** 50,8 ms liegt weit unter dem SLO p95 < 500 ms. Ein 6-fach langsamerer Endpunkt geht unbemerkt durch. Genau das ist der Ansatzpunkt fuer 10.4.
- **Nicht vorhergesagt:** `notifications_acknowledge` bekommt erstmals Requests (121, eines pro Iteration). Mit Flag entstehen Warnungen sofort beim Abruf, also hat das Skript etwas zu quittieren. Das SLO `successfull-acknowledge-rate` wird damit erst jetzt wirksam getestet, und es ist gruen (0 % Fehler, p95 8,4 ms).
- Mehr Requests gesamt (781 statt 662) durch die Quittierungen.


### 10.3 Canary in prod mit Flag (2026-12-07)

Aenderung prod: `test.enable: true` (Gate an), `health-notification-service.canary`: `enabled: true`, `tag: v4x`, `replicas: 1`, `env.FEATURE_LIVE_WARNINGS: "true"`. Stabil bleibt `latest` ohne Flag. Traffic stabil : Canary ca. 1 : 1.

**Vorhersage (vor dem Push festgehalten):** Auch hier sollte der k6-Gate, der nur den Canary testet, wesentlich langsamer messen. Von aussen (k6-Job ueber beide Tracks) sollte sich eine Mischung aus ca. 50 % stabilen (schnellen) und 50 % Canary-Werten (langsamen) ergeben.

Ergebnis Gate: Commit `7fb6ebf`, Flux-Abgleich 14:52 UTC, prod-Revision 11, Canary-Pod `…canary-56cdb7d67-9g8lf` (`v4x`, Flag an), Gate 14:52:37 UTC `Succeeded`, HelmRelease `READY True`. Der Gate-Pod hatte `NOTIFICATIONS_URL=http://beer-tracker-health-notification-service-canary:8083`, hat also **nur den Canary** gemessen. Der alte Gate-Pod aus Schritt 8 wurde dabei ersetzt (Log war schon gesichert).

Gate-Log gesichert: [`gate-step10-3-prod-canary-v4x.log`](gate-step10-3-prod-canary-v4x.log).

| Lauf | Schritt | Requests | p50 | p95 | p99 | max | Fehler |
|---|---|---|---|---|---|---|---|
| 10.2 staging, Flag an | `notifications_list` | 121 | 21,66 ms | 50,76 ms | 60,81 ms | 72,31 ms | 0 % |
| 10.3 prod-Gate, nur Canary | `notifications_list` | 120 | **29,22 ms** | **39,32 ms** | 46,06 ms | 49,87 ms | 0 % |
| 10.3 prod-Gate, nur Canary | `notifications_acknowledge` | 120 | 7,28 ms | 10,95 ms | 16,03 ms | 22,66 ms | 0 % |

Gesamt: `http_req_failed` 0,00 % (0 von 786), Checks 761/761. Gate gruen, weil 39 ms weit unter 500 ms liegt.

Befund Gate: **Vorhersage fuer den Canary bestaetigt.** Der Canary misst `notifications_list` p50 29 ms statt ca. 6 ms ohne Flag. Die Groessenordnung passt zu staging (p95 39–51 ms), Einzellaeufe streuen.

Ergebnis k6-Job (`load/k8s/job.yaml`, 15:04 UTC): Profil `smoke`, **1 VU**, 2 min (die ConfigMap sagt `DURATION: 5m`, das Skript kappt `smoke` auf 120 s), 115 Iterationen, 0 von 823 Requests fehlgeschlagen, Checks 723/723. Log: [`k6-load-step10-3-prod.log`](k6-load-step10-3-prod.log).

| Messung | Schritt | p50 | p95 | p99 | max |
|---|---|---|---|---|---|
| 10.1b staging, Flag aus | `notifications_list` | 5,58 ms | 7,61 ms | 9,31 ms | 10,64 ms |
| 10.3 prod-Gate, nur Canary | `notifications_list` | 29,22 ms | 39,32 ms | 46,06 ms | 49,87 ms |
| 10.3 k6-Job ueber den Haupt-Service | `notifications_list` | **20,3 ms** | **35,45 ms** | 54,62 ms | 155,03 ms |
| 10.3 k6-Job | `notifications_acknowledge` | 4,98 ms | 23,9 ms | 37,23 ms | 91,54 ms |

Befund: **Die erwartete 50:50-Mischung ist nicht eingetreten**, p50 liegt mit 20 ms beim Canary, nicht beim stabilen Pod (vgl. Vorgabe: p50 8 ms, p95 39 ms). Nachweis ueber die Pod-Logs im Job-Zeitraum: Der Canary schreibt bei jedem Warnungs-Abruf `Created … warning` fuer den k6-Nutzer, **115-mal** (= 115 Iterationen). Der stabile Pod hat nur seine Scheduler-Meldungen. **Alle Requests gingen an den Canary.**

Ursache: Der Haupt-Service `beer-tracker-health-notification-service` hat zwar beide Pods als Endpunkte (stabil `10.244.0.19`, Canary `10.244.0.31`), aber kube-proxy verteilt **pro TCP-Verbindung**, nicht pro Request. k6 haelt pro VU eine Keep-Alive-Verbindung offen, 1 VU = 1 Verbindung = 1 Pod fuer den ganzen Lauf. Das Verhaeltnis `canary.replicas : replicaCount` ist also nur bei vielen Verbindungen (viele Nutzer bzw. VUs) ein Traffic-Anteil. Welcher Pod getroffen wird, ist bei 1 VU Zufall: Hier war es der Canary, bei einem neuen Lauf koennte es der stabile Pod sein.

Folgerungen:

- Fuer einen echten Mischwert braucht es mehrere Verbindungen, z. B. Profil `average` bzw. mehr VUs, oder k6 mit `noConnectionReuse`.
- Fuer die Nutzer heisst das: Wer auf dem Canary landet, bleibt (bei Keep-Alive) dort und sieht das Feature dauerhaft, nicht bei jedem zweiten Request.
- Die Vorhersage „Canary langsamer“ ist bestaetigt; „von aussen 50:50-Mischung“ ist bei diesem Lastprofil **widerlegt**.

Pod-Logs gesichert (vor dem Ersetzen des Canary in 10.4): [`pod-step10-3-prod-canary.log`](pod-step10-3-prod-canary.log) (115 × `Created … warning` zwischen 15:04 und 15:07 UTC) und [`pod-step10-3-prod-stable.log`](pod-step10-3-prod-stable.log) (ab 15:00 UTC). Auch der stabile Pod hat in diesem Zeitraum 20 `Created … warning`, die stammen aber alle aus **einem** Scheduler-Lauf (zwischen `Consumption evaluation scheduler started` und `completed`), nicht aus Requests.




### 10.4 Gate verschaerfen (2026-12-07)

Warum der Gate gruen blieb: **Das SLO war zu locker** (p95 < 500 ms, Feature-Wirkung ca. 40–50 ms). Das Skript misst `notifications_list` direkt, und die Testdaten reichen, um das Feature auszuloesen; die anderen beiden Gruende aus der Vorgabe treffen nicht zu.

Schwelle: **p95 < 20 ms** fuer `notifications_list`. Begruendung aus den Messungen: Flag aus p95 4,6 / 9,1 / 11,9 / 7,6 ms (hoechstens ca. 12 ms), Flag an 50,8 ms (staging) / 39,3 ms (prod-Canary). 20 ms liegt ca. 1,7-fach ueber dem schlechtesten Wert ohne Flag (kein Fehlalarm) und bei ca. der Haelfte des besten Werts mit Flag (sicher gerissen).

| Commit | Aenderung | Ergebnis |
|---|---|---|
| `a65debd` (A) | `load/slo.json`: `notifications_list.p95` 500 → 20, Begruendung im `_comment` | Flux uebernimmt um 15:36 UTC die ConfigMap `k6-scripts` in prod **und** staging. **Kein Gate-Lauf**: prod bleibt Revision 11, der langsame Canary laeuft weiter, obwohl er das neue SLO verletzt. Staging hat das Flag noch an, jedes kuenftige staging-Release wuerde am neuen SLO scheitern. |
| `85c29ce` (B) | prod `canary.env.FEATURE_LIVE_WARNINGS: "false"`, dazu die Pod-Logs aus 10.3 | Kontrolllauf: Revision 12, Canary `…777fb8b5b4-wthtz` (Log: `Feature LIVE_WARNINGS off`), Gate 15:57:01 UTC `Succeeded` |

A und B als getrennte Commits: ConfigMap und HelmRelease gleichen zwei verschiedene Flux-Kustomizations ab (`k6-scripts-prod` bzw. `beer-tracker-stages`). In einem Commit koennte der Gate noch mit dem alten SLO laufen.

Kontroll-Gate (B), Log: [`gate-step10-4-prod-canary-flag-off.log`](gate-step10-4-prod-canary-flag-off.log).

| Lauf | Schritt | Requests | p50 | p95 | p99 | max | Schwelle |
|---|---|---|---|---|---|---|---|
| 10.4 B prod-Canary, Flag aus | `notifications_list` | 120 | 5,66 ms | **7,28 ms** | 8,32 ms | 10,31 ms | ✓ `p(95)<20` |
| 10.4 B prod-Canary, Flag aus | `notifications_acknowledge` | 0 | – | – | – | – | ✓ (keine Requests) |

Gesamt 0 von 654 fehlgeschlagen, Checks 629/629. Befund: **Die Schwelle loest keinen Fehlalarm aus**, ohne Flag liegt p95 mit 7,3 ms deutlich unter 20 ms. `notifications_acknowledge` faellt ohne Flag wieder auf 0 Requests.

#### C: Flag wieder `"true"`

**Vorhersage (vor dem Push festgehalten):** Das verschaerfte SLO wird mit dem Canary mit eingeschaltetem Flag verletzt. Nach zweimaligem Versuch (Upgrade + 1 Retry) wird der Canary wieder auf den vorherigen Stand zurueckgerollt (Revision 12: gleiches Image `v4x`, Flag aus).

Ergebnis: Commit `984e1a8`, Flux-Abgleich 16:22 UTC. **Vorhersage bestaetigt**: Der Gate schlaegt zweimal fehl, Flux rollt jeweils zurueck, danach `Stalled`. prod laeuft wieder mit dem Canary ohne Flag (`…777fb8b5b4-2prkp`, Log `Feature LIVE_WARNINGS off`). Kein Request ist fehlgeschlagen; der Gate scheitert allein an der Latenz.

| Zeit (UTC) | Revision | Ereignis |
|---|---|---|
| 16:22:53 | 13 | Upgrade, Canary `…56cdb7d67-wj6zh` mit Flag |
| 16:23:18 | 13 | Gate Run 1 startet; nach ca. 8 s Messzeit ✗ `p(95)<20`, k6 bricht ab (`abortOnFail`) |
| 16:23:33 | 14 | `Rollback to 12`, Canary ohne Flag |
| 16:24:10 | 15 | Retry (Upgrade), Canary `…56cdb7d67-2wcvh` mit Flag |
| 16:24:35 | 15 | Gate Run 2, wieder ✗ nach ca. 7 s |
| 16:24:50 | 16 | `Rollback to 14` (= Stand von 12) |
| 16:25:18 | 16 | `Stalled=True RetriesExceeded: Failed to upgrade after 2 attempt(s)`, `Ready=False` |

| Lauf | `notifications_list` Requests | p50 | p95 | max | Schwelle | `acknowledge` p95 | Fehler |
|---|---|---|---|---|---|---|---|
| Run 1 (Rev. 13) | 16 | 23,43 ms | **34,96 ms** | 35,84 ms | ✗ `p(95)<20` | 15,95 ms ✓ | 0/124 |
| Run 2 (Rev. 15) | 14 | 23,76 ms | **29,74 ms** | 34,53 ms | ✗ `p(95)<20` | 14,81 ms ✓ | 0/114 |

Logs: [`gate-step10-4-prod-canary-flag-on-run1.log`](gate-step10-4-prod-canary-flag-on-run1.log), [`gate-step10-4-prod-canary-flag-on-run2.log`](gate-step10-4-prod-canary-flag-on-run2.log) (beide automatisch gesichert, bevor der naechste Lauf den Pod ersetzte), Zustand nach `Stalled`: [`helmrelease-step10-4-prod-stalled.txt`](helmrelease-step10-4-prod-stalled.txt) (Conditions, `helm history`, Pods, Events).

Befund:

- Diesmal faengt **das SLO** den Fehler, nicht ein Timeout wie in Schritt 8. Gleicher Mechanismus: Gate rot → Rollback → 1 Retry → Rollback → `Stalled`. Dauer vom Upgrade bis `Stalled`: ca. 2,5 min.
- Der Abbruch kommt nach nur 14–16 gemessenen Requests. Das reicht, weil schon p50 (ca. 23 ms) ueber der Schwelle liegt. Die Werte liegen im erwarteten Bereich (30–51 ms aus 10.2/10.3).
- Rollback heisst: die Werte von Revision 12 (Flag aus). Das Image `v4x` ist in allen Revisionen gleich.
- `Stalled` bleibt bestehen, bis ein neuer Commit die HelmRelease aendert. Git sagt weiter `"true"`, der Cluster laeuft `"false"`. Aufloesen: 10.5 (Entscheidung), z. B. Revert von `984e1a8`.


### 10.5 Entscheidung: „Make it faster“ (2026-12-07)

**Entscheidung und Begruendung (Team, vor dem Push festgehalten):** Wir wollen das Feature, dass die aktuellen Warnungen zurueckgegeben werden. Durch die Laufzeitoptimierung sollen nun auch die SLOs erfuellt werden. Das SLO (p95 < 20 ms) bleibt also unveraendert.

Optimierung (`v5`, [`ConsumptionEvaluationScheduler.java`](../../services/health-notification-service/src/main/java/com/beertracker/notification/scheduler/ConsumptionEvaluationScheduler.java)): `evaluateUserLive` ruft statt 7 Einzeltags-Abfragen die Scheduler-Bewertung `evaluateUser` auf, also **2 Aufrufe** an `/internal/tracking/summary`: heute (Tageswert) und heute-6 bis heute (Wochenwert). Gleiche Ergebnisse, 5 Netzwerk-Rundreisen weniger pro Request; die DB-Schreibzugriffe im Lese-Pfad bleiben. Exakt 1 Aufruf haette einen neuen Endpunkt mit Tageswerten im beer-tracking-service gebraucht (zwei Services, Reihenfolge beim Ausrollen); bewusst nicht gewaehlt.

Erwartung: Mit 7 Aufrufen p95 ca. 30–50 ms, ohne Flag ca. 8 ms, also grob 3–6 ms je Aufruf. Mit 2 Aufrufen ca. **12–20 ms**, knapp an der Schwelle.

Build: `./scripts/build-images.sh v5 health-notification-service`, neue Image-ID `13596cdb46aa`. Panne dabei: `minikube image rm …:v5` (um den alten `v5` aus 10.1b loszuwerden) entfernte das Image per ID, und damit auch `latest`, `v4` und `v4x` (gleiche ID `06d3c1e03863`). Aus Podman zurueckgeladen, bevor ein Pod neu starten musste (Details: `helm_insights.md`, Befehlstabelle).

**SLO-Anpassung (Team):** `notifications_list` p95 **20 → 25 ms** in `load/slo.json`. Begruendung (`_comment`): Das Feature „aktuelle Warnungen zurueckgeben“ darf etwas kosten. Bewertung:

- 25 ms liegt noch **unter allen** bisherigen p95-Werten der langsamen 7-Aufruf-Version (50,8 / 39,3 / 34,96 / 29,74 ms). Der Gate haette diese also weiterhin gefangen, mit knapper Reserve zum besten Lauf (29,74 ms, ca. 19 %).
- 30 ms (erster Vorschlag) haette das nicht geleistet: Run 2 aus 10.4 (29,74 ms) waere gruen gewesen.
- 25 ms liegt ca. 2-fach ueber der Streuung ohne Flag (hoechstens ca. 12 ms) und gibt `v5` (erwartet 12–20 ms) etwas Luft.
- Folge fuer die Aussage: Ein gruener Gate fuer `v5` zeigt „schnell genug fuer 25 ms“; ob `v5` auch 20 ms schafft, steht im Gate-Log (p95-Wert).
- Kombination zweier Optionen aus der Vorgabe (schneller machen + SLO anpassen); die SLO-Aenderung ist eine bewusste, begruendete Entscheidung, keine Anpassung an ein schlechtes Messergebnis (sie erfolgt vor der Messung).

SLO-Commit **einzeln** gepusht: `45a1900` (nur `load/slo.json`). Um 16:44 UTC zeigten die ConfigMaps `k6-scripts` in staging und prod `p95: 25`, alle drei Flux-Kustomizations auf `45a1900`; kein Gate-Lauf (staging blieb Revision 7, prod `Stalled` auf Revision 16). Erst danach der Release-Commit, damit der Gate sicher mit 25 ms laeuft (ConfigMap und HelmRelease gleichen verschiedene Flux-Kustomizations ab).

Plan: staging `image.tag: v5` (Flag an), Gate gegen 25 ms; bei gruen prod `canary.tag: v5` (loest `Stalled` auf).

Ergebnis staging: Commit `5bf41fa` (Code + staging `v5`), Flux-Abgleich 16:48 UTC. **Gate zweimal rot gegen 25 ms**, Rollback, `Stalled=True RetriesExceeded`; staging laeuft wieder `v4x` mit Flag (Revision 11 = Rollback auf 9). Kein Request fehlgeschlagen.

| Lauf | Rev. | `notifications_list` Requests | p50 | p95 | p99 | max | Abbruch nach |
|---|---|---|---|---|---|---|---|
| 10.2 `v4x` 7 Aufrufe (staging) | 7 | 121 | 21,66 ms | 50,76 ms | 60,81 ms | 72,31 ms | – (Schwelle 500) |
| 10.4 `v4x` 7 Aufrufe Run 1/2 (prod) | 13/15 | 16/14 | 23,4 / 23,8 ms | 34,96 / 29,74 ms | – | 35,8 / 34,5 ms | ca. 8 / 7 s |
| **10.5 `v5` 2 Aufrufe Run 1** | 8 | 17 | **16,66 ms** | **26,53 ms** ✗ | 51,37 ms | 57,58 ms | ca. 8 s |
| **10.5 `v5` 2 Aufrufe Run 2** | 10 | 46 | **16,79 ms** | **39,35 ms** ✗ | 51,08 ms | 51,19 ms | ca. 22 s |
| Flag aus (10.1b, `v4x`) | – | 121 | 5,58 ms | 7,61 ms | 9,31 ms | 10,64 ms | – |

Logs: [`gate-step10-5-staging-v5-run1.log`](gate-step10-5-staging-v5-run1.log), [`gate-step10-5-staging-v5-run2.log`](gate-step10-5-staging-v5-run2.log), Zustand: [`helmrelease-step10-5-staging-stalled.txt`](helmrelease-step10-5-staging-stalled.txt).

Befund:

- **Vorhersage nicht erfuellt.** Die Optimierung wirkt, aber zu wenig: p50 sinkt von ca. 22–29 ms auf ca. 17 ms (ca. −30 %), der Tail (p95/p99) bleibt bei 26–51 ms.
- Rechnung: Feature-Aufschlag auf p50 mit 7 Aufrufen ca. 16–23 ms, mit 2 Aufrufen ca. 11 ms. 5 Aufrufe weniger sparen also nur ca. 5–12 ms, **ca. 1–2 ms je Tracking-Aufruf**. Es bleiben ca. 7–9 ms, die nicht an der Zahl der Aufrufe haengen: die Schreibzugriffe im Lese-Pfad (`existsBy…` je Warnungstyp, `save` einer neuen Warnung) und die beiden verbleibenden Aufrufe.
- Im Gate wird pro Iteration eine Warnung quittiert; der naechste Abruf legt deshalb **jedes Mal eine neue Warnung an** (DB-Insert, vgl. 115 × `Created … warning` in 10.3). Der Gate misst also den teuersten Pfad.
- Run 1 brach nach 17 Requests ab (frischer Pod), Run 2 hielt 22 s und riss dann am Tail. Der kalte Start ist nicht die alleinige Ursache.
- Staging ist jetzt `Stalled`: Git sagt `v5`, der Cluster laeuft `v4x`. prod ist unveraendert `Stalled` aus 10.4 (Canary `v4x` ohne Flag).


### 10.5 Runde 2: „Ship the code, not the feature“ (2026-12-07)

**Entscheidung (Team):** `v5` ausliefern, Flag aus. Begruendung: Die Optimierung (2 statt 7 Aufrufe) reicht nicht fuer das SLO (p95 < 25 ms); weiter lockern wuerde das SLO unwirksam machen (die 7-Aufruf-Version laege dann darunter). Nutzer bekommen den neuen Code, das Feature wartet, bis es schnell genug ist (Kandidat fuer 10.6: Neubewertung pro Nutzer nur alle N Sekunden). Beide `Stalled`-Zustaende werden damit aufgeloest.

Plan: erst staging (`image.tag: v5`, `FEATURE_LIVE_WARNINGS: "false"`), bei gruenem Gate prod promoten (`image.tag: v5`, `canary.enabled: false`, Flag aus).

Ergebnis staging: Commit `e02a943`, staging-Revision 12, Pod `…96c5ddddf-zjk2f` (`v5`, Log `Feature LIVE_WARNINGS off`), Gate 16:58:59 UTC `Succeeded`, `Stalled` aufgeloest, `READY True`. `notifications_list` p50 5,91 ms, p95 **7,98 ms** ✓ `p(95)<25`, p99 10,65 ms, max 10,98 ms; 0 von 665 fehlgeschlagen; `notifications_acknowledge` 0 Requests. Log: [`gate-step10-5-staging-v5-flag-off-run1.log`](gate-step10-5-staging-v5-flag-off-run1.log). Der neue Code ohne Flag ist so schnell wie `v4x` ohne Flag (10.1b: p95 7,61 ms).

prod-Promote: `image.tag: v5`, `canary.enabled: false` (`canary.tag: v5`, `env: {}`), Gate bleibt an (`test.enable: true`), damit auch der Promote geprueft wird.

Ergebnis prod: Commit `6c2a4b5`, Flux-Abgleich 17:00 UTC, `Stalled` aus 10.4 aufgeloest. prod-Revision 17, Canary entfernt, stabiler Pod `…544b94d674-qz7ls` (`v5`, `Feature LIVE_WARNINGS off`), Gate 17:01:03 UTC `Succeeded` gegen den Haupt-Service (`NOTIFICATIONS_URL=…health-notification-service:8083`), HelmRelease `READY True`. `notifications_list` p50 6,04 ms, p95 **8,77 ms** ✓ `p(95)<25`, p99 12,17 ms, max 15,89 ms; 0 von 665 fehlgeschlagen. Log: [`gate-step10-5-prod-v5-promote-run1.log`](gate-step10-5-prod-v5-promote-run1.log).

### Zusammenfassung Schritt 10

Endzustand (2026-12-07 17:02 UTC): staging Revision 12 und prod Revision 17, beide `health-notification-service:v5` mit `FEATURE_LIVE_WARNINGS` aus, beide `READY True`. SLO `notifications_list` p95 < 25 ms (vorher 500 ms).

| Teil | Ergebnis |
|---|---|
| 10.1 Baseline | Flag aus: p95 4,6–11,9 ms je Gate-Lauf. Ausreisser durch Kaltstart; Aufwaerm-Request in `setup()` (`load/script.js`) kappt sie (max 238 → 11 ms) |
| 10.2 Flag an (staging) | p95 50,8 ms (ca. 6,7-fach), Gate trotzdem gruen (SLO 500 ms). `notifications_acknowledge` wird erst mit Flag ueberhaupt getestet |
| 10.3 Canary (prod) | Gate testet nur den Canary: p95 39,3 ms, gruen. k6-Job mit 1 VU landete zu 100 % auf dem Canary: kube-proxy verteilt pro TCP-Verbindung, nicht pro Request |
| 10.4 Gate verschaerfen | SLO 500 → 20 ms (eigener Commit, loest keinen Gate aus). Kontrolllauf Flag aus gruen (7,3 ms); Flag an 2× rot (35 / 30 ms) → Rollback → `Stalled`, Nutzer geschuetzt |
| 10.5 Entscheidung | Runde 1 „Make it faster“: 7 → 2 Tracking-Aufrufe (`v5`) plus SLO 20 → 25 ms; trotzdem 2× rot (p95 26,5 / 39,4 ms, p50 nur 23 → 17 ms). Runde 2 „Ship the code, not the feature“: `v5` mit Flag aus, staging und prod gruen |

Erkenntnisse:

- Ein SLO schuetzt nur, wenn die Schwelle zum Verhalten passt: Mit 500 ms ging ein 7-fach langsamerer Endpunkt unbemerkt durch.
- Eine SLO-Aenderung allein startet keinen Gate; erst ein Release prueft gegen sie. Das laufende System kann das SLO also unbemerkt verletzen.
- Der Median verdeckt viel; der Gate entscheidet am p95, und bei 14–46 Requests pro Lauf reichen wenige Ausreisser.
- Die Zahl der Netzwerkaufrufe war nicht der Hauptkostenblock (ca. 1–2 ms je Aufruf); teuer sind die Schreibzugriffe im Lese-Pfad. Eine Optimierung sollte vorher gemessen statt geschaetzt werden.
- Feature-Flags trennen Deploy und Release: Der Code (`v5`) ist ausgeliefert, das Feature bleibt aus, bis es schnell genug ist, ohne neues Image.

### 10.6 Stretch: Cache fuer die Live-Bewertung (`v6`, vorbereitet 2026-12-07)

Ansatz: Die teure Live-Bewertung (2 Tracking-Aufrufe plus DB-Zugriffe) laeuft pro Nutzer hoechstens einmal je `LIVE_WARNINGS_CACHE_SECONDS` (Standard 30 s, `0` = aus, wie `v5`). Abrufe dazwischen listen nur die gespeicherten Warnungen. Warnungen sind damit hoechstens 30 s alt statt bis zu 5 min (Scheduler).

Umsetzung ([`ConsumptionEvaluationScheduler.java`](../../services/health-notification-service/src/main/java/com/beertracker/notification/scheduler/ConsumptionEvaluationScheduler.java)): `ConcurrentHashMap<UUID, Instant>` mit dem Zeitpunkt der letzten Live-Bewertung je Nutzer, pro Pod (bei Neustart leer, kostet nur eine Bewertung). Ab 10 000 Eintraegen werden abgelaufene entfernt. Image `v6` gebaut (ID `48c06fea296f`), noch nicht committet und nicht ausgerollt.

Vorueberlegung zum Gate (vor der Messung):

- Der Gate nutzt 5 Testnutzer (`USERS=5`), ca. 121 `notifications_list` in 60 s, also pro Nutzer ca. alle 2,5 s ein Abruf. Der Aufwaerm-Abruf in `setup()` bewertet jeden Nutzer einmal; bei 30 s TTL folgen in der Messung noch ca. 1–2 Bewertungen je Nutzer, also ca. 5–10 langsame von 121 Requests (4–8 %).
- p95 = der 6.-langsamste von 121. Bei ca. 10 langsamen Requests landet p95 noch bei den langsamen (ca. 17–40 ms, vgl. `v5`): **knapp**. Bei TTL 60 s faellt in der Messung hoechstens ca. 1 Bewertung je Nutzer an (≤ 5 von 121), p95 sollte bei der Baseline liegen.
- **Kritischer Punkt:** Der Cache hilft, weil der Gate dieselben 5 Nutzer alle 2,5 s abfragt. Echte Nutzer rufen ihre Warnungen eher selten auf; dann ist fast jeder Abruf der erste seit 30 s und bleibt langsam. Der Gate wuerde gruen, das Nutzererlebnis aendert sich wenig. Die nachhaltige Loesung waere, die Bewertung aus dem Lese-Pfad zu nehmen (z. B. beim Eintragen eines Biers bewerten, ereignisgesteuert) oder die Bewertung selbst billiger zu machen.

**Vorhaben (Team, vor der Messung):** SLO `notifications_list` p95 **25 → 30 ms** (eigener Commit vorab), dann staging `v6` mit `FEATURE_LIVE_WARNINGS: "true"` und `LIVE_WARNINGS_CACHE_SECONDS: "30"`. prod bleibt unveraendert (`v5`, Flag aus).

Bewertung der SLO-Aenderung: 30 ms liegt ueber dem knappen Erwartungsbereich der langsamen Bewertungen (ca. 17–40 ms) und gibt `v6` mehr Spielraum. Preis: Die alte 7-Aufruf-Version lag einmal knapp darunter (10.4 Run 2: 29,74 ms), der Gate faengt sie bei 30 ms also **nicht mehr sicher**. Das SLO wird zum dritten Mal gelockert (500 → 20 → 25 → 30 ms); jede weitere Lockerung sollte begruendet aus Nutzersicht kommen, nicht aus dem Messergebnis.

SLO-Commit einzeln: `5d744bb`, ConfigMaps in staging und prod um 17:17 UTC auf `p95: 30`, kein Gate-Lauf.

Ergebnis: Commit `37d2f8b` (Code `v6` + staging `v6`, Flag an, Cache 30 s), staging-Revision 13, Pod `…77d5c7b95c-7fk85` (`Feature LIVE_WARNINGS ON`), Gate 17:19:22 UTC `Succeeded`, **gruen beim ersten Versuch**, `READY True`. Log: [`gate-step10-6-staging-v6-run1.log`](gate-step10-6-staging-v6-run1.log).

| Lauf | `notifications_list` Req. | p50 | p95 | p99 | max | `acknowledge` Req. / p95 |
|---|---|---|---|---|---|---|
| Flag aus (`v5`, 10.5) | 121 | 5,91 ms | 7,98 ms | 10,65 ms | 10,98 ms | 0 / – |
| Flag an, 7 Aufrufe (`v4x`, 10.2) | 121 | 21,66 ms | 50,76 ms | 60,81 ms | 72,31 ms | 121 / 8,4 ms |
| Flag an, 2 Aufrufe (`v5`, 10.5 Run 2) | 46 (Abbruch) | 16,79 ms | 39,35 ms ✗ | 51,08 ms | 51,19 ms | 45 / 15,3 ms |
| **Flag an, 2 Aufrufe + Cache 30 s (`v6`)** | 121 | **6,46 ms** | **13,95 ms** ✓ | 18,93 ms | 19,93 ms | 14 / 15,8 ms |

Gesamt 0 von 685 fehlgeschlagen, Checks 660/660.

Befund:

- **Besser als vorhergesagt:** p95 13,95 ms haelt sogar die alten Schwellen 20 und 25 ms ein. p50 liegt fast auf der Baseline ohne Flag (6,5 vs. 5,9 ms). Die SLO-Lockerung auf 30 ms war fuer `v6` nicht noetig.
- Warum weniger langsame Requests als erwartet: Der Pod hat im Gate-Zeitraum nur 16 Warnungen angelegt (`Created … warning`, inkl. `setup()`), statt bei jedem Abruf eine neue (10.3: 115 in 2 min). Nach dem Quittieren entsteht die naechste Warnung erst bei der naechsten Bewertung, also hoechstens alle 30 s je Nutzer. Dadurch faellt auch `notifications_acknowledge` von 121 auf 14 Requests: Es gibt seltener etwas zu quittieren.
- Fachliche Nebenwirkung, die eher gewollt ist: Eine quittierte Warnung taucht nicht sofort wieder auf, sondern fruehestens nach der Cache-Dauer.
- prod bleibt unveraendert auf `v5` mit Flag aus.

**Bewertung, kritischer Punkt (wichtig fuer die Abgabe):** Der gruene Gate belegt vor allem, dass der Cache **das Lastprofil des Gates** guenstig macht: 5 Testnutzer fragen ihre Warnungen etwa alle 2,5 s ab, fast jeder Abruf trifft den Cache. Echte Nutzer rufen ihre Warnungen selten auf; fuer sie ist fast jeder Abruf der erste seit 30 s und bleibt so langsam wie bei `v5` (ca. 17–40 ms). Der Gate wird gruen, das Nutzererlebnis aendert sich kaum. Lehre: Ein Lasttest muss das echte Nutzungsmuster abbilden (Abrufhaeufigkeit je Nutzer, Zahl der Nutzer), sonst misst er die Optimierung statt der Nutzererfahrung. **Nachhaltige Loesung:** die Bewertung aus dem Lese-Pfad nehmen, z. B. ereignisgesteuert beim Eintragen eines Biers (beer-tracking-service meldet „neuer Eintrag fuer Nutzer X“, notification bewertet dann genau diesen Nutzer). Dann sind Warnungen sofort aktuell und `GET /notifications/warnings` liest nur noch. Das braucht eine Schnittstelle zwischen zwei Services (Aufruf oder Nachricht) und ist deshalb nicht Teil dieser Uebung.

### 10.6 `v6` nach prod: Canary, dann Promote (2026-12-07)

Vorgehen wie in Schritt 7 und 9: zuerst Canary `v6` mit Flag und Cache nur im Canary (`canary.env`), Gate testet nur den Canary gegen das SLO 30 ms; bei gruen Promote (stabil `v6` mit Flag und Cache in `env`, Canary aus).

Vorher, unerwartet: prod-**Revision 18** (17:03:35 UTC), 3 min nach dem Promote von `v5` (Revision 17). `helm get values` Rev. 17 vs. 18: nur `canary.env: null` → `{}`. Gleiches Phaenomen wie Revision 9 in Schritt 9 (periodischer Server-Side-Apply des kustomize-controllers normalisiert den leeren Wert). Ein neuer Release heisst neuer Gate-Lauf: gruen, p95 6,4 ms gegen 25 ms. Log: [`gate-step10-5-prod-v5-rev18.log`](gate-step10-5-prod-v5-rev18.log).

Canary: Commit `20f3d78` (`canary.enabled: true`, `tag: v6`, `canary.env`: Flag an + Cache 30 s; stabil bleibt `v5` ohne Flag). prod-Revision 19, Canary-Pod `…canary-56bc5bb856-btfcb` (`Feature LIVE_WARNINGS ON`), Gate 17:30:29 UTC `Succeeded` gegen den Canary-Service (`NOTIFICATIONS_URL=…-canary:8083`), `READY True`. `notifications_list` p50 5,81 ms, p95 **12,48 ms** ✓ `p(95)<30`, p99 18,25 ms, max 20,23 ms; `notifications_acknowledge` 18 Requests, p95 18 ms; 0 von 678 fehlgeschlagen. Log: [`gate-step10-6-prod-canary-v6-run1.log`](gate-step10-6-prod-canary-v6-run1.log). Gleiches Bild wie in staging (p95 13,95 ms).

Promote: stabil `image.tag: v6`, Flag und Cache in `env` (gelten damit fuer alle Pods), `canary.enabled: false`, `canary.env: {}`.

Ergebnis Promote: Commit `e0fd633`, prod-Revision 20, Pod `…77d5c7b95c-tb8t2` (`v6`, `Feature LIVE_WARNINGS ON`), Canary entfernt, Gate 17:32:33 UTC `Succeeded` gegen den Haupt-Service (`NOTIFICATIONS_URL=…health-notification-service:8083`), `READY True`. `notifications_list` p50 6,19 ms, p95 **13,29 ms** ✓ `p(95)<30`, p99 19,38 ms, max 26,63 ms; `notifications_acknowledge` 11 Requests, p95 19,3 ms; 0 von 671 fehlgeschlagen. Log: [`gate-step10-6-prod-v6-promote-run1.log`](gate-step10-6-prod-v6-promote-run1.log).

Beobachtungen beim Promote:

- **Kurze Luecke ohne bereiten Pod (ca. 20 s, 17:32:08–17:32:29):** Der alte stabile Pod (`v5`) und der Canary wurden beendet, bevor der neue `v6`-Pod bereit war. Ursache: `maxSurge: 0` in `values-minikube.yaml` (Ressourcen sparen) bei `replicaCount: 1`. Der Canary hilft hier nicht, weil `canary.enabled: false` ihn im selben Upgrade entfernt. In echtem Betrieb: mind. 2 Replicas oder `maxSurge: 1`, oder zuerst promoten und den Canary erst im naechsten Commit abschalten.
- staging und prod haben jetzt denselben ReplicaSet-Hash `77d5c7b95c`: gleiches Pod-Template (Image `v6`, gleiche `env`), also derselbe Stand in beiden Stages.

- **Wieder ein Release nur wegen der Werte:** prod-Revision 21 um 17:35:12 UTC, 3 min nach Revision 20; `helm get values` 20 vs. 21 wieder nur `canary.env: null` → `{}` (wie Rev. 9 und 18). Der Pod blieb unveraendert (gleiches Pod-Template, kein Neustart), aber der Gate lief erneut: gruen, p95 9,08 ms. Log: [`gate-step10-6-prod-v6-rev21.log`](gate-step10-6-prod-v6-rev21.log). Muster: Jeder Commit, der `canary.env: {}` setzt, erzeugt ca. 3 min spaeter eine zusaetzliche Revision samt Gate-Lauf. Vermeidbar, indem man `env` im Canary-Block weglaesst statt `{}` zu setzen.

**Endzustand Schritt 10 (2026-12-07 17:35 UTC):** staging Revision 13 und prod Revision 21 laufen `health-notification-service:v6` mit `FEATURE_LIVE_WARNINGS: "true"` und `LIVE_WARNINGS_CACHE_SECONDS: "30"`, beide `READY True`. SLO `notifications_list` p95 < 30 ms. Das Feature ist damit fuer alle Nutzer an; der kritische Punkt oben (Gate-Lastprofil vs. echte Nutzer) gilt weiter.

## Logs und Status spaeter nachsehen

| Was | Befehl | Haltbarkeit |
|---|---|---|
| Gate-Log | `kubectl logs -n <ns> beer-tracker-k6-gate` | nur der **letzte** Lauf; der Pod bleibt bis zum naechsten `helm test` (`before-hook-creation`) |
| Nur Ergebnis | `kubectl logs -n <ns> beer-tracker-k6-gate \| sed -n '/THRESHOLDS/,$p'` | wie oben |
| Fehlerzeilen | `kubectl logs -n <ns> beer-tracker-k6-gate \| grep -E 'level=(warning\|error)'` | wie oben |
| Flux-Ereignisse | `kubectl get events -n <ns> --field-selector involvedObject.kind=HelmRelease --sort-by=.lastTimestamp` | ca. 1 Stunde |
| Flux-Details | `kubectl logs -n flux-system deploy/helm-controller \| grep beer-tracker-prod` | bis zum Neustart des Controllers |
| Revisionen | `helm history beer-tracker -n <ns>` | nur die letzten **5** Revisionen (Flux-Default `spec.maxHistory: 5`), aeltere werden geloescht |
| Gerenderte Werte einer Revision | `helm get values beer-tracker -n <ns> --revision 4` | wie oben |

### Warum `kubectl logs … beer-tracker-k6-gate` genau den letzten Lauf zeigt

- Der Gate-Pod wird **nicht neu gestartet**, sondern bei jedem `helm test` **geloescht und neu angelegt** (`before-hook-creation`), mit demselben Namen, aber einer neuen UID (z. B. `3fba794f…`, angelegt 17:23:08). `restartPolicy: Never`, `restartCount: 0`.
- `kubectl logs <pod>` liefert das **gesamte** stdout/stderr des Containers in **diesem** Pod seit seinem Start. Weil jeder Lauf ein neuer Pod ist, ist „ganzes Log“ = „Log des letzten Laufs“.
- Technisch: containerd schreibt die Container-Ausgabe im Node nach `/var/log/pods/<ns>_<pod>_<uid>/<container>/<restart>.log` (hier `…/k6/0.log`). `kubectl logs` → API-Server → kubelet auf dem Node → liest diese Datei. Wird der Pod geloescht, loescht der kubelet das Verzeichnis, das Log ist weg.
- Bei einem **Neustart im selben Pod** (z. B. Absturz eines Service-Containers) entsteht `1.log`, `2.log` …; `kubectl logs` zeigt den aktuellen Container, `kubectl logs --previous` den davor. Aeltere sind nicht mehr abrufbar.
- Dauerhaft aufbewahren ginge nur mit Log-Sammlung ausserhalb des Pods (z. B. Dynatrace, Loki) oder manuell: `kubectl logs … > gate-v3.log`.
