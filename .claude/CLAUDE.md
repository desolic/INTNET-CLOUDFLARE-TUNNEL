# INTNET-CLOUDFLARE-TUNNEL

## Arbeitsregeln (Stand 23.12.2026)

Gilt für jede Änderung in diesem Repo. Der Block steht wortgleich in allen Repos
und wird nur zentral geändert.

- Autor und Committer: Desolic Digital Media
  <29438240+desolic-it@users.noreply.github.com>, im Klon gesetzt mit
  `git config user.name` und `git config user.email`. Commits unsigniert
  (`git config commit.gpgsign false`), Zeitzone Europe/Berlin.
- Commit-Nachricht: Betreff und Text auf Deutsch, keine weiteren Zeilen.
- Branches: `intnet/<thema>` mit sprechendem Thema, ohne Zufallsteil. Ein vom
  Inhaber oder im Auftrag genannter Branch geht vor. Nie selbst mergen. Kein
  erzwungener Push, außer der Inhaber gibt ihn frei oder ein Auftrag schreibt
  ihn vor. Auf main/master nur pushen, wenn der Inhaber es für das Repo freigibt.
- PR-Texte: Änderung, Belege, Prüfergebnis, sonst nichts. Gibt ein Auftrag den
  PR-Text vor, gilt der Auftrag.
- Pull Requests werden als Entwurf angelegt. PR-Text-Änderungen, Kommentare,
  Reviews, Releases und Tags nur auf Ansage des Inhabers.
- Commits, PR-Texte, Code und Doku enthalten nur Projektbezogenes, keine
  absoluten Pfade außerhalb des Repos.
- Projektdoku ist die Datei mit diesem Block (Websites: `.quelle/CLAUDE.md`).
  Dorthin kommt, was neben dem Code anfällt: Beschreibung, Fakten,
  Entscheidungen, Offenes, Changelog. Jede Änderung am Repo bringt ihren
  Eintrag im selben Commit mit. Fakten nur belegt, mit Quelle und Prüfdatum;
  Unbelegtes als unbelegt kennzeichnen.
- Nicht in die Doku: Zugangsdaten, personenbezogene Daten, interne Adressen,
  offene Sicherheitslücken. In öffentlichen Repos auch nichts aus privaten Repos.
- Vor jedem Push: `git fetch origin '+refs/heads/*:refs/remotes/origin/*'`,
  dann zeigt `git log --format='%an <%ae> %ad | %cn <%ce> %cd' HEAD --not --remotes`
  nur Name und Adresse oben und +0100/+0200, und keine dieser Commits trägt eine
  Signatur (`git cat-file commit <sha>` ohne Zeile `gpgsig`).

## Projekt

Geteilter Cloudflare Tunnel als eigenständiges Compose-Projekt auf einer
Synology-NAS. Ein `cloudflared`-Container ist der einzige Eingang für alle
angeschlossenen Anwendungen auf demselben Host. Das Repo enthält nur
Konfiguration und Anleitung, das Image kommt fertig von Docker Hub.

- Projektkennung: DESOLIC-IT PROJECT 587U46. Früherer Name:
  CLOUDFLARE-TUNNEL-V1 (geändert in `326be21`).
- Für eigene Apps, die aus dem Internet erreichbar sein sollen, ohne
  Portfreigabe am Router und ohne Host-Port.
