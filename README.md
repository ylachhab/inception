# Inception

A three-service WordPress stack built for the 42 Network. Docker Compose
connects Nginx, WordPress with PHP-FPM, and MariaDB. Each service has a
repository-owned Dockerfile.

## Architecture

```mermaid
flowchart LR
    BROWSER["Browser"] -->|"HTTPS :443"| NGINX["Nginx"]
    NGINX -->|"FastCGI :9000"| WP["WordPress and PHP-FPM"]
    WP -->|"MariaDB connection"| DB["MariaDB"]
    WP --- FILES[("WordPress files")]
    NGINX --- FILES
    DB --- DATA[("MariaDB data")]
```

Nginx terminates TLS and shares access to the WordPress files with PHP-FPM.
The database runs on the private Compose network. The data directories
persist independently of the containers.

## Local setup

Use a Linux host or VM with Docker Engine and the Compose plugin.
The existing Compose file binds data to `/home/ylachhab/data/wordpress_data`
and `/home/ylachhab/data/mariadb_data`. The host paths must exist and be
writable where needed. To use different paths, adapt a local Compose copy
to your machine.

Create an untracked `srcs/.env` for the stack. The startup scripts use
`DOMAIN_NAME`, the `MARIADB_DATABASE`, `MARIADB_USER`,
`MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD` settings, the WordPress
`ADMIN_USER`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and the additional
`USER_NAME`, `USER_EMAIL`, `USER_PASSWORD` settings. Use local credentials
and map the chosen domain to the Docker host before opening the site.

```sh
docker compose -f srcs/docker-compose.yml config --quiet
docker compose -f srcs/docker-compose.yml up --build -d
docker compose -f srcs/docker-compose.yml ps
```

Open the hostname chosen in `DOMAIN_NAME` over HTTPS. The repository's
self-signed certificate can cause a browser warning on a local lab host.
Check container logs if the database or PHP-FPM is still starting.

```sh
docker compose -f srcs/docker-compose.yml logs nginx wordpress mariadb
docker compose -f srcs/docker-compose.yml down
```

The separation of TLS, PHP execution and database state is the main
engineering focus. Use the ordinary `down` command for a restart cycle.
The Makefile's `clean` target requests image and volume removal.
