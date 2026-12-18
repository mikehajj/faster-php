# faster-php

PHP 8.4.29+ (FPM + CLI), Composer, simdjson, and MongoDB PECL on top of `mikehajj/faster-nginx`.

### Base
- `mikehajj/faster-nginx:latest`

### Stack
- PHP: **8.4.29 or newer** (Dec 2026 PHP security release via [packages.sury.org](https://packages.sury.org/php/))
- Composer (`/usr/local/bin/composer`)
- simdjson (built from [crazyxman/simdjson_php](https://github.com/crazyxman/simdjson_php))
- mongodb **1.21.14** via PECL (apt `php8.4-mongodb` is not used)

### Security / FPM hardening
- Build fails unless `php` / `php-fpm8.4` report version ≥ 8.4.29
- `session.upload_progress.enabled = Off` via `php/conf.d/99-ec3647-security.ini` (CLI + FPM)
- Packaged `php.ini` is **not** overwritten (preserves `conf.d` extension loading)
- FPM pool: `php/php-fpm.conf`, `php/www.conf`

### Consumer note
App images that `COPY` their own `docker/php/www.conf` / `php.ini` over the base must keep the same `session.upload_progress` settings, or the FPM admin flag / drop-in will be replaced at app build time.

Consumers: `FROM mikehajj/faster-php:8.4` or `FROM mikehajj/faster-php:latest` (both are PHP 8.4).

### PHP packages (apt)
bcmath, bz2, cli, common, curl, dba, fpm, gd, gmp, http, imap, intl, ldap, mbstring, memcache, memcached, msgpack, mysql, odbc, pgsql, readline, redis, soap, sqlite3, tidy, uploadprogress, xdebug, xml, yaml, zip, dev, raphf

(`pspell` is omitted — unbundled from PHP 8.4 / not required by incent-backend.)

### Extra extensions
- simdjson
- mongodb (PECL 1.21.14)

### Image tags
```
mikehajj/faster-php:8.4     # PHP 8.4.29+
mikehajj/faster-php:latest  # same image as :8.4
```

### Build
Build and push `faster-nginx` first. Prefer CI on `main`. Local build only if the operator asks:

```bash
docker build -t mikehajj/faster-php:8.4 .
docker push mikehajj/faster-php:8.4
```

### Layer chain
```
ubuntu:24.04 → faster-ubuntu → faster-nginx → faster-php
```