- Status: erste Installation über den Container Manager ist erfolgt (`79cb4f2`).
- Zusammenspiel: [INTNET-URL-SYSTEM](https://github.com/desolic/INTNET-URL-SYSTEM)
  hängt am Netz `cloudflare-tunnel` und braucht dieses Projekt. Seine README
  nennt es noch CLOUDFLARE-TUNNEL-V1.

## Aufbau

| Datei | Inhalt |
|---|---|
| `docker-compose.yml` | Dienst `cloudflared`, Limits, Logging, beide Netze |
| `.env.example` | Vorlage für die einzige Variable, `CF_TUNNEL_TOKEN` |
| `README.md` | Konfiguration, App anschließen, Start per SSH |
| `INSTALL.md` | Installation und Update im Container Manager, Fehlerbilder |
| `SECURITY.md` | Sicherheitsrichtlinie, siehe Offen |

1. Compose gibt `CF_TUNNEL_TOKEN` als `TUNNEL_TOKEN` an den Container. Fehlt die
   Variable, bricht Compose vor dem Start ab.
2. Compose legt die Netze `cloudflare-tunnel` (`internal: true`) und `egress`
   an.
3. `cloudflared` baut über `egress` ausgehende Verbindungen zu Cloudflare auf.
4. Anfragen kommen durch den Tunnel. `cloudflared` reicht sie im Netz
   `cloudflare-tunnel` an `http://<container-name>:<port>` weiter.

Schnittstellen: das Netz `cloudflare-tunnel` für App-Projekte
(`external: true`), der Tunnel-Token und das Routing im Cloudflare-Dashboard.
Bedienung: README und INSTALL.md.

## Fakten

Alle Angaben geprüft am 23.12.2026.

| Komponente | Stand | Fundstelle |
|---|---|---|
| Image | `cloudflare/cloudflared:2026.11.2`, erschienen 23.11.2026, für amd64 und arm64 | `docker-compose.yml`, [Docker Hub](https://hub.docker.com/r/cloudflare/cloudflared/tags?name=2026.11.2) |
| Basis im Image | distroless `base-debian13:nonroot`, UID/GID 65532 | [Dockerfile](https://github.com/cloudflare/cloudflared/blob/2026.11.2/Dockerfile) |
| Voraussetzung | DSM 7.2 oder neuer mit Container Manager | `INSTALL.md` |

Anlass für den Sprung auf 2026.11.2:

- Cloudflare erfuhr am 19.10.2026 gegen 17:00 UTC, dass die privaten Schlüssel
  von acht eMudhra-Zwischenzertifikaten kompromittiert sind. Die Schlüssel sind
  schwach, Angreifer können damit Zertifikate für beliebige Domains fälschen und
  Server nachahmen. Das korrigierte `cloudflared` erschien am 20.10.2026 um
  09:15 UTC. Vorgabe an Kunden: auf 2026.10.2 heben, bei Containern das
  korrigierte Image neu ausrollen
  ([Cloudflare-Blog, 20.10.2026](https://blog.cloudflare.com/emudhra-certificate-compromise/)).
- 2026.10.2 wechselt auf Go 1.27.3
  ([Release Notes](https://github.com/cloudflare/cloudflared/blob/master/RELEASE_NOTES)).
  Damit gebaute Programme lehnen Zertifikate ab, die von diesen
  Zwischenzertifikaten stammen ([Go-Blog](https://go.dev/blog/emudhra-incident)).
  2026.11.2 enthält das und spätere Korrekturen.

Tunnel und `cloudflared`:

- Eine Instanz hält vier ausgehende Verbindungen zu mindestens zwei
  Rechenzentren, Zielport 7844. Je Tunnel sind bis zu 25 Instanzen möglich
  ([Konfiguration](https://developers.cloudflare.com/tunnel/configuration/)).
- Übertragen wird per QUIC (UDP), ersatzweise per HTTP/2
  ([Parameter](https://developers.cloudflare.com/tunnel/reference/run-parameters/)).
- Ein Tunnel trägt rund 5.000 bis 10.000 veröffentlichte Anwendungen
  ([Routing](https://developers.cloudflare.com/tunnel/concepts/routing/)).
- Ein Update startet `cloudflared` neu und unterbricht laufenden Verkehr. Mit
  Load Balancer oder zweiter Instanz geht es ohne Ausfall. WebSocket- und
  SSH-Verbindungen brechen beim Abschalten der alten Instanz trotzdem ab ([Update](https://developers.cloudflare.com/tunnel/guides/update-cloudflared/)).
- Cloudflare unterstützt Versionen, die höchstens ein Jahr älter sind als die
  neueste ([Downloads](https://developers.cloudflare.com/tunnel/downloads/)).
- Das Image setzt seit 2026.10.6 selbst `NO_AUTOUPDATE=true` (Release Notes,
  Dockerfile). `--no-autoupdate` in der Compose-Datei bewirkt dasselbe.
- „Healthy“ gilt nur für die Strecke zu Cloudflare, nicht für die App dahinter.
  „Inactive“ heißt noch nie verbunden, „Down“ nicht mehr verbunden
  ([Status](https://developers.cloudflare.com/tunnel/observability/)).
- Nicht dekodierbarer Token: `cloudflared` endet laut [Quelltext](https://github.com/cloudflare/cloudflared/blob/2026.11.2/cmd/cloudflared/tunnel/subcommands.go)
  mit `Provided Tunnel token is not valid.` INSTALL.md beschreibt dagegen einen
  laufenden Container. Nicht nachgestellt.
- Nach einem Tokenwechsel bleiben bestehende Verbindungen aktiv, bis sie
  getrennt werden oder `cloudflared` neu startet
  ([Token](https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/)).
- Seit 20.02.2026 gibt es die Tunnelverwaltung auch im Haupt-Dashboard unter
  Networking → Tunnels, im Zero-Trust-Dashboard steht sie unter Networks →
  Connectors ([Changelog](https://developers.cloudflare.com/tunnel/platform/changelog/)).
  Der Public Hostname heißt im Haupt-Dashboard „Published application“
  ([Anleitung](https://developers.cloudflare.com/tunnel/get-started/)).

Docker:

- `internal: true` erzeugt ein nach außen isoliertes Netz
  ([Netze](https://docs.docker.com/reference/compose-file/networks/)). In selbst
  angelegten Bridge-Netzen finden sich Container über ihren Namen
  ([Bridge](https://docs.docker.com/engine/network/drivers/bridge/)).
- `cpus` entspricht einer CFS-Quota. `cpu_shares` ist ein Gewicht (Standard
  1024) und wirkt nur bei knapper CPU
  ([Ressourcen](https://docs.docker.com/engine/containers/resource_constraints/)).
  Die eigene Synology lehnte `cpus` ab (`eee8a0c`, `79cb4f2`). Dass das für
  Synology-Kernel allgemein gilt, ist unbelegt: Eine Herstellerquelle fehlt.

## Entscheidungen

| Entscheidung | Grund | Beleg |
|---|---|---|
| Ein Tunnel je Host für alle Apps | genau ein Eingang | `513cbaf`, `79cb4f2` |
| Zwei Netze, nur `cloudflared` hängt an beiden | Apps haben keinen direkten Weg ins Internet | `513cbaf` |
| Routing nur im Dashboard | Grund nicht belegt | `513cbaf` |
| Auto-Updater aus (Image gepinnt seit `513cbaf`) | Der Updater kann das Programm im Image nicht ersetzen; gelänge es, wäre der Pin umgangen | `1ee99ce` |
| `mem_limit` 256 statt 128 MB | QUIC-Puffer wachsen mit den gleichzeitigen Verbindungen; ein OOM-Abbruch ergäbe eine Neustartschleife | `1ee99ce` |
| Log auf 3 × 10 MB begrenzt | Jede Neuverbindung wird geloggt, und [`json-file`](https://docs.docker.com/engine/logging/drivers/json-file/) hat keine eigene Obergrenze | `1ee99ce` |
| `cpu_shares: 512` statt `cpus: 0.5` | Der Docker-Daemon lehnte den Container mit `cpus` ab | `eee8a0c` |
| Containername `intnet-cloudflare-tunnel` | gleicht dem Projektnamen auf der NAS | `eee8a0c` |
| Eigene Anleitung für den Container Manager | Die erste Installation lief über diesen Weg, die README beschrieb nur SSH | `79cb4f2` |

## Gleichlauf

- Version: `image:` in `docker-compose.yml`, README („Sicherheitsmerkmale“) und
  die Fakten hier.
- Netzname `cloudflare-tunnel`: Compose-Datei, README, INSTALL.md und jedes
  App-Projekt, das ihn als `external: true` einbindet.
- `CF_TUNNEL_TOKEN`: Compose-Datei, `.env.example`, README. INSTALL.md zitiert
  die Zeile `TUNNEL_TOKEN: …` im Wortlaut.
- Containername: Compose-Datei und Projektname in INSTALL.md.
- Limits, Loggröße: Compose-Datei, README. `--no-autoupdate`: auch INSTALL.md.

## Prüfen

Tests und CI gibt es nicht. Vor dem Commit:

```sh
CF_TUNNEL_TOKEN=x docker compose config
grep -n 'cloudflared:20[0-9]' docker-compose.yml README.md .claude/CLAUDE.md
```

Der erste Befehl läuft fehlerfrei durch, ohne Variable und `.env` bricht er ab.
Der zweite zeigt überall dieselbe Version. Vor einem Versionswechsel auf Docker
Hub prüfen, ob es den Tag gibt. Nach dem Ausrollen: INSTALL.md, Schritt 3.

## Offen

- `SECURITY.md` ist die unausgefüllte Vorlage. Die Versionstabelle passt nicht
  zum Projekt, ein Meldeweg fehlt (`4de5530`).
- README, INSTALL.md und ein Kommentar in der Compose-Datei nennen noch den
  alten Menüweg „Networks → Tunnels → Public Hostname“ (siehe Fakten).

## Changelog

Datum ist der Tag, an dem die Änderung auf `main` kam, beim obersten Eintrag
der Tag des Commits.

- 23.12.2026: Projektdoku und Arbeitsregeln angelegt.
- 03.12.2026, cloudflared 2026.11.2: von 2026.7.3 angehoben wegen der
  eMudhra-Zertifikate. INSTALL.md: Neustart allein behält das alte Image,
  Version im Dashboard prüfen, Neuerstellen trennt kurz (`f4e5923`).
- 28.10.2026: Projekt in der README umbenannt, Kennung 587U46 eingetragen
  (`326be21`, `c74f853`). `SECURITY.md` angelegt (`4de5530`).
- 27.10.2026: `cpus` durch `cpu_shares` ersetzt, Container von `cloudflared` in
  `intnet-cloudflare-tunnel` umbenannt (`eee8a0c`). INSTALL.md mit Fehlerbildern
  angelegt (`79cb4f2`, `8babd7b`).
- 10.08.2026, cloudflared 2026.7.3: von 2026.5.2 angehoben, Auto-Updater aus,
  Log begrenzt, `mem_limit` von 128 auf 256 MB (`1ee99ce`).
- 08.08.2026, cloudflared 2026.5.2: erste Fassung mit Compose-Datei, zwei Netzen
  und README (`513cbaf`).
