# Helm, Flux & Co. – Zusammenhaenge in Lab 4

Lernnotizen aus Lab 4 (Stages, Gate und Canary mit Flux). Wird laufend ergaenzt. Setup-Probleme stehen in [`setup_problems.md`](setup_problems.md), der Setup-Verlauf in [`setup_insights.md`](setup_insights.md), der Verlauf der Uebungsschritte in [`exercise_insights.md`](exercise_insights.md).

## 1. Die Werkzeuge und ihre Rolle

| Werkzeug | Grundsaetzlich | In diesem Projekt |
|---|---|---|
| **kubectl** | Client fuer die Kubernetes-API: Ressourcen abfragen (`get`, `describe`, `logs`, `events`) und aendern (`apply`, `edit`, `delete`) | Fast nur zum **Beobachten**. Stages nicht per `kubectl` aendern: Flux ueberschreibt das. Ausnahmen: `port-forward`, Testpods |
| **Podman** | Container-Engine (Docker-Alternative): Images bauen, Container starten. Keine VM, Container teilen sich den Kernel | Laeuft **verschachtelt** im Devcontainer. Baut die Service-Images (`build-images.sh`) und ist der minikube-Treiber: Der Kubernetes-Node ist selbst ein Podman-Container |
| **minikube** | Lokaler Ein-Node-Kubernetes-Cluster | Node-Container mit containerd als Runtime; eigener Image-Speicher, getrennt von Podman |
| **Helm** | Paketmanager fuer Kubernetes: **Chart** = Templates + Standardwerte. Rendert, installiert, upgradet, testet, rollt zurueck; jede Installation ist ein **Release** mit Revisionen | Umbrella-Chart `charts/beer-tracker` (ein Release pro Stage). Wird nur zum Nachsehen direkt aufgerufen; installiert wird ueber Flux |
| **Flux** | GitOps-Operator **im Cluster**: zieht den Soll-Zustand aus Git (*pull*) und gleicht den Cluster laufend daran an | Liest den Fork (nur lesend, kein Token) und setzt `deploy/stages/*/helmrelease.yaml` um |
| **k6** | Lasttest-Werkzeug | Laeuft als **Helm-Test** (`k6-gate`) und prueft die SLOs aus `load/slo.json` |

Verschachtelung der Umgebung:

```
Windows
 └─ WSL2-VM (Podman-Machine, Podman Desktop)
     └─ Devcontainer
         ├─ Podman (verschachtelt) ── baut Images (build-images.sh)
         └─ Container "minikube" = Kubernetes-Node
             └─ containerd → Pods (beer-tracker-staging, beer-tracker-prod, flux-system, ingress-nginx …)
```

Deshalb braucht es `minikube image load`: Podman und containerd im Node haben **getrennte Image-Speicher**.

### Namespaces

`beer-tracker-staging` und `beer-tracker-prod` sind **Kubernetes-Namespaces**, also Objekte im Cluster. `kubectl` spricht sie nur mit `-n` an. Ein Namespace ist ein Namensraum fuer Objekte: In beiden darf es ein Deployment `beer-tracker-statistics-service` und ein Release `beer-tracker` geben. Weitere Namespaces sind `flux-system`, `ingress-nginx` und `kube-system`. Angelegt hat die beiden Stage-Namespaces `setup-gitops.sh` (`kubectl create namespace`), zusammen mit Secrets und PostgreSQL. Deshalb steht in den HelmReleases `namespace.create: false`. Namespaces trennen nur Namen und Rechte, nicht Netz oder Hardware: Beide Stages laufen auf demselben Node.

### Agent, Controller, Reconcile-Schleife

**Agent** = ein Programm, das dauerhaft im Hintergrund laeuft und selbststaendig fuer einen Zustand sorgt. In Kubernetes heisst das meist **Controller** und arbeitet in einer **Reconcile-Schleife**:

```
beobachten (Ist) ──▶ mit Soll vergleichen ──▶ Unterschied? ──▶ handeln ──┐
      ▲                                                                   │
      └───────────── bei Aenderung (watch) oder nach interval ────────────┘
```

| Agent / Controller | laeuft als | Soll kommt aus | handelt durch |
|---|---|---|---|
| **kubelet** | Prozess auf jedem Node | Pods, die diesem Node zugewiesen sind | Container ueber containerd starten/stoppen, Probes |
| Deployment-/ReplicaSet-Controller | `kube-controller-manager` | `replicas`, Pod-Template | Pods anlegen/loeschen (Rolling Update) |
| source-/kustomize-/helm-controller | Pods in `flux-system` | Git, HelmRelease | Fork holen, YAMLs anwenden, `helm upgrade/test/rollback` |
| ingress-nginx-Controller | Pod in `ingress-nginx` | Ingress-Objekte | eigene nginx-Konfiguration neu laden |

Das ist der Kern von Kubernetes und GitOps: Man **beschreibt einen Soll-Zustand**, statt Befehle zu geben, und Agenten gleichen dauerhaft an. Darum macht Flux eine manuelle `kubectl`-Aenderung wieder rueckgaengig, und darum startet ein geloeschter Pod sofort neu. Gegenbeispiel: `kubectl` und `helm` (CLI) sind **keine** Agenten. Sie fuehren einen Befehl aus und beenden sich.

## 2. Der Delivery-Pfad (GitOps)

