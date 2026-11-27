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
