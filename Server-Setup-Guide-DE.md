# 🚀 Server Setup Guide
## MyImouto auf Ubuntu 24.04 LTS + PHP 8.5 + Nginx

> Eine saubere, reproduzierbare Einrichtung für deinen MyImouto-Server

---

## 📋 Übersicht

| Komponente | Version |
|------------|---------|
| **OS** | Ubuntu 24.04 LTS |
| **Webserver** | Nginx |
| **PHP** | 8.5 (FPM + CLI) |
| **Datenbank** | MySQL/MariaDB mit PDO |
| **App-Root** | `/home/vps/myimouto` |

---

## 1️⃣ Basis-Pakete installieren

```bash
sudo apt-get update -y
sudo apt-get install -y \
  git curl unzip ca-certificates software-properties-common lsb-release \
  nginx mariadb-server composer
```

---

## 2️⃣ PHP 8.5 einrichten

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

### ✅ Verifizierung
```bash
php -v
php -m | grep -Ei '^pdo$|pdo_mysql|mysqli|mbstring|xml|curl|gd|zip|intl|bcmath'
systemctl is-active php8.5-fpm
```

---

## 2.1 📦 Composer aktualisieren

> ⚠️ **Wichtig:** Ubuntu liefert oft eine veraltete Composer-Version (z.B. `2.7.x`), die unter PHP 8.5 viele Deprecation-Hinweise erzeugt. Wir installieren die aktuelle Version manuell.

```bash
cd /tmp

# Signaturen prüfen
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

### ✅ Verifizierung
```bash
which composer
composer --version
```

---

## 3️⃣ Nginx auf PHP 8.5-FPM umstellen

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

> 💡 **Tipp:** Keine Backup-Dateien in `/etc/nginx/sites-enabled/` ablegen – das führt zu "Duplicate Server"-Fehlern bei `nginx -t`!

---

## 4️⃣ Projekt deployen

> 🎯 **Best Practice:** Deploy nicht in ein "dirty" Working Directory, sondern als sauberer Release!

```bash
cd /home/vps
git clone <REPO_URL> myimouto
cd myimouto

composer install --no-interaction --prefer-dist
composer assets:build
```

### Was passiert hier?
- **Composer-Hooks** führen automatisch `script/apply-php85-compat.php` aus
- **`composer assets:build`** ist der kanonische Asset-Schritt:
  - Kompiliert alle Manifest-Assets
  - Prüft die Integrität (`manifest.yml`, erforderliche Dateien, `.gz`-Artefakte)
  - Bricht bei fehlenden/stalen Build-Artefakten mit Exit-Code != 0 ab

---

## 5️⃣ Anwendung konfigurieren

### Datenbank-Konfiguration
```bash
cp config/database.yml.example config/database.yml
# DB-Zugangsdaten eintragen
```

### Umgebungsvariablen für Mail (z.B. in Systemd/Nginx)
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

> 💡 **Hinweis:** `phpmailer` ist der kanonische Transport. `zend` wird nur aus Kompatibilitätsgründen akzeptiert und intern auf `phpmailer` gemappt.

---

## 6️⃣ Datenbank vorbereiten

```bash
# Schema importieren
mysql -u <user> -p <db_name> < db/schema.sql

# Migrationen ausführen
php script/console db:migrate
```

> ⚠️ **Wichtig:** Die Tabelle `advertisements` muss vorhanden sein, sonst entstehen 500er auf Seiten mit Werbe-Partial!

---

## 7️⃣ Dateirechte setzen

```bash
sudo chown -R vps:www-data /home/vps/myimouto
sudo find /home/vps/myimouto -type d -exec chmod 775 {} \;
sudo find /home/vps/myimouto -type f -exec chmod 664 {} \;
```

### Schreibbare Verzeichnisse
Folgende Pfade müssen schreibbar sein:
- ✅ `tmp/`
- ✅ `log/`
- ✅ Upload-/Cache-Verzeichnisse (falls vorhanden)

---

## 8️⃣ Smoke Tests

```bash
# Basis-Verfügbarkeit prüfen
curl -I http://127.0.0.1

# PHP-Version & Module checken
php -r "require 'config/boot.php'; echo PHP_VERSION, PHP_EOL;"

# Syntax-Check
php -l config/environments/production.php

