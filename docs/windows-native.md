# Running natively on Windows (no Docker, no WSL)

Docker/WSL (`setup.sh`) is the main path. Use this one if Docker is too heavy
for your machine or you just can't get it working. Both end in the same app
with the same seeded accounts.

## What replaces what

| Docker service | Native replacement |
|---|---|
| app (PHP 8.3) | [Laravel Herd](https://herd.laravel.com/windows), free tier |
| mysql 8.4 | [MySQL 8.4 Community Server](https://dev.mysql.com/downloads/mysql/) |
| redis (queue) | none, the queue uses the `jobs` table in MySQL |
| queue worker | `php artisan queue:work` in a terminal |
| scheduler | `php artisan schedule:work` in a terminal |
| mailpit | [Mailpit](https://github.com/axllent/mailpit/releases) `.exe` |
| phpmyadmin | HeidiSQL or MySQL Workbench, connected to `127.0.0.1:3306` |

## First-time setup

1. **Install Herd.** It includes PHP 8.3 and Composer. Check it in a new
   PowerShell window with `php -v` and `composer -V`.

2. **Install MySQL 8.4.** Then create the database and user from `.env.example`
   by running this in the MySQL shell (`mysql -u root -p`):

   ```sql
   CREATE DATABASE uresearch;
   CREATE USER 'uresearch'@'localhost' IDENTIFIED BY 'secret';
   GRANT ALL ON uresearch.* TO 'uresearch'@'localhost';
   ```

3. **Run Mailpit.** Download the Windows build, unzip it and run `mailpit.exe`.
   The inbox is at <http://localhost:8025>.

4. **Set Git to keep LF line endings.** Do this before cloning, or the shell
   scripts break for everyone else:

   ```powershell
   git config --global core.autocrlf input
   ```

5. **Clone into Herd's sites folder** (`%USERPROFILE%\Herd`). Herd then serves
   the site at <http://uresearch.test>. If the repo lives somewhere else, run
   `herd link uresearch` inside it.

6. **Install dependencies and create `.env`:**

   ```powershell
   composer install
   copy .env.example .env
   ```

   Open `.env` and uncomment the **Windows native** block near the bottom.

7. **Set up the database.** This is safe to re-run and never wipes data:

   ```powershell
   composer setup
   ```

## Day to day

Herd serves the site by itself. Keep two terminals open in the repo:

```powershell
php artisan queue:work      # sends queued emails and notifications
php artisan schedule:work   # runs the scheduled checks (e.g. Hani's notice checks)
```

Without `queue:work`, emails never arrive and no error appears. If something
"didn't send", check this first.

Keep Mailpit running as well.

**After every `git pull` or branch switch** (this does the job of `sync.sh`):

```powershell
composer sync
```

**To start over** (drops every table and reseeds):

```powershell
php artisan migrate:fresh --seed
```

## Gotchas

- **Case matters on Linux, not on Windows.** `use App\Modules\nureen\...` or
  `view('index')` pointing at `Index.blade.php` works on your machine and
  breaks in CI and on the server. Match the case of the file exactly.
- **Don't run the `.sh` scripts.** They're for Docker/WSL. Every task they
  cover has a `composer` or `php artisan` equivalent above.
