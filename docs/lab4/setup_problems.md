# Setup-Probleme Lab 4

## 1. minikube startet nach Devcontainer-Reboot nicht (stale Boot-ID)

### Problem

Nach einem Neustart des Devcontainers bzw. von WSL2 brach `devcontainer-minikube-start --memory=6144` sofort ab:

```
💣  "sudo -n -k podman version --format {{.Version}}" exit status 125: Error: current system boot ID differs from cached boot ID; an unhandled reboot has occurred. Please delete directories "/run/containers/storage" and "/run/libpod" and re-run Podman
❌  Exiting due to MK_USAGE: Ensure your Podman is running and is healthy.
```

### Ursache

Podman legt seinen Laufzeit-Zustand (Locks, Container-State, Netzwerk-State) unter `/run` ab und merkt sich dort die Boot-ID des Systems. Wird der Devcontainer neu gestartet, ohne dass minikube bzw. Podman vorher sauber beendet wurde, bleibt dieser Zustand liegen. Beim naechsten Aufruf erkennt Podman, dass die Boot-ID nicht mehr stimmt, und verweigert **alle** Befehle. minikube (Podman-Treiber) ruft intern `podman version` auf und meldet deshalb nur "Podman not healthy".

Dasselbe Problem ist bereits in Lab 1 bei `podman compose up` aufgetreten (siehe `docs/lab1/setup_insights.md`).

### Loesung

Den veralteten Laufzeit-Zustand loeschen (nur temporaere Dateien; Images, Volumes und Container-Definitionen bleiben erhalten) und minikube erneut starten:

```bash
rm -rf /run/libpod /run/containers/storage /run/containers/networks
podman version            # muss wieder eine Version ausgeben
devcontainer-minikube-start --memory=6144
kubectl get nodes         # minikube   Ready
```

minikube verwendet das bestehende Profil weiter, der Cluster-Zustand (Deployments, Ingress usw.) bleibt erhalten. Die einmalige Warnung `Refreshing volume minikube: acquiring lock 0 for volume minikube: file exists` ist harmlos.

**Praevention:** Vor einem Rebuild/Neustart des Devcontainers `minikube stop` ausfuehren.

---

## 2. DNS im minikube-Cluster schlaegt sporadisch fehl

### Problem

Aus dem Devcontainer heraus funktionierte der Internetzugriff, im minikube-Node schlug dagegen etwa jeder zweite Aufruf fehl:

```
$ for i in 1 2 3 4 5; do minikube ssh -- curl -sSI --max-time 10 https://github.com | head -1; done
curl: (28) Resolving timed out after 10000 milliseconds
HTTP/2 200
curl: (28) Resolving timed out after 10000 milliseconds
HTTP/2 200
curl: (28) Resolving timed out after 10000 milliseconds
```

Folge: Image-Pulls und andere Zugriffe aus dem Cluster sind unzuverlaessig bzw. haengen.

### Ursache

Die DNS-Kette sieht so aus:

```
Pod / minikube-Node  →  aardvark-dns (192.168.49.1, Podman-Netz "minikube")  →  WSL-DNS-Proxy 10.255.255.254  →  Internet
```

Der WSL-DNS-Proxy `10.255.255.254` (WSL-DNS-Tunneling) beantwortet **A-Anfragen (IPv4) sofort, AAAA-Anfragen (IPv6) aber gar nicht oder erst nach mehreren Sekunden**. Gemessen mit direkten DNS-Abfragen fuer `github.com`:

| DNS-Server | A | AAAA |
|---|---|---|
| `10.255.255.254` (WSL-Proxy) | ~18 ms | 2x Timeout (4 s), 1x 3182 ms |
| `1.1.1.1` | ~35 ms | ~30 ms |
| `8.8.8.8` | ~40 ms | ~30 ms |

Programme wie `curl` fragen immer A **und** AAAA ab und warten auf beide Antworten. Haengt die AAAA-Antwort, laeuft die Namensaufloesung in den Timeout. Auch im Devcontainer selbst ist das sichtbar: `getent ahosts github.com` braucht 5–11 s, `getent ahostsv4 github.com` (nur IPv4) dagegen ~20 ms. Dass `curl` im Devcontainer trotzdem funktionierte, war nur Zufall bzw. laengeren Timeouts geschuldet.

### Loesung

Dem Podman-Netz `minikube` werden eigene Upstream-DNS-Server zugewiesen. aardvark-dns leitet Anfragen aus diesem Netz dann direkt an `1.1.1.1` / `8.8.8.8` statt an den WSL-Proxy weiter:

```bash
podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8
podman network inspect minikube --format '{{.NetworkDNSServers}}'   # [1.1.1.1 8.8.8.8]
```

