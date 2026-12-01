# Setup-Erkenntnisse Lab 4

Erkenntnisse, Laufzeiten und offene Punkte beim Durchfuehren der Schritte 1–4 der Lab-4-Anleitung, nachdem die Netzwerkprobleme behoben waren. Probleme mit Ursache und Loesung stehen in [`setup_problems.md`](setup_problems.md).

Stand 2026-11-27. Anleitung: [`docs/lab-4-student-guide.md`](../lab-4-student-guide.md).

## Erkenntnisse

**Speicher-Variante vor dem Cluster-Start festlegen.** `free -g` im Devcontainer zeigt `Mem: total 15`, also Variante A (beide Stages, `--memory=6144`). Ein Cluster, der ohne `--memory` gestartet wurde, hat 4096 MiB (Default von `devcontainer-minikube-start`). Die Groesse laesst sich nicht nachtraeglich aendern: `minikube start --memory=…` auf einem bestehenden Cluster behaelt still die alte Groesse. Nur `minikube delete` und Neustart helfen. Pruefen:

```bash
podman inspect minikube --format '{{.HostConfig.Memory}}'   # 6442450944 = 6 GiB (Variante A)
```

**DNS-Fix gehoert zwischen Cluster-Start und `setup-gitops.sh`.** Die Anleitung erwaehnt ihn nicht. Nach jedem `minikube delete` wird das Podman-Netz `minikube` neu angelegt und der Fix aus Abschnitt 2 in [`setup_problems.md`](setup_problems.md) ist weg. Er muss vor `setup-gitops.sh` gesetzt sein, weil Flux und die Pods danach Images und Charts aus dem Internet laden.

**Fork-Pruefung (Schritt 1) geht auch ohne Browser.** Ein Fork eines oeffentlichen Repos ist auf GitHub immer oeffentlich; die Sichtbarkeit laesst sich nicht aendern. Pruefen, ob Flux anonym lesen kann und ob der Fork auf dem Stand des Kurs-Repos ist:

```bash
GIT_TERMINAL_PROMPT=0 git -c credential.helper= ls-remote https://github.com/<user>/fhlva-aidlc-app.git refs/heads/main
curl -s https://api.github.com/repos/<user>/fhlva-aidlc-app | grep -E '"(private|fork)"'
curl -s "https://api.github.com/repos/michael-krieger/fhlva-aidlc-app/compare/main...<user>:fhlva-aidlc-app:main" | grep -E '"(status|ahead_by|behind_by)"'
```

Ergebnis am 2026-11-27: `private: false`, `behind_by: 0`, `ahead_by: 4` (eigene Commits). „Sync fork“ war nicht noetig.

**`setup-gitops.sh` schreibt nichts nach GitHub.** Es liest den Fork nur (kein Token, kein Push). Ausnahme ist die Fehlermeldung `branch … not found`: dann muss man den Branch selbst pushen.

**Lange Phasen in `setup-gitops.sh` sind normal.** Beim ersten Lauf laedt `mvn dependency:go-offline` in jedem Java-Image-Build die Abhaengigkeiten. Das dauert mehrere Minuten ohne Ausgabe, weil Maven mit `-q` laeuft. Pruefen, ob es wirklich weitergeht:

```bash
P=$(pgrep -f plexus-classworlds | head -1)
for i in 1 2 3; do du -s /proc/$P/root/root/.m2 | cut -f1; sleep 10; done   # muss wachsen
time getent ahosts repo.maven.apache.org                                   # sollte < 1 s sein
```

Gemessen: etwa 2 MB/s, DNS-Aufloesung 0,1 s. Die Image-Builds laufen im Standard-Podman-Netz und nutzen den WSL-DNS-Proxy (`10.255.255.254`), nicht den DNS-Fix aus Abschnitt 2 in [`setup_problems.md`](setup_problems.md). Wird `getent ahosts` hier langsam (mehrere Sekunden), ist es wieder das AAAA-Problem von dort. Dann hilft `dnsTunneling=false` in der `.wslconfig`.

## Laufzeiten und Zwischenergebnisse (erster Lauf, 2026-11-27)

Erster Lauf von `setup-gitops.sh --build-minikube-images latest` mit leerem Maven-/npm-Cache und ohne vorab geladene Images. Die Zeiten stammen aus Stichproben waehrend des Laufs (das Log hat keine Zeitstempel), sie sind also auf etwa eine Minute genau.

