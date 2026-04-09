# Server Setup Guide
## MyImouto auf Ubuntu 24.04 LTS + PHP 8.5 + Nginx

> Eine saubere, reproduzierbare Einrichtung für deinen MyImouto-Server

---

## Übersicht

| Komponente | Version |
|------------|---------|
| **OS** | Ubuntu 24.04 LTS |
| **Webserver** | Nginx |
| **PHP** | 8.5 (FPM + CLI) |
| **Datenbank** | MySQL 8.0+ / MariaDB 10.6+ |
| **App-Root** | `/home/vps/myimouto` |

---

## 1. Basis-Pakete installieren

```bash
sudo apt-get update -y
sudo apt-get install -y \
  git curl unzip ca-certificates software-properties-common lsb-release \
  nginx mariadb-server composer
```

---

## 2. PHP 8.5 einrichten

### Repository hinzufügen & PHP installieren
```bash
sudo add-apt-repository -y ppa:ondrej/php
sudo apt-get update -y
sudo apt-get install -y \
  php8.5-cli php8.5-fpm php8.5-common \
  php8.5-mysql php8.5-mbstring php8.5-xml php8.5-curl \
  php8.5-gd php8.5-zip php8.5-intl php8.5-bcmath php8.5-readline

sudo update-alternatives --set php /usr/bin/php8.5
sudo systemctl enable --now php8.5-fpm
```

### Verifizierung
```bash
php -v
php -m | grep -Ei '^pdo$|pdo_mysql|mysqli|mbstring|xml|curl|gd|zip|intl|bcmath'
systemctl is-active php8.5-fpm
```

---

## 2.1 Composer aktualisieren

> **Wichtig:** Ubuntu liefert oft eine veraltete Composer-Version (z.B. `2.7.x`), die unter PHP 8.5 viele Deprecation-Hinweise erzeugt. Die aktuelle Version manuell installieren.

```bash
cd /tmp

EXPECTED_SIGNATURE=$(curl -fsSL https://composer.github.io/installer.sig)
curl -fsSL https://getcomposer.org/installer -o composer-setup.php
ACTUAL_SIGNATURE=$(sha384sum composer-setup.php | awk '{print $1}')

if [ "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE" ]; then
  echo "ERROR: Invalid Composer installer signature" >&2
  rm -f composer-setup.php
  exit 1
fi

php composer-setup.php --quiet --install-dir=/tmp --filename=composer-new
rm -f composer-setup.php
sudo mv /tmp/composer-new /usr/local/bin/composer
sudo chmod 755 /usr/local/bin/composer
```

### Verifizierung
```bash
which composer
composer --version
```

---

## 3. Nginx auf PHP 8.5-FPM umstellen

In der Site-Konfiguration `fastcgi_pass` auf den neuen Socket setzen:

```nginx
fastcgi_pass unix:/run/php/php8.5-fpm.sock;
```

### Konfiguration neu laden
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Alte PHP-Version deaktivieren (falls vorhanden)
```bash
# Nur wenn zuvor php8.3-fpm lief
sudo systemctl disable --now php8.3-fpm
```

> **Tipp:** Keine Backup-Dateien in `/etc/nginx/sites-enabled/` ablegen — das führt zu "Duplicate Server"-Fehlern bei `nginx -t`.

---

## 4. Projekt deployen

```bash
cd /home/vps
git clone https://github.com/Wachhund/myimouto.git
cd myimouto

composer install --no-interaction --prefer-dist
composer assets:build
```

**Was passiert hier:**
- Composer-Hooks führen automatisch `script/apply-php85-compat.php` aus
- `composer assets:build` kompiliert alle Assets, prüft Integrität und bricht bei fehlenden Artefakten ab

---

## 5. Anwendung konfigurieren

### Anwendungs-Konfiguration
```bash
cp config/config.php.example config/config.php
```

In `config/config.php` mindestens setzen:
- `$app_name` — Name der Seite
- `$server_host` — Hostname ohne Schema (z.B. `example.com`)
- `$url_base` — Vollständige URL mit Schema (z.B. `https://example.com`)
- `$admin_contact` — Admin-E-Mail-Adresse

### Datenbank-Konfiguration
```bash
cp config/database.yml.example config/database.yml
```

DB-Zugangsdaten eintragen (Host, Datenbank, Benutzername, Passwort).

### Mail-Konfiguration (optional)

Über Umgebungsvariablen setzen (z.B. in Systemd-Unit oder `.env`):

```bash
MYIMOUTO_SMTP_ADDRESS=
MYIMOUTO_SMTP_PORT=587
MYIMOUTO_SMTP_DOMAIN=localhost
MYIMOUTO_SMTP_AUTH=login
MYIMOUTO_SMTP_USERNAME=
MYIMOUTO_SMTP_PASSWORD=
MYIMOUTO_SMTP_STARTTLS=1
MYIMOUTO_SMTP_TRANSPORT=phpmailer
```

