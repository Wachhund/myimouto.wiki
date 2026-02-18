# 🚀 Server Setup Guide
## MyImouto on Ubuntu 24.04 LTS + PHP 8.5 + Nginx

> A clean, reproducible setup for your MyImouto server

---

## 📋 Overview

| Component | Version |
|-----------|---------|
| **OS** | Ubuntu 24.04 LTS |
| **Web Server** | Nginx |
| **PHP** | 8.5 (FPM + CLI) |
| **Database** | MySQL/MariaDB with PDO |
| **App Root** | `/home/vps/myimouto` |

---

## 1️⃣ Install Base Packages

```bash
sudo apt-get update -y
sudo apt-get install -y \
  git curl unzip ca-certificates software-properties-common lsb-release \
  nginx mariadb-server composer
```

---

## 2️⃣ Set Up PHP 8.5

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

### ✅ Verification
```bash
php -v
php -m | grep -Ei '^pdo$|pdo_mysql|mysqli|mbstring|xml|curl|gd|zip|intl|bcmath'
systemctl is-active php8.5-fpm
```

---

## 2.1 📦 Update Composer

> ⚠️ **Important:** Ubuntu often ships an outdated Composer version (e.g., `2.7.x`) that generates many deprecation warnings under PHP 8.5. We install the current upstream version manually.

```bash
cd /tmp

# Verify signatures
EXPECTED_SIGNATURE=$(curl -fsSL https://composer.github.io/installer.sig)
curl -fsSL https://getcomposer.org/installer -o composer-setup.php
ACTUAL_SIGNATURE=$(sha384sum composer-setup.php | awk '{print $1}')

if [ "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE" ]; then
  echo "ERROR: Invalid Composer installer signature" >&2
  rm -f composer-setup.php
  exit 1
fi

# Installation
php composer-setup.php --quiet --install-dir=/tmp --filename=composer-new
rm -f composer-setup.php
sudo mv /tmp/composer-new /usr/local/bin/composer
sudo chmod 755 /usr/local/bin/composer
```

### ✅ Verification
```bash
which composer
composer --version
```

---

## 3️⃣ Configure Nginx for PHP 8.5-FPM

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

> 💡 **Tip:** Don't leave backup files in `/etc/nginx/sites-enabled/` – this causes "duplicate server" errors with `nginx -t`!

---

## 4️⃣ Deploy Project

> 🎯 **Best Practice:** Don't deploy to a "dirty" working directory – use a clean release instead!

```bash
cd /home/vps
git clone <REPO_URL> myimouto
cd myimouto

composer install --no-interaction --prefer-dist
composer assets:build
```

### What's happening here?
- **Composer hooks** automatically run `script/apply-php85-compat.php`
- **`composer assets:build`** is the canonical asset build step:
  - Compiles all manifest assets
  - Checks integrity (`manifest.yml`, required files, `.gz` artifacts)
  - Fails with exit code != 0 on missing/stale build artifacts

---

## 5️⃣ Configure Application

### Database Configuration
```bash
cp config/database.yml.example config/database.yml
# Enter database credentials
```

### Environment Variables for Mail (e.g., in Systemd/Nginx)
```bash
MYIMOUTO_SMTP_ADDRESS=
MYIMOUTO_SMTP_PORT=587
MYIMOUTO_SMTP_DOMAIN=localhost
MYIMOUTO_SMTP_AUTH=login
MYIMOUTO_SMTP_USERNAME=
MYIMOUTO_SMTP_PASSWORD=
MYIMOUTO_SMTP_STARTTLS=1
MYIMOUTO_SMTP_TIMEOUT=15
MYIMOUTO_SMTP_TRANSPORT=phpmailer
MYIMOUTO_MAIL_FILE_PATH=/home/vps/myimouto/tmp/mail
```

> 💡 **Note:** `phpmailer` is the canonical transport. `zend` is only accepted for backward compatibility and is internally mapped to `phpmailer`.

---

## 6️⃣ Prepare Database

```bash
# Import schema
mysql -u <user> -p <db_name> < db/schema.sql

# Run migrations
php script/console db:migrate
```

> ⚠️ **Important:** The `advertisements` table must exist, otherwise you'll get 500 errors on pages with advertisement partials!

---

## 7️⃣ Set File Permissions

```bash
sudo chown -R vps:www-data /home/vps/myimouto
sudo find /home/vps/myimouto -type d -exec chmod 775 {} \;
sudo find /home/vps/myimouto -type f -exec chmod 664 {} \;
```

### Writable Directories
The following paths must be writable:
- ✅ `tmp/`
- ✅ `log/`
- ✅ Upload/cache directories (if applicable)

---

## 8️⃣ Smoke Tests