| Uhrzeit | Laufzeit | Phase / Zwischenergebnis |
|---|---|---|
| 13:58 | 0 min | Skript gestartet |
| 14:08 | 9 min | `auth-service` fertig (inkl. Pull der Basis-Images `maven:3.9-eclipse-temurin-21-alpine` und `eclipse-temurin:21-jre-alpine`); `beer-tracking-service` in `mvn dependency:go-offline`, Maven laedt mit etwa 2 MB/s |
| 14:16 | 18 min | 3 von 5 Images fertig, `statistics-service` in `mvn dependency:go-offline` |
| 14:23 | 25 min | alle 5 eigenen Images gebaut und in minikube geladen (`Done. In minikube: 5 image(s) with tag latest.`), danach Start von `preload-images.sh` |
| 14:28 | 29 min | `preload-images.sh`: 3 von 9 Fremd-Images geladen, etwa 1,5–2 min pro Image (Pull und `minikube image load`) |
| 14:34 | 35 min | Fremd-Images fertig; Stages `staging` und `prod` vorbereitet (Namespace, Secret, PostgreSQL); Flux v2.9.6 installiert und auf den Fork gerichtet; Skript wartet auf die HelmReleases |
| 14:34 | – | **Skript abgebrochen:** Der Ordnerwechsel in VS Code hat den Devcontainer neu gestartet (siehe unten) |
| 14:39 | – | minikube nach Abschnitt 1 in [`setup_problems.md`](setup_problems.md) neu gestartet, Cluster-Zustand vollstaendig erhalten |
| 14:42 | 44 min | beide HelmReleases `READY True` (staging inkl. erfolgreichem Helm-Test) |

Erkenntnisse daraus:

- **Image-Builds: etwa 5 min pro Java-Service.** Jeder Java-Service fuehrt `mvn dependency:go-offline` in seinem eigenen Build aus. Der Podman-Build-Cache greift nur, wenn sich `pom.xml` nicht geaendert hat. Beim ersten Lauf laedt also jeder Service seine Abhaengigkeiten neu. Das Frontend (`npm ci` + `vite build`) geht deutlich schneller.
- **Image-Groessen:** Die vier Java-Services haben je etwa 270 MB, das Frontend etwa 71 MB.
- **Fremd-Images (`preload-images.sh`):** Das sind die sieben Flux-Controller, `bitnami/postgresql:latest` und `grafana/k6:2.3.0`. Sie werden einmal in den Podman-Speicher des Devcontainers geholt (ein Volume, das `minikube delete` uebersteht) und dann per `minikube image load` ohne Netzwerk in den Node kopiert. Nach einem spaeteren `minikube delete` entfaellt damit der Download, nur das Laden bleibt.
- **`kubectl get helmreleases -A` meldet waehrend des Laufs `the server doesn't have a resource type "helmreleases"`.** Das ist kein Fehler: Den Ressourcentyp gibt es erst, wenn das Skript Flux installiert hat, also nach dem Image-Bau und dem Preload.
- **Die Schaetzung „etwa 20 min“ aus der Kursanleitung gilt hier nur fuer spaetere Laeufe.** Beim ersten Lauf auf diesem Laptop dauerten schon Image-Bau und Preload zusammen mehr als 30 min.

- **Gesamtlaufzeit erster Lauf: etwa 44 min** (inklusive etwa 5 min Unterbrechung). Davon entfielen etwa 25 min auf den Bau der eigenen Images und etwa 10 min auf den Preload der Fremd-Images.

## Devcontainer-Neustart durch Ordnerwechsel in VS Code

Wechselt man in VS Code den geoeffneten Ordner (z. B. auf `docs/lab4` und zurueck), startet VS Code den Devcontainer neu. Dabei sterben alle Prozesse im Container: laufende Skripte wie `setup-gitops.sh` und auch der minikube-Node (kube-apiserver, etcd usw.). Woran man es erkennt:

- `ps -o etime= -p 1` zeigt nur wenige Minuten Laufzeit.
- `kubectl` meldet `dial tcp 192.168.49.2:8443: i/o timeout`, `minikube status` meldet `connection refused` auf dem SSH-Port.
- `podman ps` zeigt `minikube` faelschlich noch als `Up` an (veralteter Laufzeit-Zustand unter `/run`).

