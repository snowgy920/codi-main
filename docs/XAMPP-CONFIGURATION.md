# CODI on XAMPP — Apache, PHP & MySQL Configuration

This document records the local XAMPP configuration and related setup performed to run **CODI 6.3.0** at:

`http://localhost/codi-main/public/`

**Environment**

| Item | Value |
| :--- | :--- |
| XAMPP root | `D:\xampp` |
| XAMPP / PHP version | 8.2.12 |
| App path | `D:\xampp\htdocs\codi-main` |
| Web URL | `http://localhost/codi-main/public/` |
| Database | `codi` on MariaDB / MySQL `127.0.0.1:3306` |

---

## 1. Apache

### What was done

1. **Started Apache** via `D:\xampp\apache_start.bat` so the app is served under `http://localhost/...`.
2. **Freed port 80** — a WSL/Docker Magento stack had been bound to port 80. After WSL was shut down (`wsl --shutdown`), Apache could listen on port 80.
3. **Restarted Apache** after PHP extension changes (especially `gd`) so Apache’s `php_module` reloads `php.ini`. Enabling an extension in `php.ini` alone does **not** apply to running `httpd` until Apache is restarted.

### Important notes

- Document root remains XAMPP default: `D:/xampp/htdocs`.
- CODI is reached at `/codi-main/public/` (not the project root).
- If Magento/WSL Docker is started again and republishes port 80, Apache will conflict. Stop that stack or change Apache’s `Listen` port before starting CODI.

### Start / stop

```text
D:\xampp\apache_start.bat
D:\xampp\apache_stop.bat
```

Or use **XAMPP Control Panel** → Apache → Start / Stop.

---

## 2. PHP

### Version

- CLI and Apache SAPI: **PHP 8.2.12** (`D:\xampp\php\php.exe`)
- Config file: `D:\xampp\php\php.ini`
- CODI’s Composer lockfile targets packages that prefer **PHP 8.4**; install used:

```bash
php composer.phar install --ignore-platform-req=php
```

For full lockfile compatibility later, upgrade XAMPP to a PHP 8.4 build.

### Extensions enabled in `php.ini`

These lines were enabled (uncommented) under `D:\xampp\php\php.ini`:

| Extension | Purpose |
| :--- | :--- |
| `extension=intl` | Required by CodeIgniter 4 |
| `extension=zip` | Required by Composer package installs |
| `extension=gd` | Required for 2FA QR codes (`endroid/qr-code`) |
| `extension=mysqli` | Already enabled; used for MySQL/MariaDB |

After changing extensions, **restart Apache**.

### Composer

Composer was not on `PATH`. A local `composer.phar` was installed in the project:

```text
D:\xampp\htdocs\codi-main\composer.phar
```

Typical usage:

```powershell
cd D:\xampp\htdocs\codi-main
D:\xampp\php\php.exe composer.phar install --ignore-platform-req=php
```

### Application `.env`

Created from the sample `env` file:

```text
D:\xampp\htdocs\codi-main\.env
```

Set:

```ini
CI_ENVIRONMENT = development
```

This shows detailed errors instead of the generic production “Whoops” page.

### App config touched for local URL

`app/Config/App.php`:

```php
public string $baseURL = 'http://localhost/codi-main/public/';
```

---

## 3. MySQL / MariaDB

### Problem found

XAMPP’s MySQL folder was incomplete: `D:\xampp\mysql\bin` (and data) were **missing**. Only `D:\xampp\mysql\scripts` existed, so `mysql_start.bat` could not start a server.

Port **3306** was also previously occupied by a WSL/Docker MariaDB (Magento). That was cleared with WSL shutdown before restoring a local server.

### What was done

1. Downloaded **MariaDB 10.11.20** Windows x64 ZIP from the MariaDB archive.
2. Installed binaries into the XAMPP MySQL tree:
   - `D:\xampp\mysql\bin`
   - `D:\xampp\mysql\include`
   - `D:\xampp\mysql\lib`
   - `D:\xampp\mysql\share`
3. Initialized the data directory with `mysql_install_db.exe`.
4. Created / used `D:\xampp\mysql\bin\my.ini` (summary below).
5. Started `mysqld` and created database **`codi`**.
6. Ran CODI migrations and seed:

```powershell
cd D:\xampp\htdocs\codi-main
D:\xampp\php\php.exe spark migrate
D:\xampp\php\php.exe spark db:seed CODISeeder
```

### `my.ini` (active settings)

Path: `D:\xampp\mysql\bin\my.ini`

```ini
[mysqld]
port=3306
socket=mysql
basedir=D:/xampp/mysql
datadir=D:/xampp/mysql/data
tmpdir=D:/xampp/tmp
character-set-server=utf8mb4
collation-server=utf8mb4_general_ci
default-storage-engine=InnoDB
max_allowed_packet=16M
bind-address=127.0.0.1

[client]
port=3306
socket=mysql
```

### Database connection used by CODI

`app/Config/Database.php` (default group):

| Setting | Value |
| :--- | :--- |
| hostname | `localhost` |
| username | `root` |
| password | *(empty)* |
| database | `codi` |
| DBDriver | `MySQLi` |
| port | `3306` |

Also set in settings seed / DB for app URL:

```text
applicationUrl = http://localhost/codi-main/public/
```

### Start / stop MySQL

```text
D:\xampp\mysql_start.bat
D:\xampp\mysql_stop.bat
```

Or XAMPP Control Panel → MySQL → Start / Stop.

Manual start (if needed):

```powershell
D:\xampp\mysql\bin\mysqld.exe --defaults-file=D:\xampp\mysql\bin\my.ini --standalone
```

---

## 4. Quick verification checklist

1. Apache running on port **80**.
2. MySQL/MariaDB running on port **3306**.
3. PHP modules loaded under Apache: `intl`, `zip`, `gd`, `mysqli`  
   (restart Apache after `php.ini` changes).
4. Open `http://localhost/codi-main/public/`.
5. Demo login: `admin` / `Qwer!1234`.

### Known port conflicts

| Port | Conflict seen | Resolution |
| :--- | :--- | :--- |
| 80 | WSL Docker Magento nginx | `wsl --shutdown` or stop that compose stack |
| 3306 | WSL Docker Magento MariaDB | Same; then use restored XAMPP MariaDB |

---

## 5. Related application fixes (not server config)

These were code/data fixes needed for PHP 8.2 + CI 4.7 on this install (not Apache/`php.ini`/`my.ini` themselves):

- Added missing CI 4.7 config properties (`permittedURIChars`, `jsonEncodeDepth`).
- Seeded / defaulted `defaultMenu`; hardened settings fallbacks.
- Cast MySQL string IDs for auth and group/role/permission model methods.
- Restored password dictionary file for registration validation.
- Profile/2FA form submit handling and GD-dependent QR generation on `/setup2fa`.

---

## 6. Recommended next steps (optional)

1. Upgrade XAMPP to **PHP 8.4** and re-run `composer install` without `--ignore-platform-req=php`.
2. Keep Apache restarted after any future `php.ini` extension changes.
3. Avoid starting WSL Magento publish of 80/3306 while using this XAMPP stack, or move CODI’s Apache/MySQL to alternate ports.
