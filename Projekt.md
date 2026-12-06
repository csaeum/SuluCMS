<!-- Projekt.md - SuluCMS - START -->
# Docker Stack: Sulu CMS (nginx + PHP-FPM)

Selbst gehostetes Sulu CMS, aufgeteilter Stack (statt FrankenPHP):

- **nginx**: Webserver / Traefik-Einstieg (TLS macht Traefik)
- **php**: PHP-FPM (composer + npm/node 20)
- **redis**: Cache & Sessions
- **sql**: MariaDB 11.8
- **backup-helper**: idle alpine-Container als Ziel fuer das Ofelia-HTML-Backup

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network`
- **Autoheal**: `autoheal=true` + Healthcheck auf nginx/php/redis/sql
- **Ofelia**: CronJob `sulu:automation:run` (php) + HTML-Backup (backup-helper)
- **shyim/docker-backup**: DB-Backup (Label auf sql)

## Image-Basis
- nginx:1.27-alpine, php:8.4-fpm-bookworm (eigenes Dockerfile), redis:7-alpine, mariadb:11.8

## Doku (Sulu)
<https://docs.sulu.io/>
<!-- Projekt.md - SuluCMS - ENDE -->