```
 git push (tag in deploy/stages/<stage>/helmrelease.yaml)
   │
   ▼
 ① source-controller      holt den Fork jede Minute (GitRepository, interval 1m)
   ▼
 ② kustomize-controller   wendet ./deploy/stages an → HelmRelease-Objekte im Cluster = Git
   ▼
 ③ helm-controller        HelmRelease geaendert → helm upgrade (neue Revision)
   │                       danach, falls test.enable: helm test (k6-gate)
   │                       Fehlschlag → helm rollback (upgrade.remediation.strategy)
   ▼
 ④ Kubernetes             Deployment-Controller tauscht Pods aus (Rolling Update)
```

- **Flux** entscheidet *wann*, *mit welchen Werten* und *was bei Fehlschlag* passiert. Der **helm-controller** enthaelt Helm als Go-Bibliothek, ruft also kein `helm`-Programm auf.
- **Helm** rendert die Templates, schickt die fertigen YAMLs an die Kubernetes-API, speichert die Revision, legt Test-Pods an und wertet deren Exit-Code aus. Helm selbst rollt nie automatisch zurueck.
- **Kubernetes** bringt die laufenden Pods auf den neuen Stand.
- `reconcileStrategy: ChartVersion`: Ein Upgrade gibt es nur bei einer geaenderten HelmRelease oder einer neuen Chart-Version (`charts/beer-tracker/Chart.yaml`), nicht bei jedem Commit.
- **Richtung immer Git → Cluster.** Flux und Helm schreiben nichts ins Repo. (`image-automation-controller` koennte Commits schreiben, hat aber keinen Schreibzugang.)

### Gate und Rollback

```
Commit ──▶ helm upgrade ──▶ Pods Ready? ──nein──▶ rollback ─┐
                               │ ja                          │
                               ▼                             │
                        helm test (k6 vs. SLOs)              │
                         │ gruen     │ rot                   │
                         ▼           └───────▶ rollback ─────┤
                    READY True                               ▼
                                         alte Version laeuft, nach Retry: Stalled,
                                         Git ≠ Cluster → Git korrigieren (revert / Fix-Commit)
```

- Ausgeloest wird der Gate durch `spec.test.enable: true` in der HelmRelease. **staging: an, prod: aus** (in Schritt 8 schaltet man ihn fuer prod ein).
- Der Gate-Pod hat `helm.sh/hook: test` (laeuft nur bei `helm test`) und `hook-delete-policy: before-hook-creation` (wird vor jedem Lauf neu angelegt). Beides sind **Annotations** direkt im Template `charts/beer-tracker/templates/tests/k6-gate.yaml`, die Helm beim Rendern auswertet. Andere Hook-Arten sind z. B. `pre-install`, `post-upgrade`.
- **Hook-Ressourcen** = Objekte, die Helm nicht dauerhaft ausrollt, sondern nur zu einem bestimmten Zeitpunkt anlegt (hier: bei `helm test`). Ihr **Manifest** liegt im Release-Secret (`sh.helm.release.v1.beer-tracker.v<n>`, Feld `hooks`), getrennt vom normalen `manifest`; daher `helm get hooks` statt `helm get manifest`. Das **laufende Objekt** (der Gate-Pod) ist ein normaler Pod. Helm verwaltet ihn aber nicht als Teil des Release: Er wird bei Upgrades nicht angepasst und bei `helm uninstall` nicht geloescht. Aufgeraeumt wird nur nach `hook-delete-policy`.
- Das Template steht in `{{- if .Values.loadTest.enabled }}`: Es wird in beiden Stages **gerendert**. Ob es **laeuft**, entscheidet `spec.test.enable` der HelmRelease. Deshalb gibt es in prod keinen `k6-gate`-Pod, solange der Gate aus ist.
- Der Gate ist ein **Last- und SLO-Test** (Antwortzeiten, Fehlerquote), kein fachlicher Test.
- Eine **CI-Pipeline mit Unit-Tests gibt es in diesem Repo nicht**. Die Dockerfiles bauen mit `-DskipTests`. Unit-Tests nur manuell: `cd services/<svc> && mvn test`.

### Pod-Austausch in staging

Deployment-Strategie aus `values-minikube.yaml`: `maxSurge: 0, maxUnavailable: 1` bei 1 Replica. Erst stoppt der alte Pod, dann startet der neue: einige Sekunden Ausfall (spart Speicher). `Startup probe failed` waehrend des Spring-Boot-Starts ist normal.

## 3. Charts und Werte

### Umbrella-Chart

`charts/beer-tracker/Chart.yaml` bindet die fuenf Service-Charts (`charts/<service>/`) als `dependencies` ein und bringt selbst nur Ingress, Namespace und den k6-Gate mit. Die ganze Anwendung ist dadurch **ein Release** mit einer Revisionsgeschichte und einem Rollback. Werte fuer ein Sub-Chart stehen im Umbrella unter dessen Namen (`statistics-service: …`).

### `Chart.yaml` vs. HelmRelease

| | `charts/beer-tracker/Chart.yaml` | `deploy/stages/<stage>/helmrelease.yaml` |
|---|---|---|
| Gehoert zu | **Helm**: Beschreibung des **Pakets** | **Flux**: Kubernetes-Objekt `kind: HelmRelease` |
| Beantwortet | **Was** ist das Chart? Name, `version`, `appVersion`, Abhaengigkeiten | **Wie** laeuft es in **dieser Stage**? Chart-Quelle, Werte, Test an/aus, Rollback, Intervall |
| Anzahl | 1 (fuer alle Stages) | 1 pro Stage |
| Aendert man, wenn … | sich Templates oder Chart-Struktur aendern | ein Release passiert (Tag, Canary, Gate) |

