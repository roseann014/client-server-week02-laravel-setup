# Laravel Development Environment Setup

**Course:** Client-Server Technologies
**Activity:** Setting Up a Laravel Development Environment and Customizing the Default Homepage

---

## Table of Contents

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Tools and Requirements](#tools-and-requirements)
4. [Setup Process](#setup-process)
5. [Project Structure](#project-structure)
6. [Issues and Fixes](#issues-and-fixes)
7. [Screenshots](#screenshots)
8. [Reflection](#reflection)
9. [References](#references)
10. [Repository](#repository)

---

## Overview

Laravel is a PHP framework built around the Model-View-Controller (MVC) pattern, designed to make it easier to build organized, scalable web applications. It comes with tools already built in for routing, database handling, authentication, and rendering views, which cuts down on a lot of the repetitive setup work developers would otherwise have to do manually.

This activity centers on the client-server model, where a browser (the client) sends a request and a server processes it and sends something back. Laravel is built specifically to work within that exchange, which is what makes it a good starting point for learning how dynamic web applications are actually put together.

The goal of this project was to get a working Laravel environment running from scratch — installing PHP, Composer, Git, MySQL, and VS Code, generating a new Laravel project, tweaking the default homepage, and pushing everything to GitHub with a clear commit history. Along the way, this also meant running into (and fixing) the kind of setup issues that come up when configuring a new environment.

---

## Objectives

- Install and configure PHP, Composer, Laravel, Git, MySQL, and VS Code
- Understand how a Laravel project is organized and what each core directory is for
- Generate and run a new Laravel application using Artisan
- Edit the default Blade homepage to display personal/course details
- Set the application key and run initial database migrations
- Use Git/GitHub to track progress through the setup with meaningful commits
- Practice diagnosing and resolving errors that come up during installation

---

## Tools and Requirements

| Tool | Version Used | Role in the Project |
|---|---|---|
| OS | Windows | Development machine |
| PHP | 8.5.9 | Runs the application's server-side logic |
| Composer | 2.10.2 | Installs Laravel and manages PHP packages |
| Laravel | 13.24.0 | Framework the project is built on |
| Git | 2.55.0 | Tracks changes and syncs with GitHub |
| MySQL | 8.0.43 | Database engine |
| VS Code | 1.132.0 | Code editor used throughout |

**PHP** handled all the server-side execution — every request the Laravel app processed ran through it.

**Composer** was used to pull in Laravel itself and to manage/update the packages the project depends on.

**Git** kept a record of every meaningful change and kept the local copy synced with the GitHub repo.

**MySQL** was set up as the relational database Laravel's migration system would eventually write to.

**VS Code** served as the main editor for writing and reviewing code throughout setup.

---

## Setup Process

### 1. Confirm PHP is installed

```powershell
php -v
```
Returned PHP 8.5.9, confirming it was reachable from the command line.

![PHP Version](screenshots/php-version.png)

### 2. Confirm Composer is installed

```powershell
composer --version
```
Returned Composer 2.10.2.

![Composer Version](screenshots/composer-version.png)

### 3. Confirm Git is installed

```powershell
git --version
```
Returned Git 2.55.0.

![Git Version](screenshots/GIT.png)

### 4. Confirm MySQL is installed

```powershell
mysql --version
```
Returned MySQL Community Server 8.0.43.

![MySQL Version](screenshots/MYSQL.png)

### 5. Confirm the Laravel version inside the project

Run from inside the project folder:

```powershell
php artisan --version
```
Confirmed the project was running on Laravel Framework 13.24.0.

![Laravel Version](screenshots/laravel-version.png)

### 6. Confirm VS Code

Checked via VS Code's own "About" panel.

![VS Code](screenshots/vscode.png)

### 7. Create the Laravel project

```powershell
composer create-project laravel/laravel hello-laravel
```
This scaffolded a new project, `hello-laravel`, which was then opened directly in VS Code.

### 8. Set up the application config

```powershell
php artisan key:generate
```
This produced the encryption key Laravel needs to run, and the `.env`/config files were reviewed afterward to make sure nothing else was missing.

### 9. Set up the database

The project defaulted to SQLite. Since the database file didn't exist yet, it was created manually:

```powershell
New-Item database\database.sqlite -ItemType File
```

After enabling the needed SQLite extensions in the PHP config, migrations were run:

```powershell
php artisan migrate
```
This built out the initial set of Laravel database tables.

### 10. Start the development server

```powershell
php artisan serve
```
The app came up locally at `http://127.0.0.1:8000`.

![Artisan Serve](screenshots/ARTISAN%20SERVE.png)

### 11. Customize the homepage

Edited `resources/views/welcome.blade.php` to replace the default Laravel landing page with a simple page showing student and course info, plus a footer.

![Homepage](screenshots/HOMEPAGE.png)

### 12. Commit progress with Git

```powershell
git branch -M main
git add .
git commit -m "feat: initialize Laravel project"

git add screenshots
git commit -m "docs: add setup screenshots"

git add resources/views/welcome.blade.php
git commit -m "feat: customize Laravel homepage"
```

Each stage of the setup ended up with its own commit, so the Git log doubles as a timeline of the activity.

---

## Project Structure

| Directory | What's in it |
|---|---|
| `app/` | Core application logic — models, controllers, service providers |
| `routes/` | Route definitions; `routes/web.php` handles the main web routes |
| `resources/` | Blade views, CSS, and JS — includes the customized `welcome.blade.php` |
| `public/` | Publicly accessible files and the app's entry point |
| `config/` | Settings for the app, database, cache, mail, queues, sessions, filesystems |
| `database/` | Migrations, seeders, factories, and the SQLite database file |

---

## Issues and Fixes

| Problem | What happened | How it was resolved |
|---|---|---|
| Typed `.git` as a command | Got `bash: .git: command not found` in Git Bash | Realized `.git` is a hidden folder, not a runnable command — moved on |
| Port 8000 unavailable | `php artisan serve` couldn't bind to the default port | Laravel auto-assigned a different port; accessed the app there instead |
| "Nothing to migrate" message | Ran `php artisan migrate` and got no visible changes | Confirmed the migrations had already completed successfully in an earlier step |

---

## Screenshots

| # | Description | File |
|---|---|---|
| 1 | PHP version check | `screenshots/php-version.png` |
| 2 | Composer version check | `screenshots/composer-version.png` |
| 3 | Laravel Framework version | `screenshots/laravel-version.png` |
| 4 | Git version check | `screenshots/GIT.png` |
| 5 | MySQL version check | `screenshots/MYSQL.png` |
| 6 | VS Code environment | `screenshots/vscode.png` |
| 7 | Laravel dev server running | `screenshots/ARTISAN%20SERVE.png` |
| 8 | Customized homepage | `screenshots/HOMEPAGE.png` |

![PHP Version](screenshots/php-version.png)
![Composer Version](screenshots/composer-version.png)
![Laravel Version](screenshots/laravel-version.png)
![Git Version](screenshots/GIT.png)
![MySQL Version](screenshots/MYSQL.png)
![VS Code](screenshots/vscode.png)
![Artisan Serve](screenshots/ARTISAN%20SERVE.png)
![Homepage](screenshots/HOMEPAGE.png)

---

## Reflection

Setting this up made it clear that getting a Laravel project running takes more than just typing `composer create-project` — there's a whole chain of smaller checks (PHP version, extensions, database config, ports) that all have to line up first. Most of the errors I hit weren't really "broken" anything; they were just Laravel or the terminal telling me something specific was missing or misconfigured, and the fix was almost always smaller than the error message made it seem.

Working through `app/`, `routes/`, `resources/`, `public/`, `config/`, and `database/` also gave me a much clearer sense of where things actually live in a Laravel app and why the framework separates them the way it does. Editing `welcome.blade.php` specifically helped make Blade views feel less abstract — it's just PHP-flavored templating sitting inside a predictable folder structure.

Beyond the framework itself, this was good practice for the basic developer workflow: install dependencies, configure the environment, run the app, commit progress in stages. That workflow isn't unique to Laravel, so having gone through it here should make setting up other frameworks or environments later feel a lot less unfamiliar.

---

## References

- Laravel. (n.d.). *Laravel documentation*. https://laravel.com/docs
- Composer. (n.d.). *Composer documentation*. https://getcomposer.org/doc/
- Git. (n.d.). *Git documentation*. https://git-scm.com/doc
- PHP Documentation Group. (n.d.). *PHP manual*. https://www.php.net/docs.php

---

## Repository

Source code, screenshots, and full commit history are available at:
https://github.com/Dhenzelrainn/client-server-week02-laravel-setup