# Asset-Integrität
php script/verify-assets.php
```

### Manuelle Checks
- [ ] Login-Seite öffnet sich
- [ ] `GET /post` ohne Fatal Error
- [ ] Passwort-Reset-Flows (Admin/User) funktionieren
- [ ] Mail-Fallback schreibt in `tmp/mail` (falls SMTP nicht gesetzt)

---

## 9️⃣ Monitoring & Logs

| Log-Datei | Pfad |
|-----------|------|
| **Nginx Errors** | `/var/log/nginx/error.log` |
| **PHP-FPM Logs** | `/var/log/php8.5-fpm.log` |
| **App-Log** | `/home/vps/myimouto/log/production.log` |

---

## 🔟 Rollback (Notfall)

### Auf PHP 8.3 zurück
```bash
sudo sed -i 's/php8.5-fpm.sock/php8.3-fpm.sock/g' /etc/nginx/sites-enabled/myimouto
sudo systemctl enable --now php8.3-fpm
sudo nginx -t && sudo systemctl reload nginx
```

---

## 1️⃣1️⃣ Dependency-Audit & Rollback (PROJ-15)

### Nach Deploys mit Mail-Änderungen prüfen
```bash
cd /home/vps/myimouto

composer install --no-interaction --prefer-dist --no-dev
composer audit --no-interaction --no-dev

# Prüfen, dass Zend-Pakete NICHT installiert sind
if composer show zendframework/zend-mail --no-interaction >/dev/null 2>&1; then
  echo "ERROR: zendframework/zend-mail ist installiert"
  exit 1
fi

if composer show zendframework/zend-crypt --no-interaction >/dev/null 2>&1; then
  echo "ERROR: zendframework/zend-crypt ist installiert"
  exit 1
fi

echo "OK: Keine Zend-Dependencies installiert"
```

### Rollback bei Problemen
```bash
# 1) Auf letzte stabile Release-Version zurück
sudo ln -sfn /home/vps/releases/<previous_release> /home/vps/myimouto

# 2) Dependencies neu installieren
cd /home/vps/myimouto
composer install --no-interaction --prefer-dist

# 3) Smoke Tests
php script/verify-assets.php
curl -I http://127.0.0.1
```

### Rollback-Kriterien
- `composer audit` meldet Security Advisories
- `composer show zendframework/zend-mail` zeigt installiertes Paket
- Mail-Flows (`/user/reset_password`, `/admin/reset_password`) schlagen fehl

---

## 1️⃣2️⃣ Frontend-Dependency-Verifikation (PROJ-14)

### Nach Asset-Build prüfen
```bash
cd /home/vps/myimouto
composer assets:build

# Quell-Assets prüfen
grep -n "jQuery JavaScript Library v" app/assets/javascripts/jquery.js | head -n 1
grep -n "jQuery UI - v" app/assets/javascripts/jquery.ui.autocomplete.js | head -n 1
grep -n "jQuery Migrate - v" app/assets/javascripts/jquery.migrate.js | head -n 1

# Kompiliertes Bundle prüfen (muss jQuery 3.x enthalten)
grep -n "jQuery JavaScript Library v3" public/assets/application.js | head -n 1
```

### Erwartete Versionen
| Datei | Erwartete Version |
|-------|-------------------|
| `jquery.js` | gepflegte 3.x-Linie |
| `jquery.ui.autocomplete.js` | gepflegte 1.13.x-Linie |
| `jquery.migrate.js` | vorhanden (Kompatibilitätsbrücke) |
| `public/assets/application.js` | jQuery-3.x-Signatur nach Build |

### 12.1 Browser-Smoke-Checklist (AC-3)

Folgende Seiten nach Deploy mit Browser-DevTools prüfen (Console-Tab offen, Hard-Reload):

1. [ ] `GET /` (Startseite)
2. [ ] `GET /post/show/<id>` (bestehende Post-ID)
3. [ ] `GET /help`
4. [ ] `GET /static/more`
5. [ ] `GET /user/login`

**Pro Seite prüfen:**
- ✅ Kein `Uncaught` Error in der Console
- ✅ Keine jQuery-Migrate Fehler, die Kernfunktionen blockieren
- ✅ Interaktive Elemente reagieren (Tag-Autocomplete, Favorite-Panel, Navigationslinks)

**Dokumentation im Release-Protokoll:**
- Datum/Uhrzeit der Prüfung
- Geprüfte Basis-URL + Release/Commit
- Ergebnis je Route (`OK`/`FAIL`) inkl. Fehlerauszug bei `FAIL`

---

## ⚠️ Bekannte Stolpersteine

| Problem | Lösung |
|---------|--------|
| "Dirty" Git-Working-Copy | Immer saubere Releases deployen |
| Fehlende DB-Tabellen | `db/schema.sql` + Migrationen prüfen |
| Legacy-Warnings unter PHP 8.5 | In `production.log` beheben |
| Duplicate Server-Fehler | Keine Backup-Dateien in `sites-enabled/` |

---

## 🎉 Fertig!

Dein MyImouto-Server sollte jetzt laufen! Bei Problemen schau in die Logs (Abschnitt 9) oder führe die Smoke Tests (Abschnitt 8) erneut aus.

**Fragen oder Probleme?** → [GitHub Issues](https://github.com/Wachhund/myimouto/issues)