Ein Upgrade entsteht, wenn sich eine der beiden **Eingaben** eines Releases aendert: die **Werte** (HelmRelease) oder das **Chart**. Mit `reconcileStrategy: ChartVersion` erkennt Flux ein neues Chart nur an einer hoeheren `version` in `Chart.yaml`. Eine Template-Aenderung ohne Versionssprung rollt **nicht** aus. `beer-tracker@0.2.2+1` in den Statusmeldungen ist diese Chart-Version.

### Rendern

Templates sind Text mit Platzhaltern, z. B. `charts/statistics-service/templates/deployment.yaml`:

```yaml
image: {{ printf "%s:%s" $.Values.image.repository .tag }}
```

Rendern = Werte einsetzen → fertiges Kubernetes-YAML. Das Ergebnis geht an die Kubernetes-API und als Revision in ein Secret (`sh.helm.release.v1.<release>.v<n>`) **im Cluster**, nie in Git.

Reihenfolge der Ressourcen im Ergebnis: nach Art in fester Installationsreihenfolge (ServiceAccount → ConfigMap → Service → Deployment …), innerhalb einer Art nach Name. Schluessel innerhalb einer Ressource behalten die Template-Reihenfolge; nur per `toYaml` erzeugte Bloecke kommen alphabetisch.

### Werte-Ebenen (spaetere ueberschreiben fruehere)

| # | Datei | Beispiel `statistics-service` |
|---|---|---|
| 1 | `charts/statistics-service/values.yaml` (Sub-Chart-Defaults) | `replicaCount: 1`, `image.pullPolicy: IfNotPresent`, `canary: {enabled: false, tag: "", replicas: 1, env: {}}` |
| 2 | `charts/beer-tracker/values.yaml` (Umbrella, Abschnitt `statistics-service:`) | `replicaCount: 1`, `image.tag: "latest"` |
| 3 | `values-minikube.yaml` (Repo-Root; pro Cluster, `${CLUSTER_VALUES}`) | `image.repository: statistics-service`, `pullPolicy: Never`, `strategy …`, `env …` |
| 4 | `deploy/stages/<stage>/helmrelease.yaml` → `spec.values` | `image.tag`, `canary.*` – **das, was ein Release aendert** |

- **Ebene 3 (`values-minikube.yaml`)** beschreibt den **Cluster**, nicht die Stage: was auf minikube anders ist als auf Azure (`values-azure.yaml`). Beispiele: Images heissen kurz `statistics-service` und kommen per `pullPolicy: Never` aus dem Node statt aus einer Registry, `maxSurge: 0` wegen wenig RAM, Ingress-Klasse `nginx` ohne TLS, Datenbank- und Service-URLs. `setup-gitops.sh` setzt `${CLUSTER_VALUES}` beim Einrichten auf eine der beiden Dateien. So bleiben die HelmReleases fuer beide Cluster gleich.
- Ebenen 2 und 3 stehen in der HelmRelease unter `spec.chart.spec.valuesFiles`, Ebene 4 direkt unter `spec.values`. Flux reicht alles an Helm weiter. `spec.values` ist also keine eigene Konfiguration, sondern **die oberste Werte-Ebene fuer dasselbe Chart**.
- Nicht gesetzte Schluessel erben von der Ebene darunter. Beispiel: `replicaCount` steht nicht in der HelmRelease, also gilt `1` aus Ebene 1/2.
- Wirksame Werte ansehen: `helm get values … --all`. Ohne `--all` nur Ebene 4 (`USER-SUPPLIED VALUES`).

### Canary

Jedes Service-Chart kann neben dem stable-Deployment ein zweites Deployment `<service>-canary` betreiben.

- **Ebene 1** (`charts/<service>/values.yaml`): definiert den `canary:`-Block mit Defaults (aus) und dokumentiert ihn.
- **Ebene 4** (`deploy/stages/prod/helmrelease.yaml`): schaltet ihn pro Stage ein, z. B. `enabled: true`, `tag: v2`.
- Kurz: **Das Chart beschreibt, *wie* ein Canary neben der stable-Version laufen kann. Die HelmRelease entscheidet *ob*, mit welchem Tag und mit wie vielen Pods.** Das Verhaeltnis stable : canary ergibt sich aus `replicaCount` (Ebene 1/2) zu `canary.replicas`.
- Template (`deployment.yaml`): Bei `canary.enabled` entsteht ein zweiter „Track“. `required` bricht das Rendern ab, wenn `canary.tag` leer ist. `canary.env` wird ueber `env` gelegt, **nur fuer den Canary-Track** (Schritt 8: `canary.env.BEER_TRACKING_INTERNAL_URL` mit Port 9999 aendert nur den Canary-Pod; der stable-Pod behaelt die URL aus `values-minikube.yaml`. Ein `statistics-service.env.…` in der HelmRelease wuerde dagegen beide Tracks treffen). Pods tragen `track: stable|canary` und `app.kubernetes.io/version: <tag>`.
- `service.yaml`: Der normale Service waehlt beide Tracks (gemeinsames `app`-Label). Bei aktivem Canary gibt es zusaetzlich `<release>-<service>-canary` nur fuer `track: canary`; den testet der Gate.

**Template-Syntax kurz** (Go-Templates plus Funktionen):

