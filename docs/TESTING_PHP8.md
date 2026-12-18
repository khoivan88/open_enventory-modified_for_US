# Moving to the PHP 8 version of this fork

*Written 2026-10-26, updated 2026-12-18.*

> **Status:** merged into `develop` on 2026-11-20 and running on a university lab's production
> server (PHP 8.4, PHP-FPM, MariaDB) since then. It merges Felix Rudolphi's releases up to
> 2026-10-29, ports this fork's own features to PHP 8 and moves the modern UI to Bootstrap 5.
> Test results from the original throw-away setup are in
> [upgrade/TEST_RESULTS.md](upgrade/TEST_RESULTS.md). **Back up before you upgrade, and try it
> on a copy first if you can.**

## Why you need the new version to move to PHP 8

Older copies of this fork (anything from before 2026-11-20, and the `master` branch) only run
on PHP 7. On PHP 8, at least 36 of their PHP files fail to load (e.g. `READONLY` became a
reserved word in PHP 8.1), so **updating PHP under an existing old install breaks Open
Enventory**. PHP 7 gets no more upstream fixes, including for the October 2026 PHP2Shell bugs
([SECURITY_PHP2SHELL.md](SECURITY_PHP2SHELL.md)). The only exception is an OS vendor that
still ships patched PHP 7.4 packages (ask your IT).