Ohne SMTP-Konfiguration werden Mails als Fallback nach `tmp/mail/` geschrieben.

---

## 6. Datenbank vorbereiten

```bash
# Basis-Schema importieren
mysql -u <user> -p <db_name> < db/schema.sql

# Migrationen ausführen
php config/boot.php db:migrate
```

> **Wichtig:** Die Tabelle `advertisements` muss vorhanden sein, sonst entstehen 500er auf Seiten mit Werbe-Partial.

---

## 7. Dateirechte setzen

```bash
sudo chown -R vps:www-data /home/vps/myimouto
sudo find /home/vps/myimouto -type d -exec chmod 775 {} \;
sudo find /home/vps/myimouto -type f -exec chmod 664 {} \;
```

Schreibbare Verzeichnisse:
- `tmp/`
- `log/`
- Upload-/Cache-Verzeichnisse (falls vorhanden)

---

## 8. Background Job Daemon (optional)

MyImouto nutzt eine DB-basierte Job-Queue für Hintergrundaufgaben (Exception-Log-Pruning, User-Deletion-Cleanup, geplante Wartung).

### Manueller Start
```bash
php script/daemons/job_task_processor.php
```

### Systemd-Service (empfohlen)
```ini
# /etc/systemd/system/myimouto-jobs.service
[Unit]
Description=MyImouto Background Job Processor
After=mysql.service

[Service]
Type=simple
User=vps
WorkingDirectory=/home/vps/myimouto
ExecStart=/usr/bin/php script/daemons/job_task_processor.php
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now myimouto-jobs
```

Aktive Job-Typen in `config/config.php` über `$active_job_tasks` und `$scheduled_jobs` konfigurieren.

---

## 9. Smoke Tests

```bash
curl -I http://127.0.0.1
php -r "require 'config/boot.php'; echo PHP_VERSION, PHP_EOL;"
php script/verify-assets.php
```

### Manuelle Checks
- [ ] Login-Seite öffnet sich
- [ ] `GET /post` ohne Fatal Error
- [ ] Passwort-Reset funktioniert
- [ ] Mail-Fallback schreibt in `tmp/mail` (falls SMTP nicht konfiguriert)
- [ ] Background Job Daemon läuft fehlerfrei (falls aktiviert)

---

## 10. Monitoring & Logs

| Log | Pfad |
|-----|------|
| Nginx Errors | `/var/log/nginx/error.log` |
| PHP-FPM | `/var/log/php8.5-fpm.log` |
| Anwendung | `/home/vps/myimouto/log/production.log` |

---

## 11. Aktualisieren

```bash
cd /home/vps/myimouto
git pull origin master
composer install --no-interaction --prefer-dist
composer assets:build
php config/boot.php db:migrate
```

Job Daemon neu starten falls aktiv:
```bash
sudo systemctl restart myimouto-jobs
```

---

## 12. Rollback

### Auf vorherige Version zurück
```bash
cd /home/vps/myimouto
git log --oneline -5           # Commit zum Zurücksetzen finden
git checkout <commit-hash> .
composer install --no-interaction --prefer-dist
php config/boot.php db:migrate
```

### Auf PHP 8.3 zurück (Notfall)
```bash
sudo sed -i 's/php8.5-fpm.sock/php8.3-fpm.sock/g' /etc/nginx/sites-enabled/myimouto
sudo systemctl enable --now php8.3-fpm
sudo nginx -t && sudo systemctl reload nginx
```

---

## Post-Deploy Checkliste

Nach jedem Deployment ausführen:

```bash
# 1. Dependency-Audit
composer audit --no-interaction

# 2. Asset-Integrität
composer assets:build
php script/verify-assets.php

# 3. Erreichbarkeit
curl -I http://127.0.0.1
```

Browser-Checks (mit DevTools-Console offen):
- [ ] `GET /` — keine Uncaught Errors
- [ ] `GET /post/show/<id>` — Post lädt, Tag-Autocomplete funktioniert
- [ ] `GET /user/login` — Formular rendert

---

## Bekannte Stolpersteine

| Problem | Lösung |
|---------|--------|
| Dirty Git-Working-Copy | Immer saubere Releases deployen |
| Fehlende DB-Tabellen | `db/schema.sql` + Migrationen prüfen |
| Legacy-Warnings unter PHP 8.5 | In `production.log` prüfen |
| Duplicate Server-Fehler in Nginx | Keine Backup-Dateien in `sites-enabled/` |

---

**Fragen oder Probleme?** — [GitHub Issues](https://github.com/Wachhund/myimouto/issues)