| Element | Bedeutung |
|---|---|
| `{{ … }}` / `{{- … }}` / `{{ … -}}` | Template-Aktion; `-` entfernt Leerraum/Zeilenumbruch links bzw. rechts davon |
| `funktion arg1 arg2` | Funktionsaufruf: **Leerzeichen** trennen Argumente, keine Kommas, keine Klammern um die Argumente |
| `( … )` | Verschachtelung: Ergebnis eines inneren Aufrufs als **ein** Argument |
| `"name"` | String-Literal. `.Values.x` = Wert aus den Values. `dict`, `list`, `required` ohne `"…"` = **Funktionsnamen** |
| `a \| f b` | Pipe: `a` wird **letztes** Argument von `f`, also `f b a` |
| `$x := …` / `$x = …` | Variable anlegen / neu zuweisen |
| `.` und `$` | `.` = aktueller Kontext (in `range` das aktuelle Element), `$` = oberste Ebene |

| Funktion | Herkunft | Wirkung |
|---|---|---|
| `dict "k1" v1 "k2" v2` | Sprig | Map aus abwechselnd Schluessel/Wert; `dict` ohne Argumente = leere Map |
| `list a b` / `append $liste x` | Sprig | Liste; `append` gibt eine **neue** Liste zurueck (daher `$tracks = append $tracks …`) |
| `default STANDARD WERT` | Sprig | `WERT`, ausser er ist leer (nil, `""`, `0`, `false`, leere Map/Liste); dann `STANDARD`. Mit Pipe: `WERT \| default STANDARD` |
| `merge ZIEL QUELLE…` | Sprig | Schluessel aus QUELLE nur ergaenzen, wenn ZIEL sie nicht hat; aendert ZIEL |
| `deepCopy X` | Sprig | tiefe Kopie |
| `required "Meldung" WERT` | **Helm** | `WERT`, oder Abbruch des Renderns mit „Meldung“, wenn leer |
| `toYaml`, `include`, `tpl` | Helm | YAML ausgeben, benannte Templates einbinden |
| `printf`, `eq`, `and`, `range`, `if`, `with` | Go-Template | Formatierung, Vergleich, Schleife, Bedingung, Kontextwechsel |

**Sprig** ist kein Tippfehler: Es ist die Funktionsbibliothek fuer Go-Templates (Masterminds/sprig, ca. 100 Funktionen fuer Strings, Listen, Maps, Mathe, Datum), die Helm von Haus aus einbindet. Doku: https://masterminds.github.io/sprig/ und https://helm.sh/docs/chart_template_guide/function_list/.

