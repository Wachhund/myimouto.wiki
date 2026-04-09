# Server Setup Guide
## MyImouto on Ubuntu 24.04 LTS + PHP 8.5 + Nginx

> A clean, reproducible setup for your MyImouto server

---

## Overview

| Component | Version |
|-----------|---------|
| **OS** | Ubuntu 24.04 LTS |
| **Web Server** | Nginx |
| **PHP** | 8.5 (FPM + CLI) |
| **Database** | MySQL 8.0+ / MariaDB 10.6+ |
| **App Root** | `/home/vps/myimouto` |

---

## 1. Install Base Packages

```bash
sudo apt-get update -y
sudo apt-get install -y \
  git curl unzip ca-certificates software-properties-common lsb-release \
  nginx mariadb-server composer
```

---

## 2. Set Up PHP 8.5

### Add Repository & Install PHP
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

### Verification
```bash
php -v
php -m | grep -Ei '^pdo$|pdo_mysql|mysqli|mbstring|xml|curl|gd|zip|intl|bcmath'
systemctl is-active php8.5-fpm
```

---

## 2.1 Update Composer

> **Important:** Ubuntu often ships an outdated Composer version (e.g., `2.7.x`) that generates many deprecation warnings under PHP 8.5. Install the current upstream version manually.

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

### Verification
```bash
which composer
composer --version
```

---

## 3. Configure Nginx for PHP 8.5-FPM

Set `fastcgi_pass` to the new socket in your site configuration:

```nginx
fastcgi_pass unix:/run/php/php8.5-fpm.sock;
```

### Reload Configuration
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Disable Old PHP Version (if applicable)
```bash
# Only if php8.3-fpm was running before
sudo systemctl disable --now php8.3-fpm
```

> **Tip:** Don't leave backup files in `/etc/nginx/sites-enabled/` — this causes "duplicate server" errors with `nginx -t`.

---

## 4. Deploy Project

```bash
cd /home/vps
git clone https://github.com/Wachhund/myimouto.git
cd myimouto

composer install --no-interaction --prefer-dist
composer assets:build
```

**What happens here:**
- Composer hooks automatically run `script/apply-php85-compat.php`
- `composer assets:build` compiles all assets, checks integrity, and fails on missing artifacts

---

## 5. Configure Application

### Application Config
```bash
cp config/config.php.example config/config.php
```

Edit `config/config.php` and set at minimum:
- `$app_name` — your site name
- `$server_host` — hostname without scheme (e.g., `example.com`)
- `$url_base` — full URL with scheme (e.g., `https://example.com`)
- `$admin_contact` — admin email address

### Database Config
```bash
cp config/database.yml.example config/database.yml
```

Enter your database credentials (host, database, username, password).

### Mail Config (optional)

Set via environment variables (e.g., in systemd unit or `.env`):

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

If SMTP is not configured, mail is written to `tmp/mail/` as fallback.

---

## 6. Prepare Database

```bash
# Import base schema
mysql -u <user> -p <db_name> < db/schema.sql

# Run migrations
php config/boot.php db:migrate
```

> **Important:** The `advertisements` table must exist, otherwise pages with ad partials will return 500 errors.

---

## 7. Set File Permissions

```bash
sudo chown -R vps:www-data /home/vps/myimouto
sudo find /home/vps/myimouto -type d -exec chmod 775 {} \;
sudo find /home/vps/myimouto -type f -exec chmod 664 {} \;
```

Writable directories:
- `tmp/`
- `log/`
- Upload/cache directories (if applicable)

---

## 8. Background Job Daemon (optional)

MyImouto uses a DB-backed job queue for background tasks (exception log pruning, user deletion cleanup, scheduled maintenance).

### Manual run
```bash
php script/daemons/job_task_processor.php
```

### Systemd service (recommended)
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

Configure active job types in `config/config.php` via `$active_job_tasks` and `$scheduled_jobs`.

---

## 9. Smoke Tests

```bash
curl -I http://127.0.0.1
php -r "require 'config/boot.php'; echo PHP_VERSION, PHP_EOL;"
php script/verify-assets.php
```

### Manual Checks
- [ ] Login page loads
- [ ] `GET /post` without fatal error
- [ ] Password reset flow works
- [ ] Mail fallback writes to `tmp/mail` (if SMTP not configured)
- [ ] Background job daemon runs without errors (if enabled)

---

## 10. Monitoring & Logs

| Log | Path |
|-----|------|
| Nginx errors | `/var/log/nginx/error.log` |
| PHP-FPM | `/var/log/php8.5-fpm.log` |
| Application | `/home/vps/myimouto/log/production.log` |

---

## 11. Updating

```bash
cd /home/vps/myimouto
git pull origin master
composer install --no-interaction --prefer-dist
composer assets:build
php config/boot.php db:migrate
```

Restart the job daemon if running:
```bash
sudo systemctl restart myimouto-jobs
```

---

## 12. Rollback

### Revert to previous release
```bash
cd /home/vps/myimouto
git log --oneline -5           # find the commit to revert to
git checkout <commit-hash> .
composer install --no-interaction --prefer-dist
php config/boot.php db:migrate
```

### Revert to PHP 8.3 (emergency)
```bash
sudo sed -i 's/php8.5-fpm.sock/php8.3-fpm.sock/g' /etc/nginx/sites-enabled/myimouto
sudo systemctl enable --now php8.3-fpm
sudo nginx -t && sudo systemctl reload nginx
```

---

## Post-Deploy Checklist

Run after every deployment:

```bash
# 1. Dependency audit
composer audit --no-interaction

# 2. Asset integrity
composer assets:build
php script/verify-assets.php

# 3. Availability
curl -I http://127.0.0.1
```

Browser checks (with DevTools console open):
- [ ] `GET /` — no uncaught errors
- [ ] `GET /post/show/<id>` — post loads, tag autocomplete works
- [ ] `GET /user/login` — form renders

---

## Known Pitfalls

| Problem | Solution |
|---------|----------|
| Dirty Git working copy | Always deploy clean releases |
| Missing database tables | Check `db/schema.sql` + run migrations |
| Legacy warnings under PHP 8.5 | Check `production.log` |
| Duplicate server errors in Nginx | No backup files in `sites-enabled/` |

---

**Questions or problems?** — [GitHub Issues](https://github.com/Wachhund/myimouto/issues)