Verifikation:

```bash
# aus dem minikube-Node: 5/5 erfolgreich
for i in 1 2 3 4 5; do minikube ssh -- curl -sSI --max-time 10 https://github.com | head -1; done

# aus einem Pod: 3/3 erfolgreich
kubectl run dnstest --rm -i --restart=Never --image=busybox:1.36 -- \
  sh -c 'for i in 1 2 3; do nslookup github.com >/dev/null && echo ok || echo FAIL; done'
```

Hinweise:

- Die Einstellung ist im Podman-Netz gespeichert und uebersteht Reboots. Nach `minikube delete` wird das Netz neu angelegt, der Befehl muss dann wiederholt werden.
- Rueckgaengig machen: `podman network update minikube --dns-drop 1.1.1.1 --dns-drop 8.8.8.8`
- In Netzen, die oeffentliche DNS-Server sperren (z.B. ggf. FH-Netz), funktioniert dieser Fix nicht.
- **Alternative auf Windows-Seite:** In `%UserProfile%\.wslconfig` unter `[wsl2]` `dnsTunneling=false` setzen und `wsl --shutdown` ausfuehren. Das behebt die Ursache fuer WSL insgesamt (auch die langsame Aufloesung im Devcontainer), muss aber von jeder Person lokal gemacht werden.
- **Umgesetzt (bestaetigt 2026-12-07):** `%UserProfile%\.wslconfig` enthaelt `[wsl2]` mit `networkingMode=mirrored` und `dnsTunneling=false`. Seitdem zeigt `/etc/resolv.conf` im Devcontainer den Router (z. B. `192.168.178.1`) statt `10.255.255.254`. Der Podman-Netz-Fix bleibt aktiv, ist damit aber vermutlich nur noch Absicherung; nach einem `minikube delete` vor dem Weglassen mit dem `dnstest`-Pod pruefen. Hintergrund: Bei `networkingMode=mirrored` teilt WSL die Netzwerkschnittstellen von Windows; mit `dnsTunneling=false` uebernimmt WSL dann die DNS-Server von Windows (hier den Router) direkt, statt Anfragen ueber den WSL-internen Proxy zu tunneln.
- **Test 2026-12-07: Der Windows-Fix reicht allein.** Podman-Fix kurz entfernt (`--dns-drop`, Netz zeigte `[]`), dann aus einem Wegwerf-Container im Netz `minikube` (gleicher Weg ueber aardvark-dns `192.168.49.1` wie der minikube-Node) je 3x A und AAAA fuer `github.com`, `registry-1.docker.io`, `ghcr.io` abgefragt: **18/18 ok in 0,53 s gesamt** (mit Fix: 0,57 s). Im Devcontainer `getent ahosts github.com` 4–24 ms (frueher 5–11 s). Danach Podman-Fix wieder gesetzt (`[1.1.1.1 8.8.8.8]`). Testbefehl:

  ```bash
  podman run --rm --network minikube docker.io/library/busybox:1.36 sh -c \
    'for h in github.com registry-1.docker.io ghcr.io; do for t in A AAAA; do
       timeout 6 nslookup -type=$t $h >/dev/null 2>&1 && echo "$h $t ok" || echo "$h $t FAIL"; done; done'
  ```

  Folgerung: Nach einem `minikube delete` ist der Podman-Fix nicht mehr noetig, solange `dnsTunneling=false` gesetzt ist. Vorteil des Windows-Fixes: Er nutzt die DNS-Server von Windows (Router bzw. Netz-DNS) und funktioniert damit auch in Netzen, die oeffentliche DNS-Server wie `1.1.1.1` sperren; der Podman-Fix tut das nicht. Nicht getestet: die Kette ueber CoreDNS im laufenden Cluster (minikube war gestoppt); sie endet aber am selben aardvark-dns.

### Zusammenfassung

| | Vorher | Nachher |
|---|---|---|
| Upstream-DNS fuer Netz `minikube` | WSL-Proxy `10.255.255.254` | `1.1.1.1`, `8.8.8.8` |
| AAAA-Anfragen | Timeout / > 3 s | ~30 ms |
| `curl` aus minikube-Node | ~50 % Fehler | 100 % erfolgreich |

## 3. Clean setup nach Netzwerkfehlern

Wegen der zahlreichen Netzwerk- und weiteren Setup-Fehlern habe ich die Umgebung neu und sauber eingerichtet. Dabei bin ich in dieser Reihenfolge vorgegangen:

1. Podman von Version 5 auf Version 6 aktualisieren.
2. WSL unter Windows aktualisieren.
3. Podman in WSL neu einrichten.