- **Liste von dicts** = wie ein JSON-Array von Objekten: jedes dict ein Datensatz (ein Track), die Liste die Sammlung. So steht der Deployment-Block nur einmal im Template; `range` erzeugt ihn pro Track (1 oder 2).
- **Veraenderbarkeit**: Listen-Funktionen (`append`, `prepend`, `concat`) liefern eine **neue** Liste. **dicts sind veraenderbar**: `set`, `unset`, `merge` aendern das dict selbst. Deshalb `deepCopy` vor `merge`, sonst wuerde `.Values.canary.env` mitveraendert.
- Lernhilfen: Einstieg [Getting Started](https://helm.sh/docs/chart_template_guide/getting_started/), [Functions and Pipelines](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/), [Flow Control](https://helm.sh/docs/chart_template_guide/control_structures/), [Variables](https://helm.sh/docs/chart_template_guide/variables/). Fortgeschritten: [Go `text/template`](https://pkg.go.dev/text/template) (Sprache selbst), [Sprig Lists](https://masterminds.github.io/sprig/lists.html) / [Dicts](https://masterminds.github.io/sprig/dicts.html), [Helm Tips and Tricks](https://helm.sh/docs/howto/charts_tips_and_tricks/), [Debugging Templates](https://helm.sh/docs/chart_template_guide/debugging/).

**Wie der `env`-Merge im Template funktioniert** (`charts/statistics-service/templates/deployment.yaml`, Zeilen 8–12):

1. Vor dem Template hat Helm die Werte-Ebenen 1–4 schon zu **einem** `.Values` zusammengefuehrt. `.Values.env` enthaelt also die URL mit `:8082` aus `values-minikube.yaml`.
2. Zeile 8 baut eine Liste `$tracks` mit einem Eintrag (`dict`) fuer stable: `tag` = `image.tag`, `replicas` = `replicaCount`, `env` = `.Values.env` unveraendert.
3. Zeile 10 haengt bei `canary.enabled` einen zweiten Eintrag an, mit `env` = `merge (deepCopy canary.env) env`.
   - Sprig-`merge $ziel $quelle`: Schluessel aus `$quelle` werden nur ergaenzt, wenn `$ziel` sie **noch nicht hat**. Das **erste** Argument gewinnt. Hier also: Canary-Werte gewinnen, fehlende Variablen kommen aus `env`.
   - `merge` veraendert sein erstes Argument. `deepCopy` sorgt dafuer, dass `.Values.canary.env` selbst unberuehrt bleibt. `| default dict` verhindert einen Fehler, wenn `env` leer ist.
4. `range $tracks` (Zeile 12) erzeugt pro Eintrag ein Deployment. Innerhalb der Schleife ist `.` der Track-Eintrag (`.env`, `.tag`, `.suffix`), `$` die oberste Ebene (`$.Values`, `$.Release`). Die Zeilen 56–62 schreiben `.env` als `env:`-Liste, mit `range` ueber ein dict alphabetisch sortiert.

Lokal gerendert fuer Schritt 8: stable `BEER_TRACKING_INTERNAL_URL=…:8082`, canary `…:9999`, die anderen drei Variablen in beiden gleich. `env` hat zudem Vorrang vor `envFrom` (ConfigMap, Secret) bei gleichem Namen.

| Phase | Aenderung in der HelmRelease |
|---|---|
| **start** | `canary.enabled: true`, `canary.tag: <neu>` |
| **promote** | `image.tag: <neu>` und `canary.enabled: false` – **in einem Commit** |
| **abort** | `canary.enabled: false` oder `git revert` des Start-Commits |

Traffic-Anteil ≈ `canary.replicas : replicaCount` (1 : 1 ≈ 50 %). Nur ungefaehr, weil der Kubernetes-Service Verbindungen einfach auf alle passenden Pods verteilt; eine echte Gewichtung gibt es nicht.

**Feinere Canaries** (z. B. 5 %, automatisch steigend) brauchen gewichtetes Routing: ein Service-Mesh (Istio, Linkerd) oder Ingress-Gewichtung (z. B. ingress-nginx `canary-weight`). Der GitOps-Weg mit Flux und Helm bleibt dabei. Dazu kommt ein Progressive-Delivery-Controller, der Gewichte schrittweise erhoeht, Metriken auswertet und selbst zurueckrollt: **Flagger** (aus dem Flux-Projekt) oder **Argo Rollouts**. In Git steht dann nur noch die neue Version; den Ablauf steuert der Controller.

**Verteilung pro Verbindung, nicht pro Request** (gemessen in 10.3): kube-proxy waehlt den Pod beim Aufbau einer TCP-Verbindung. Ein Client mit Keep-Alive (k6 mit 1 VU, ein Browser, ein Service mit Connection-Pool) bleibt fuer alle Requests auf demselben Pod. Das 1 : 1-Verhaeltnis gilt also nur bei vielen Verbindungen.

### Feature-Flags: „Ship the code, not the feature“

Ein Feature-Flag ist eine Konfiguration (hier eine Umgebungsvariable), die zur Laufzeit entscheidet, ob ein Codepfad aktiv ist. Damit lassen sich zwei Dinge trennen, die sonst gemeinsam passieren:

| | **Deploy** (Code ausliefern) | **Release** (Feature einschalten) |
|---|---|---|
| Was passiert | neues Image laeuft in prod | Nutzer sehen das neue Verhalten |
| Wie (Lab 4) | `image.tag: v5` | `env: FEATURE_LIVE_WARNINGS: "true"` |
| Rueckweg | Rollback auf das alte Image (neuer Pod, Gate) | Flag auf `"false"` oder entfernen; kein neues Image |
| Entscheidet | Technik: laeuft der Code stabil? | Produkt/Team: ist das Feature gut und schnell genug? |

„Ship the code, not the feature“: den neuen Code ausliefern, das neue Verhalten aber ausgeschaltet lassen. Im Lab (10.5): `v5` (Optimierung 7 → 2 Aufrufe) war mit Flag noch zu langsam fuer das SLO. Statt `v5` zurueckzuhalten, lief es mit Flag aus nach staging und prod (Gate gruen, p95 ca. 8 ms, weil der Feature-Pfad schlaeft). In 10.6 kam danach nur noch `v6` mit Flag an dazu.

Wie das Flag im Code und Chart wirkt:

- Code: `@Value("${FEATURE_LIVE_WARNINGS:false}") boolean liveWarnings` (Standard aus), im Controller `if (liveWarnings) evaluator.evaluateUserLive(userId);`. Beim Start loggt der Pod `Feature LIVE_WARNINGS ON/off`; so laesst sich der Zustand pruefen.
- Chart: `env` (alle Pods) bzw. `canary.env` (nur Canary, ueber `env` gemergt). Damit kann das Feature auch nur fuer den Canary-Anteil an sein.
- Eine `env`-Aenderung aendert das Pod-Template: neuer Pod, neue Helm-Revision, neuer Gate-Lauf. Das Flag wird also genauso durch den Gate geprueft wie ein neues Image.

Vorteile:

- Der Code laeuft frueh unter echter Last und Konfiguration in prod, auch wenn der neue Pfad noch aus ist.
- Kleine Schritte: Spaeter muss nur noch das Flag (oder eine kleine Korrektur) kommen.
- Kein langlebiger Feature-Branch: Der Code liegt auf `main` und wird mit ausgeliefert (Trunk-Based Development).
- Abschalten ohne Build und ohne Image-Rollback, falls das Feature in prod Probleme macht.

Kosten:

- Zwei Codepfade (`if (flag) … else …`), die beide getestet werden muessen.
- Alte Flags sind technische Schuld: Ist ein Feature fertig und dauerhaft an, gehoert das Flag wieder aus dem Code.
- Flags in Umgebungsvariablen brauchen einen Pod-Neustart. Feature-Flag-Dienste (z. B. LaunchDarkly, Unleash, OpenFeature-Anbieter) schalten zur Laufzeit und pro Nutzergruppe, sind aber ein zusaetzliches System.

Die anderen Optionen aus der Vorgabe zu Schritt 10.5 zum Vergleich: SLO aendern (Feature ist die Latenz wert), schneller machen (neuer Build), nur im Canary lassen (Teil der Nutzer, waehrend man entscheidet).

### YAML-Detail: `""`, `v2`, `"latest"`

- `tag: ""` ist ein **leerer String**: „kein Tag gesetzt“. Mit `enabled: true` scheitert das Rendern am `required`.
- `tag: v2` und `tag: "v2"` sind **beide Strings**. Anfuehrungszeichen sind nur noetig, wenn YAML den Wert sonst anders deuten wuerde.
- Fallen: `tag: 1.10` wird zur Zahl `1.1`, `tag: 2` zur Ganzzahl, `yes`/`no`/`on`/`off`/`true` werden je nach Parser zu Booleans. Numerisch aussehende Tags daher immer in Anfuehrungszeichen setzen.

## 4. Wichtige Befehle

### Cluster und Images

| Befehl | Zweck |
|---|---|
| `minikube status` | Laeuft der Node? `host` = Node-Container (Podman), `kubelet` = Node-Agent, der Pods startet, `apiserver` = Kubernetes-API erreichbar, `kubeconfig` = `~/.kube/config` zeigt auf den richtigen Port. Den Update-Hinweis (`minikube 1.39.0 is available`) waehrend des Labs ignorieren |
| `minikube image ls \| grep <svc>` | Welche Images (Tags) liegen im Node? |
| `minikube ssh -- sudo crictl images` | derselbe Speicher (containerd im Node), aber direkt im Node mit dem Kubernetes-Standardwerkzeug `crictl`: zeigt zusaetzlich Image-ID und Groesse, also das, was der kubelet sieht |
| `./scripts/build-images.sh <tag> <svc>` | mit Podman bauen, als `docker.io/library/<svc>:<tag>` in minikube laden (`podman build` → `podman save` → `minikube image load`). Aendert am Cluster nichts |
| `minikube image rm <name>:<tag>` | **Vorsicht:** entfernt das **Image** (per ID), nicht nur den Tag. Zeigen mehrere Tags auf dieselbe ID (z. B. `latest`, `v4`, `v4x`, alter `v5` bei unveraendertem Code), sind danach alle weg. Laufende Pods laufen weiter, aber Neustart oder Rollback scheitern mit `ErrImageNeverPull` (`pullPolicy: Never`). Passiert 2026-12-07 in 10.5; repariert mit `podman save -o x.tar <img>:latest <img>:v4 <img>:v4x` + `minikube image load x.tar`. Vorher pruefen: `minikube ssh -- sudo crictl images \| grep <svc>` (gleiche IMAGE ID?) |
| `podman images \| grep <svc>` | Images im Podman-Speicher des Devcontainers (gleiche Image-ID = identischer Inhalt) |

**`minikube image ls` vs. `crictl images` im Detail.** Es gibt nur **einen** Image-Speicher: containerd im Node (`/var/lib/containerd`, Namespace `k8s.io`).

```
Devcontainer                             Node-Container "minikube"
minikube image ls ──(ssh)──────────────▶ crictl images ──gRPC (CRI)──▶ containerd ──▶ /var/lib/containerd
                                         kubelet ───────gRPC (CRI)──▶ (derselbe Socket /run/containerd/containerd.sock)
```

- **CRI** (Container Runtime Interface) ist die Schnittstelle, ueber die der kubelet mit der Runtime spricht. `crictl` ist der Kommandozeilen-Client dafuer, ein Debug-Werkzeug **im Node**.
- `minikube image ls` ist ein **Wrapper von aussen**: Es verbindet sich per SSH mit dem Node, ruft dort das Werkzeug der jeweiligen Runtime auf (bei containerd `crictl`, bei Docker-Runtime `docker images`) und gibt eine vereinfachte Liste aus. Es funktioniert deshalb fuer jeden Treiber und jede Runtime gleich.
- Unterschied in der Ausgabe: `minikube image ls` zeigt nur **Name:Tag**. Images, die nur per Digest gezogen wurden, fehlen dort. Beispiel: der ingress-nginx-Controller (`controller:v1.14.3@sha256:…`) erscheint nur bei `crictl` mit Tag `<none>`.
- `minikube image load` ist der Gegenweg: Es kopiert das Tar per SSH in den Node und importiert es dort in containerd (`ctr -n k8s.io images import`).

Die Image-Liste von `minikube image ls` (Stand 2026-11-30) nach Herkunft:

| Gruppe | Images | Wer braucht sie |
|---|---|---|
| Kubernetes-Kern | `registry.k8s.io/kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`, `etcd`, `coredns`, `pause` | Control Plane, DNS. `pause` haelt den Netz-Namespace jedes Pods |
| minikube | `storage-provisioner`, `kindest/kindnetd` (CNI, Pod-Netz) | Volumes, Pod-Netzwerk. Zwei `kindnetd`-Versionen: die aeltere ist ein unbenutzter Rest |
| Flux | `ghcr.io/fluxcd/*-controller` | GitOps. `image-reflector`/`image-automation` sind installiert, werden im Lab aber nicht genutzt |
| App | `docker.io/library/<svc>:latest`, `statistics-service:v2` | von `build-images.sh` geladen. `docker.io/library/` ist das Standard-Praefix fuer Kurznamen |
| Abhaengigkeiten | `bitnami/postgresql`, `grafana/k6` | Datenbank, k6-Gate |

### Ingress

Kubernetes definiert nur die **API** `kind: Ingress` (Routing-Regeln: Host/Pfad → Service). Damit die Regeln wirken, braucht es einen **Ingress-Controller**, der sie liest und selbst als Reverse-Proxy arbeitet. Der ist **nicht** automatisch im Cluster.

- **Controller**: das minikube-Addon aus `minikube addons enable ingress` (Setup-Schritt). Es installiert ingress-nginx in den Namespace `ingress-nginx`: Controller-Pod plus zwei einmalige Jobs (`admission-create`/`-patch`, `Completed`), die das Zertifikat fuer den Validierungs-Webhook erzeugen. In der Cloud waere es z. B. das Azure Application Gateway.
- **Regeln**: `charts/beer-tracker/templates/ingress.yaml` im Umbrella-Chart, Klasse `nginx` aus `values-minikube.yaml` (`ingress.class`).
- Zugriff: `kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80`.

### Flux

| Befehl | Zweck |
|---|---|
| `kubectl get gitrepository,kustomizations -n flux-system` | Welchen Commit hat Flux geholt und angewendet? |
| `kubectl get helmreleases -A` | Status pro Stage (`READY`, letzte Meldung) |
| `kubectl get events -n <ns> --field-selector involvedObject.kind=HelmRelease` | Upgrade, Test, Rollback als Ereignisse |
| `kubectl get helmrelease beer-tracker -n <ns> -o yaml` | HelmRelease im Cluster (sollte Git entsprechen) |

### Helm (liest die Release-Secrets im Cluster, nicht Git und nicht die Live-Pods)

Release-bezogene Befehle (`history`, `get`, `status`, `test`, `rollback`) brauchen **Release-Name und Namespace**, weil es in staging und prod je ein Release `beer-tracker` gibt. Ohne Name: `Error: "helm history" requires 1 argument`.

| Befehl | Zweck |
|---|---|
| `helm list -A` | alle Releases in allen Namespaces |
| `helm history beer-tracker -n <ns>` | alle Revisionen mit Status (deployed / superseded / failed) |
| `helm get manifest beer-tracker -n <ns> [--revision N]` | fertig gerenderte YAMLs, die Helm ausgerollt hat |
| `helm get values beer-tracker -n <ns> [--all]` | gesetzte Werte (nur Ebene 4) bzw. alle wirksamen Werte |
| `helm get hooks beer-tracker -n <ns>` | Hook-Ressourcen, z. B. der k6-Gate |
| `helm template beer-tracker charts/beer-tracker --set <key>=<wert>` | lokal rendern, ohne zu installieren (Vorschau) |
| `kubectl get secrets -n <ns> \| grep helm.release` | die gespeicherten Revisionen selbst |

`helm get` beantwortet „Was hat Helm ausgerollt?“, `kubectl get` beantwortet „Was laeuft gerade wirklich?“.

### Pods und Rollout

| Befehl | Zweck |
|---|---|
| `kubectl get pods -n <ns> -L track,app.kubernetes.io/version` | Pods mit Track und Version als Spalten |
| `kubectl get pods -n <ns> -l app=<svc>` | nur Pods eines Services (Label-Selektor) |
| `kubectl get rs -n <ns> \| grep <svc>` | ReplicaSets: altes (0) und neues (1) nach einem Update |
| `kubectl get endpoints -n <ns> \| grep <svc>` | auf welche Pod-IPs ein Service zeigt (Canary: 2 vs. 1) |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp \| tail -20` | Ablauf eines Rollouts |
| `kubectl logs -n <ns> beer-tracker-k6-gate` | Ergebnis des Gates (SLO-Schwellen ✓/✗). `kubectl logs` zeigt immer stdout/stderr **eines** Pods, hier des Gate-Pods |
| `kubectl logs -n <ns> deploy/beer-tracker-statistics-service [-f] [--previous]` | Logs eines Services; `--previous` = Container vor dem letzten Neustart (nach Absturz) |
| `kubectl logs -n <ns> -l app=<svc> --all-containers` | Logs aller Pods eines Labels, z. B. stable und canary zusammen |
| `kubectl logs -n flux-system deploy/helm-controller` | was Flux beim Upgrade, Test, Rollback gemacht hat |
| `minikube logs` | Node-Ebene (kubelet, containerd); nur bei Cluster-Problemen |

Pod-Logs verschwinden mit dem Pod. Der Gate-Pod wird vor jedem Lauf geloescht (`before-hook-creation`), es gibt also nur die Logs des letzten Laufs. **Events** (`kubectl get events`) sind keine Logs, sondern Kubernetes-Meldungen ueber Objekte; sie werden nach etwa einer Stunde geloescht.

| Befehl | Zweck |
|---|---|
| `kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80` | App (prod) unter http://localhost:8080 |

### Beobachten

| Befehl | Zweck |
|---|---|
| `watch -d -n 2 <befehl>` | Befehl alle 2 s neu ausfuehren, Aenderungen hervorheben; Pipes in `'…'` |
| `kubectl get … -w` | bei jeder Aenderung eine neue Zeile (Verlauf statt Momentaufnahme) |

### Git

| Befehl | Zweck |
|---|---|
| `git status -sb` | kurzer Status plus Branch-Abgleich: erste Zeile `## main...origin/main [ahead 1, behind 2]` vergleicht den lokalen Branch mit seinem Upstream. `ahead n` = n lokale Commits noch nicht gepusht, `behind n` = n Commits auf dem Server noch nicht geholt. Grundlage ist der Stand vom letzten `fetch`/`pull`; `git status` fragt den Server **nicht** ab |
| `git diff` | lokale, noch nicht ge-add-ete Aenderungen pruefen |
| `git diff --staged` | was im naechsten Commit landen wuerde |
| `git show <commit>` | einen Commit samt Diff anzeigen |
| `git commit -am "…"` | **alle** geaenderten Dateien committen (Vorsicht: auch ungewollte) |
| `git add <datei> && git commit -m "…"` | nur gezielt diese Datei committen |
| `git revert --no-edit HEAD` | letzten Commit durch einen Gegen-Commit rueckgaengig machen (Weg zurueck nach `Stalled`) |
| `git revert --no-edit <commit-id>` | genau diesen Commit zuruecknehmen, egal wie viele danach kamen; nur dessen Dateien, nicht committete Aenderungen an anderen Dateien bleiben unberuehrt (Ablauf: `exercise_insights.md`, Schritt 9) |
| `git log --oneline -3` | letzte 3 Commits mit Kurz-ID, vor jedem Revert pruefen |
| `git show --stat HEAD` | welche Dateien der letzte Commit aendert |

Ein **Pull Request** ist die Anfrage, einen Branch in einen anderen (meist `main`) zu uebernehmen, mit Diff, Review und optional CI-Pruefungen vor dem Merge. In Lab 4 loest erst der Merge nach `main` das Deployment aus. Ein direkter Push auf `main` wirkt gleich, nur ohne Pruefschritt.

### Bash-Grundlagen aus `build-images.sh`

| Konstrukt | Bedeutung |
|---|---|
| `set -euo pipefail` | Abbruch bei Fehler (`-e`), bei ungesetzten Variablen (`-u`) und bei Fehlern irgendwo in einer Pipe (`pipefail`) |
| `$0`, `$1`, `$#`, `$@`, `$?` | Skriptpfad, 1. Argument, Anzahl, alle Argumente, letzter Exit-Code |
| `a \| b` | stdout von `a` → stdin von `b` (stderr nicht; dafuer `\|&`) |
| `a \|\| b` / `a && b` | `b` nur bei Fehlschlag / nur bei Erfolg von `a` (Exit-Code 0 = Erfolg) |
| `<(befehl)` | Process Substitution: Ausgabe als Pseudo-Datei (`/dev/fd/63`), z. B. `diff <(…) <(…)`. Kein `>` dahinter, das waere eine Umleitung ohne Ziel. Dahinter steckt eine **Pipe**, keine Datei (`ls -l <(true)` → `/dev/fd/63 -> pipe:[…]`). Sie lebt nur, solange der eine Befehl laeuft, kann nur einmal von vorn nach hinten gelesen werden und ist danach weg (`f=<(echo x); cat $f` → `No such file`) |
| `diff a b` vs. `git diff` | `diff`: zwei beliebige Dateien, klassisches Format (`1c1`, `<`/`>`; `-u` fuer Unified). `git diff`: Versionen im Repo, immer Unified-Format, farbig; `--no-index` fuer beliebige Dateien, `--word-diff` wortgenau |
| Unified-Format | Standardformat fuer Patches: Kopf `--- a/datei` / `+++ b/datei`, dann Bloecke (*Hunks*) mit `@@ -12,7 +12,8 @@` (alt ab Zeile 12, 7 Zeilen; neu ab Zeile 12, 8 Zeilen). Zeilen mit `-` entfernt, `+` hinzugefuegt, Leerzeichen = unveraenderter Kontext (3 Zeilen). „Unified“, weil alt und neu in **einer** Liste stehen statt getrennt. `patch` und `git apply` lesen dieses Format |
| `sed` | **s**tream **ed**itor: `s/alt/neu/`, `-n '2,13p'`, `-i` |
| `grep -n -A2 muster datei` | Treffer mit Zeilennummer plus 2 Folgezeilen |
| `trap '…' EXIT` | registriert einen Befehl, den die Shell beim **Beenden** ausfuehrt: normales Ende, `exit`, Abbruch durch `set -e`, Ctrl+C (SIGINT), `kill` (SIGTERM). Nicht bei `kill -9` (SIGKILL), das kann kein Prozess abfangen. In `build-images.sh`: `TMP="$(mktemp -d)"; trap 'rm -rf "$TMP"' EXIT` legt ein Temp-Verzeichnis fuer die `podman save`-Tars an und loescht es garantiert wieder, auch wenn der Build mittendrin scheitert. Einfache Anfuehrungszeichen: `$TMP` wird erst beim Ausfuehren eingesetzt |

## 5. Ablauf der Uebung (Stand)

| Schritt | Inhalt | Status |
|---|---|---|
| 1–4 | Fork, Devcontainer, minikube (Variante A), `setup-gitops.sh` | erledigt (2026-11-27) |
| 5 | Umsehen, App ueber Ingress oeffnen | erledigt |
| 6 | Release `statistics-service:v2` nach staging, Gate gruen (Revision 3) | erledigt (2026-11-28) |
| 7 | Canary `v2` in prod (stable `latest` + canary `v2`, ≈50:50), prod Revision 3; normaler Service 2 Endpoints, Canary-Service 1 | erledigt (2026-11-30) |
| 8 | kaputter Canary `v3`, Gate in prod an → Rollback, `Stalled` (Ablauf: `exercise_insights.md`) | erledigt (2026-12-01) |
| 9 | `git revert` (`db57a6a`, prod Revision 8, `READY True`), dann Canary promoten oder abbrechen | erledigt (2026-12-01): Revert Rev. 8, Promote `ca8c588` Rev. 10, prod laeuft `v2` |
| 10 | eigene Uebung: „slow feature“ `FEATURE_LIVE_WARNINGS` (`health-notification-service`), SLO 500 → 20 → 25 ms, Flag an → Rollback/`Stalled`, `v5` (2 statt 7 Aufrufe) noch zu langsam | erledigt (2026-12-07): „Ship the code, not the feature“, `v5` Flag aus, staging Rev. 12, prod Rev. 17 (Ablauf: `exercise_insights.md`); 10.6: `v6` (Cache 30 s) mit Feature an, Canary + Promote, staging Rev. 13, prod Rev. 21 |
| 11 | Traffic auf prod (k6-Job) | erledigt mit 10.3 (2026-12-07): 1 VU = 1 Verbindung = 1 Pod |

Beobachtungen, Zeitablaeufe und Logs der Uebungsschritte 6–9: [`exercise_insights.md`](exercise_insights.md).