Reparatur wie in Abschnitt 1 in [`setup_problems.md`](setup_problems.md), ohne `minikube delete`:

```bash
rm -rf /run/libpod /run/containers/storage /run/containers/networks
devcontainer-minikube-start --memory=6144
```

Ergebnis am 2026-11-27: Der Cluster-Zustand blieb vollstaendig erhalten: Flux, Fork-Anbindung, beide Stages, PostgreSQL, die geladenen Images, Ingress, 6 GiB Speicher und auch der DNS-Fix am Podman-Netz (`/etc/containers/networks` uebersteht einen Neustart, nur einen Rebuild nicht). Die Pods starten neu; Flux setzt die unterbrochene Helm-Installation von selbst fort. Den abgebrochenen Rest von `setup-gitops.sh` kann man von Hand nachholen:

```bash
for s in staging prod; do kubectl -n beer-tracker-$s wait helmrelease/beer-tracker --for=condition=Ready --timeout=20m; done
```

Vorbeugung: Waehrend lange Skripte laufen, den Ordner in VS Code nicht wechseln; vor einem geplanten Neustart `minikube stop`.

## Pause: herunterfahren und spaeter fortsetzen

Ziel: Cluster-Zustand behalten (Flux, Stages, Images, DNS-Fix), also **kein** `minikube delete` und **kein** „Rebuild Container“.

Herunterfahren:

```bash
git status -sb                 # alles committet und gepusht? (Git ist der Soll-Zustand)
minikube stop                  # Node-Container sauber stoppen (etcd, Volumes bleiben)
```

Danach VS Code schliessen (stoppt den Devcontainer). Optional, um RAM unter Windows freizugeben: Podman Desktop beenden bzw. in PowerShell `wsl --shutdown`.

Fortsetzen:

1. Podman Desktop starten (Podman-Machine), VS Code oeffnen, „Reopen in Container“ (nicht Rebuild).
2. Im Devcontainer-Terminal:

```bash
rm -rf /run/libpod /run/containers/storage /run/containers/networks   # veralteten Laufzeit-Zustand entfernen (harmlos, wenn keiner da ist)
devcontainer-minikube-start --memory=6144
kubectl get nodes                                   # Ready
kubectl get helmreleases -A                         # nach 1–3 min beide READY True
```

Die Pods starten neu (Java-Services ~1–2 min). Flux holt Git und gleicht ab; Commits aus der Pause werden dabei ausgerollt. Der DNS-Fix am Podman-Netz bleibt bei einem Neustart erhalten. Nur nach Rebuild oder `minikube delete` ist die volle Reihenfolge unten noetig.

## Reihenfolge, die funktioniert hat (Variante A)

```bash
minikube delete
devcontainer-minikube-start --memory=6144
podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8
minikube addons enable ingress
kubectl get nodes                                        # Ready
ls .env secrets/auth-rs256-private-key.pem               # beide vorhanden
./scripts/setup-gitops.sh --build-minikube-images latest
```

## Offen

- [x] `setup-gitops.sh` abgeschlossen (2026-11-27, 14:42): `kubectl get helmreleases -A` zeigt fuer `beer-tracker-staging` und `beer-tracker-prod` `READY True`. Die Abschlussmeldung `GitOps setup complete` fehlt, weil das Skript durch den Devcontainer-Neustart abgebrochen und der letzte Warte-Schritt von Hand nachgeholt wurde.
- [ ] Danach **kein** `minikube delete` mehr bis zum Lab; dort geht es mit Schritt 5 der Anleitung weiter.
- [ ] Beim naechsten Devcontainer-Rebuild pruefen, ob `firewall_driver = "nftables"` ohne manuelles Kopieren aus dem Image wirkt (`grep firewall_driver /etc/containers/containers.conf`). Achtung: Ein Rebuild verlangt wieder `minikube delete` (Abschnitt 4 in [`setup_problems.md`](setup_problems.md)) und damit Schritte 3–4 neu (etwa 5 min, Images bleiben im Cache).
- [ ] Optional: DNS-Fix in `devcontainer-minikube-start` einbauen, damit er nach `minikube delete` nicht vergessen wird.
