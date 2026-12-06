<!-- README.md - SuluCMS - START -->
# SuluCMS – Nginx + PHP-FPM Stack

Aufgeteilter Stack (statt FrankenPHP): **nginx** (Webserver/Traefik-Einstieg) +
**php** (PHP-FPM mit composer & npm) + **redis** + **sql** (MariaDB) +
**backup-helper** (idle, fuer das HTML-Backup).
`nginx` und `php` teilen sich das Code-Volume `volumes/html` unter `/var/www/html`.

> **Template-Hinweis:** Die `.env` enthaelt nur Platzhalter (`CHANGE_ME`, `example.com`).
> Vor dem Einsatz anpassen, Passwoerter mit `openssl rand -base64 24` erzeugen.
> Passwoerter, die je in Git lagen, gelten als kompromittiert → **rotieren**.

## Architektur-Hinweise

- Nur **nginx** hängt im `traefik_proxy_network` und ist von außen erreichbar (Port 80 intern, TLS macht Traefik).
- **php / redis / sql** sind nach außen abgeschottet.
- **Kein Messenger-Worker nötig** – Sulu läuft im Standard synchron (anders als Shopware).
  Nur falls du das `SuluAutomationBundle` aktiv nutzt, brauchst du einen Cron für
  `bin/console sulu:automation:run` (kein Worker) – ist hier über Ofelia eingerichtet.

## Integrationen: Autoheal / CronJobs / Backup

Die zentralen Stacks (`docker-traefik-proxy`, `docker-autoheal-neustart`,
`docker-ofelia-cronjobs`, `docker-docker-backup-backups`) müssen laufen. Die Jobs werden
per Label auf den Containern **dieses** Stacks definiert:

### Autoheal (Self-Healing)
`nginx`, `php`, `redis`, `sql` tragen `autoheal=true` und haben Healthchecks. Wird ein
Container `unhealthy`, startet der zentrale Autoheal-Daemon ihn neu.

### CronJob – Sulu Automation (Ofelia)
`job-exec` im `php`-Container, **alle 15 Min** als `www-data`:
`php bin/console sulu:automation:run`. Schedule ist **6-Feld-Cron** (Ofelia).
Nur relevant, wenn das `SuluAutomationBundle` genutzt wird – sonst Label entfernen.

### DB-Backup (shyim/docker-backup)
Label auf `sql`: `type=mysql`, **täglich 03:00**, Retention 7. Läuft als `mysqldump`
über den zentralen Backup-Daemon → `/Daten/Backups/<sql-container>/db/…`.
(Schedule ist hier **5-Feld-Cron** – anderes Format als Ofelia!)

### HTML-Backup (Ofelia + backup-helper)
Da `shyim` nur *named volumes* sichert (eure Daten sind Bind-Mounts), läuft das
Datei-Backup über einen idle `backup-helper`-Container: Ofelia `job-exec` packt
**alle 6 h** ein `tar.gz` des Code-/Media-Verzeichnisses nach
`${BACKUP_PATH}/<projekt>/html/` (Retention 7 Tage). `${BACKUP_PATH}` (Default
`/Daten/Backups`) muss auf dem Host existieren.

## Verzeichnisstruktur

```
.
├── .env
├── docker-compose.yml
├── configs/
│   ├── dockerfiles/php-fpm      # PHP-FPM Image (composer + npm + node 20)
│   ├── nginx/default.conf       # Symfony/Sulu vhost
│   ├── php/sulu.ini             # PHP-Einstellungen
│   ├── php/fpm-pool.conf        # FPM Prozess-Manager + /ping Healthcheck
│   └── sql/custom.cnf           # MariaDB-Tuning
├── logs/{nginx,php}/            # Logs (Bind-Mount)
└── volumes/{html,redis,sql}/    # Daten (Bind-Mount); Sulu-Code -> volumes/html
```

## Setup

```bash
# 1) Sulu-Projektcode nach volumes/html legen (Front-Controller: volumes/html/public/index.php)

# 2) Bauen & starten
docker compose build
docker compose up -d

# 3) Abhängigkeiten + Assets im Container bauen
docker compose exec -u www-data php composer install
docker compose exec -u www-data php npm install
docker compose exec -u www-data php npm run build
docker compose exec -u www-data --workdir /var/www/html/assets/admin php npm install
docker compose exec -u www-data --workdir /var/www/html/assets/admin php npm run build

# 4) Sulu build + Cache
docker compose exec -u www-data php bin/console sulu:build prod
docker compose exec -u www-data php bin/console cache:clear
docker compose exec -u www-data php bin/adminconsole cache:clear
```

## Wichtig für die DB-URL (.env des Sulu-Projekts in volumes/html)

MariaDB 11.8 im `sql`-Container → in der `DATABASE_URL`:

```
serverVersion=mariadb-11.8.0
```

Hostname ist `sql` (Alias `mysql`), z. B.:

```
DATABASE_URL="mysql://SuluUser:<pw>@sql:3306/SuluDB?serverVersion=mariadb-11.8.0&charset=utf8mb4"
```

## Performance-Stellschraube

`configs/php/fpm-pool.conf` → `pm.max_children` an den RAM des Zielservers anpassen
(Faustregel: für PHP verfügbarer RAM / ~64 MB pro Prozess).

---

## CI/CD & Spiegelung

Die Pipeline (`.forgejo/workflows/ci.yml`) läuft self-hosted auf Forgejo, ganz ohne externe Actions (Checkout per `git clone`):

- **`validate`** (jeder Push/PR auf `main` + Tags): `docker compose config -q`, `yamllint` (relaxed) und `gitleaks` (nur Working-Tree). Es wird **docker compose v2** genutzt (Runner-Image `catthehacker/ubuntu:act-latest`; nötig u. a. für v2-Keys wie `dockerfile_inline`), apt nur als Fallback – **kein** 64-MB-github-Download.
- **`mirror`** (nur Push, `needs: validate`): spiegelt `main` + Tags **erst nach grünen Checks** nach Codeberg (Org `Docker-Stacks`), mit Retry gegen transiente 502/504. Forgejos eingebauten Push-Mirror dafür **nicht** zusätzlich aktivieren.
- **`release`** (nur Tag `v*`): baut ein schlankes Deploy-ZIP und hängt es an ein **Forgejo-Release** und – als Backup – an ein **Codeberg-Release** (die Releases-Unit am Codeberg-Repo wird dabei automatisch aktiviert).

Release auslösen:

```bash
git tag v1.1
git push origin v1.1
```

Details siehe `CICD-Actions.md`.

<!-- README.md - SuluCMS - ENDE -->