## 4. minikube erreicht den Node nicht ueber den veroeffentlichten SSH-Port

### Problem

`devcontainer-minikube-start --memory=6144` legt Netzwerk, Volume und Node-Container an. minikube erreicht den Node danach jedoch nicht per SSH und bricht nach sechs Minuten mit `create host timed out` ab. Beim automatischen zweiten Versuch scheitert der Start zusaetzlich daran, dass das Volume `minikube` bereits existiert.

### Diagnose

Getestet im Devcontainer mit Podman 6.2.0 und minikube 1.38.1:

- Podman ist rootful (`podman info` meldet `false`), Cgroup und Healthcheck-Runner sind in Ordnung; ein verschachtelter Alpine-Container startet erfolgreich.
- Der minikube-Node-Container laeuft. Im Container ist `ssh.service` aktiv und `sshd` lauscht auf `0.0.0.0:22`.
- Podman meldet fuer den SSH-Port die Weiterleitung `127.0.0.1:38479`, aber der Verbindungsversuch vom Devcontainer zu `127.0.0.1:38479` wird abgelehnt.
- Der direkte Verbindungsversuch vom Devcontainer zu `192.168.49.2:22` ist erfolgreich.

Damit liegt der Fehler nicht beim SSH-Dienst im Node, sondern sehr wahrscheinlich bei der Portweiterleitung zum Loopback des Devcontainers. `podman port` zeigt die konfigurierte Weiterleitung an, beweist aber nicht, dass sie erreichbar ist.

Die Meldung `Error downloading kic artifacts: not yet implemented` ist nicht der Abbruchgrund: minikube protokolliert anschliessend `Successfully downloaded all kic artifacts`. Auch Speicherlimit und Plattenplatz waren bei den Messungen unauffaellig.

### Ursache

In [`.devcontainer/containers.conf`](../../.devcontainer/containers.conf) war `firewall_driver = "none"` gesetzt. Damit richtet Netavark keine Firewall-/NAT-Regeln ein, und auf `127.0.0.1` veroeffentlichte Ports werden nicht an den Container weitergeleitet. Der zwischenzeitlich probierte Workaround `firewall_driver = "iptables"` funktioniert mit Netavark 2.x nicht mehr: das iptables-Backend wurde entfernt, jeder Container in einem eigenen Netz scheitert dann mit `netavark: Must provide a valid firewall backend, got iptables`.

Gegenprobe am 2026-11-27 (Podman 6.2.0, Netavark 2.1.0, WSL2-Kernel 6.18) mit einem Test-Container in eigenem Netz und `-p 127.0.0.1::8000`:

| `firewall_driver` | Zugriff ueber `127.0.0.1:<port>` |
|---|---|
| `none` | keine Antwort |
| `iptables` | Container startet nicht |
| `nftables` | HTTP 200 |

Der fruehere Grund fuer `none` (nftables-Fehler bei verschachteltem Podman unter WSL2) trat mit dem aktuellen WSL-Kernel nicht mehr auf.

### Loesung

1. In `.devcontainer/containers.conf` `firewall_driver = "nftables"` setzen. Sofort wirksam ohne Rebuild: `cp -f .devcontainer/containers.conf /etc/containers/containers.conf` (der Rebuild uebernimmt die Datei dauerhaft ins Image).
2. Alten Cluster entfernen und neu starten: `minikube delete`, dann `devcontainer-minikube-start`. Nach einem Devcontainer-Rebuild ist das ohnehin noetig, weil die Podman-Netzdefinitionen (`/etc/containers/networks`) nicht in einem Volume liegen: der alte Node-Container verweist dann auf das nicht mehr vorhandene Netz `minikube`.
3. DNS-Fix aus Abschnitt 2 erneut anwenden (`podman network update minikube --dns-add 1.1.1.1 --dns-add 8.8.8.8`).

Verifikation (2026-11-27, alles erfolgreich):

```bash
P=$(podman port minikube 22/tcp); timeout 5 bash -c "head -c 20 < /dev/tcp/${P%:*}/${P#*:}"   # SSH-2.0-OpenSSH_...
kubectl get nodes                                                                             # minikube Ready
for i in 1 2 3 4 5; do minikube ssh -- curl -sSI --max-time 10 https://github.com | head -1; done   # 5x HTTP/2 200
```

Nach einem fehlgeschlagenen Start entfernt minikube den Node-Container. Deshalb liefern `minikube status` und `minikube logs` danach `no such container`; die Node-Logs muessen waehrend des Starts direkt mit Podman erfasst werden.

---

Erkenntnisse und Laufzeiten aus dem anschliessenden Lab-4-Setup: [`setup_insights.md`](setup_insights.md).