```bash
# Check basic availability
curl -I http://127.0.0.1

# Check PHP version & modules
php -r "require 'config/boot.php'; echo PHP_VERSION, PHP_EOL;"

# Syntax check
php -l config/environments/production.php

# Asset integrity
php script/verify-assets.php
```

### Manual Checks
- [ ] Login page loads
- [ ] `GET /post` without fatal error
- [ ] Password reset flows (admin/user) work
- [ ] Mail fallback writes to `tmp/mail` (if SMTP not set)

---

## 9️⃣ Monitoring & Logs

| Log File | Path |
|----------|------|
| **Nginx Errors** | `/var/log/nginx/error.log` |
| **PHP-FPM Logs** | `/var/log/php8.5-fpm.log` |
| **App Log** | `/home/vps/myimouto/log/production.log` |

---

## 🔟 Rollback (Emergency)

### Revert to PHP 8.3
```bash
sudo sed -i 's/php8.5-fpm.sock/php8.3-fpm.sock/g' /etc/nginx/sites-enabled/myimouto
sudo systemctl enable --now php8.3-fpm
sudo nginx -t && sudo systemctl reload nginx
```

---

## 1️⃣1️⃣ Dependency Audit & Rollback (PROJ-15)

### Check After Deploys with Mail Changes
```bash
cd /home/vps/myimouto

composer install --no-interaction --prefer-dist --no-dev
composer audit --no-interaction --no-dev

# Check that Zend packages are NOT installed
if composer show zendframework/zend-mail --no-interaction >/dev/null 2>&1; then
  echo "ERROR: zendframework/zend-mail is installed"
  exit 1
fi

if composer show zendframework/zend-crypt --no-interaction >/dev/null 2>&1; then
  echo "ERROR: zendframework/zend-crypt is installed"
  exit 1
fi

echo "OK: No Zend dependencies installed"
```

### Rollback on Issues
```bash
# 1) Revert to last stable release
sudo ln -sfn /home/vps/releases/<previous_release> /home/vps/myimouto

# 2) Reinstall dependencies
cd /home/vps/myimouto
composer install --no-interaction --prefer-dist

# 3) Smoke tests
php script/verify-assets.php
curl -I http://127.0.0.1
```

### Rollback Criteria
- `composer audit` reports security advisories
- `composer show zendframework/zend-mail` shows installed package
- Mail flows (`/user/reset_password`, `/admin/reset_password`) fail

---

## 1️⃣2️⃣ Frontend Dependency Verification (PROJ-14)

### Check After Asset Build
```bash
cd /home/vps/myimouto
composer assets:build

# Check source assets
grep -n "jQuery JavaScript Library v" app/assets/javascripts/jquery.js | head -n 1
grep -n "jQuery UI - v" app/assets/javascripts/jquery.ui.autocomplete.js | head -n 1
grep -n "jQuery Migrate - v" app/assets/javascripts/jquery.migrate.js | head -n 1

# Check compiled bundle (must contain jQuery 3.x)
grep -n "jQuery JavaScript Library v3" public/assets/application.js | head -n 1
```

### Expected Versions
| File | Expected Version |
|------|------------------|
| `jquery.js` | maintained 3.x line |
| `jquery.ui.autocomplete.js` | maintained 1.13.x line |
| `jquery.migrate.js` | present (compatibility bridge) |
| `public/assets/application.js` | jQuery 3.x signature after build |

### 12.1 Browser Smoke Checklist (AC-3)

Check the following pages after deploy with browser DevTools (Console tab open, hard reload):

1. [ ] `GET /` (Homepage)
2. [ ] `GET /post/show/<id>` (existing post ID)
3. [ ] `GET /help`
4. [ ] `GET /static/more`
5. [ ] `GET /user/login`

**Check on each page:**
- ✅ No `Uncaught` errors in console
- ✅ No jQuery Migrate errors blocking core functionality
- ✅ Interactive elements respond (tag autocomplete, favorite panel, navigation links)

**Document in release protocol:**
- Date/time of verification
- Checked base URL + release/commit
- Result per route (`OK`/`FAIL`) with error excerpt on `FAIL`

---

## ⚠️ Known Pitfalls

| Problem | Solution |
|---------|----------|
| "Dirty" Git working copy | Always deploy clean releases |
| Missing database tables | Check `db/schema.sql` + migrations |
| Legacy warnings under PHP 8.5 | Fix in `production.log` |
| Duplicate server errors | No backup files in `sites-enabled/` |

---

## 🎉 Done!

Your MyImouto server should be running now! If you encounter issues, check the logs (section 9) or run the smoke tests (section 8) again.

**Questions or problems?** → [GitHub Issues](https://github.com/Wachhund/myimouto/issues)