The PHP 8 version is on the **[`develop`](https://github.com/khoivan88/open_enventory-modified_for_US/tree/develop)**
branch, the repository's default, so a plain `git clone` or *Code > Download ZIP* on the
front page gets it. The `master` branch, the old installation guides and
`install_open_enventory.sh` (which installs Felix's upstream release, not this fork) still
give you the old version.

## Requirements

- A supported Linux with a PHP that has the PHP2Shell fixes: e.g. Ubuntu 24.04 LTS,
  Debian 12/13, or Rocky/Alma Linux 9 with a PHP 8.2+ module stream (its default PHP 8.0 is too
  old). PHP 8.2 or newer is recommended (8.1 works but is end of
  life upstream). **Not CentOS 7**: it is end of life and its PHP is 5.4.
- Apache 2.4 with `mod_php` (or PHP-FPM), MariaDB (tested with 10.11; MySQL not tested).
- Keep PHP on its latest patch release. The 2026-12-17 releases (8.2.37, 8.3.38, 8.4.29,
  8.5.14) fix two bugs in `mod_php` (CVE-2026-151113, CVE-2026-150630) plus several others;
  PHP-FPM setups are not affected by those two.
- PHP extensions: `mysqli`, `gd`, `mbstring`, and `php-pear` (needed by the supplier
  price/SDS lookups).

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install apache2 libapache2-mod-php php-mysql php-gd php-mbstring php-pear mariadb-server git
```

## Safest way: upgrade a clone of your server

Open Enventory keeps each user as a MySQL/MariaDB account, so the easiest way to test with
your real data is to **clone the whole server or VM** (a snapshot in your cloud or
virtualization tool) and upgrade the clone. Keep the original running read-only, or
offline if your IT requires that, until the clone works.

On the clone:

1. **Back up** the database and the old program folder:
   ```bash
   sudo mysqldump --all-databases --routines > ~/oe-backup-$(date +%F).sql
   sudo cp -a /var/www/html/oe ~/oe-old-$(date +%F)   # adjust to your install folder
   ```
   If you already run OE's `backup_v2.sh` (Linux) or `backup_v3.bat` (Windows), which dump
   each database separately, run it once more now and keep that copy too.
2. **Upgrade the OS / PHP** to a supported version (above). The old OE will stop working at
   this point; that is expected.
3. **Put the new code in place** (replace `/var/www/html/oe` with your folder):
   ```bash
   cd /var/www/html
   sudo mv oe oe-php7
   sudo git clone --branch develop --single-branch https://github.com/khoivan88/open_enventory-modified_for_US.git oe
   git -C oe branch --show-current   # must print develop
   ```
   Without git, download the `develop` branch as a ZIP:
   ```bash
   wget https://github.com/khoivan88/open_enventory-modified_for_US/archive/refs/heads/develop.zip
   unzip develop.zip    # creates open_enventory-modified_for_US-develop/
   sudo mv open_enventory-modified_for_US-develop oe
   ```
4. **Copy your local settings** from the old folder if you changed them:
   - `lib_global_settings.php` (`db_server`, `customization`, proxy). Don't copy the whole
     file over the new one; re-apply your changed lines, since the new file has new settings.
   - your `lib_customization.<school>.php`, if you made one;
   - `chemdraw/ChemDraw-JS-License.xml`, if you use ChemDraw JS;
   - anything else you added (logos, uploaded files).
5. **PHP settings**: copy [`INSTALL/99-open_enventory-security.ini`](../INSTALL/99-open_enventory-security.ini)
   into PHP's `conf.d` folder. If PHP runs as PHP-FPM (not `mod_php`), also set
   `memory_limit = 512M`, `upload_max_filesize = 64M` and `post_max_size = 64M` there. With
   `mod_php`, `.htaccess` sets them when Apache has `AllowOverride Options`.
6. Restart: `sudo systemctl restart apache2` (and `php*-fpm` if used).
7. **Log in as `root`** with your database name. OE sends you to `update.php`: check what it
   lists, then confirm the update. It updates the database structure; in our test, user
   accounts and their passwords were kept. Do this once per database (group).
8. **Recalculate structure fingerprints** (once, for an existing database). Felix fixed the
   aryl-halide fingerprint in 2022; without this step, *contains* / *is similar to* structure
   searches miss every aryl halide saved by the old version. Details:
   [upgrade/ISSUE_arylhalide_substructure.md](upgrade/ISSUE_arylhalide_substructure.md).
   It cannot be done in SQL (phpMyAdmin): the fingerprints are computed by OE's PHP code.

   **Recommended, especially with PHP-FPM:** run it on the command line in the OE folder. It is
   not limited by the web server's timeouts, and any OS user that can read the OE folder can
   run it (it only connects to the database as MySQL `root`):
   ```bash
   cd /var/www/html/open_enventory         # your OE folder
   php fix_structures_cli.php --all         # asks for the MySQL root password
   # or: --db=name1,name2 ; for cron: OE_DB_ROOT_PASSWORD=... or --defaults-file=/root/.my.cnf
   ```
   By default it recalculates SMILES and fingerprints of molecules, reactants, reagents and
   products, prints progress every 1,000 molecules / 500 reactions and exits with a non-zero code
   on errors (`php fix_structures_cli.php --help` for options). About 3.5 ms per small molecule
   in our test (5,000 molecules and 300 reactions in 23 s).

   **Alternative, in the browser:** still as `root`, open
   `root_db_man.php?desired_action=fix_structures`, tick molecule, reactants, reagents,
   products, SMILES and fingerprint (leave *molfile* and *image* off), select all databases and
   start it. The page shows nothing until it is finished; on a large database Apache may give up
   first with **504 Gateway Timeout** (PHP-FPM usually keeps working in the background). Raise
   `ProxyTimeout` (or `Timeout`) for the OE site temporarily, e.g. `ProxyTimeout 3600`, reload
   Apache, and run it again: running it twice is harmless.
9. Go through the checklist below with the error log open. PHP errors are in Apache's log; with
   **PHP-FPM** they show up there as `AH01071: Got error 'PHP message: ...'` lines (depending on
   the pool's settings, also or instead in the FPM log):
   ```bash
   sudo tail -f /var/log/apache2/error.log
   sudo tail -f /var/log/php8.*-fpm.log          # PHP-FPM, if nothing shows up above
   ```

**Rolling back:** restore the VM snapshot, or put the `oe-php7` folder back and reload the
SQL backup on the old PHP version. Once the database is updated, don't point the old PHP 7
version at it.

## Fresh test install (no real data)

Same requirements; then get the `develop` branch (not `install_open_enventory.sh`, which installs
Felix's upstream release):

```bash
cd /var/www/html
sudo git clone --branch develop --single-branch https://github.com/khoivan88/open_enventory-modified_for_US.git oe
```

Copy `INSTALL/99-open_enventory-security.ini` into PHP's `conf.d` folder, restart Apache,
open `http://<server>/oe/`, and log in with a new database name, `root` as user and the
MariaDB root password. OE creates the database.

## What to check

- Log in as a normal user and as `root`; the old and the modern (Bootstrap 5) UI
  (*Settings > Personal settings*).
- Search by name, CAS and barcode; structure search; open, edit and save a container and a
  molecule.
- Add a chemical by CAS (supplier lookup), check that SDS and H/P statements are shown.
- Barcode terminal: borrow, return, move a container to another storage; the guest
  (*External borrow*) account.
- Import / Import and Edit / Delete multiple from an Excel file (try on a few rows first);
  barcode auto-generation; printing labels.
- Date display (*Settings > Date format*).
- Lab journal, if you use it.

## Reporting problems

Open an issue at
<https://github.com/khoivan88/open_enventory-modified_for_US/issues> with what you clicked,
what happened, a screenshot, the PHP version (`php -v`) and the lines that appeared in the
Apache error log at that moment. **Remove passwords and server addresses before posting.**
