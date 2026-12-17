# Running on Windows without a WSL shell

Docker plus a WSL shell (`setup.sh`, see the README) is the main path. This
page covers two fallbacks:

- **Option A: native with Herd.** No Docker at all. Use it if Docker is too
  heavy for your machine. It is also the fastest of the three.
- **Option B: Docker Desktop from PowerShell.** The same containers as the
  main path, but you type the `setup.sh` steps yourself because the scripts
  are bash. It is slower, because the repo on `C:\` is mounted into Linux
  containers.

Do this first whichever option you pick, before cloning, or the shell scripts
break for everyone else:

```powershell
git config --global core.autocrlf input
```

# Option A: native with Herd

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

## Setup (Option A)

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

4. **Clone into Herd's sites folder** (`%USERPROFILE%\Herd`). Herd then serves
   the site at <http://uresearch.test>. If the repo lives somewhere else, run
   `herd link uresearch` inside it.

5. **Install dependencies and create `.env`:**

   ```powershell
   composer install
   copy .env.example .env
   ```

   Open `.env` and uncomment the **Windows native** block near the bottom.

6. **Set up the database.** This is safe to re-run and never wipes data:

   ```powershell
   composer setup
   ```

## Day to day (Option A)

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

# Option B: Docker Desktop from PowerShell

**You need:** Git and [Docker Desktop](https://docs.docker.com/desktop/). In
PowerShell, `docker info` must print without an error. You don't need PHP,
MySQL or a WSL distro; Docker Desktop's own backend is enough.

Every `./vendor/bin/sail artisan ...` in the README becomes
`docker compose exec -u sail laravel.test php artisan ...` here.

## Setup (Option B)

Run these in PowerShell from the repo folder:

```powershell
# 1. PHP dependencies, installed in a throwaway container
docker run --rm -v "${PWD}:/var/www/html" -w /var/www/html laravelsail/php83-composer:latest composer install --ignore-platform-reqs

# 2. .env (keep the Docker values; leave the "Windows native" block commented)
copy .env.example .env

# 3. Images, pulled one at a time so MySQL isn't starved of memory
docker compose pull mysql phpmyadmin mailpit
docker compose build

# 4. Start everything and wait until MySQL is healthy
docker compose up -d --wait

# 5. App key, then the database
docker compose exec -u sail laravel.test php artisan key:generate
docker compose restart laravel.test queue scheduler
docker compose exec -u sail laravel.test php artisan migrate --seed
```

Open <http://localhost:8000>, phpMyAdmin at <http://localhost:8080> and
Mailpit at <http://localhost:8025>.

A warning that `PWD` is not set is harmless. It only affects
links in error pages.

## Day to day (Option B)

```powershell
docker compose up -d        # start
docker compose down         # stop; your data survives
```

**After every `git pull` or branch switch** (this does the job of `sync.sh`):

```powershell
docker compose exec -u sail laravel.test composer sync
docker compose restart queue scheduler
```

The restart matters because the queue worker keeps the old code in memory.

`sync.sh` also copies any new setting a teammate added to `.env.example` into
your `.env`. On this path nothing does that for you, so after a pull, check
`.env.example` for new keys and copy them across by hand.

**To start over:**

```powershell
docker compose exec -u sail laravel.test php artisan migrate:fresh --seed
```

**If MySQL keeps exiting with code 137**, it is out of memory. Raise Docker
Desktop's memory limit (Settings → Resources, or `memory=6GB` under `[wsl2]`
in `%USERPROFILE%\.wslconfig` followed by `wsl --shutdown`).

# Gotchas (both options)

- **Case matters on Linux, not on Windows.** `use App\Modules\nureen\...` or
  `view('index')` pointing at `Index.blade.php` works on your machine and
  breaks in CI and on the server. Match the case of the file exactly.
- **Don't run the `.sh` scripts.** They need bash. Every task they cover has
  a `composer`, `php artisan` or `docker compose` equivalent above.
