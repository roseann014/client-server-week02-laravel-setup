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

![PHP Version](screenshots/PHP%20V.png)

### 2. Confirm Composer is installed

```powershell
composer --version
```
Returned Composer 2.10.2.

![Composer Version](screenshots/COMPOSER%20V.png)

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

![Laravel Version](screenshots/laravel%20version.png)

### 6. Confirm VS Code

Checked via VS Code's own "About" panel.

![VS Code](screenshots/VSCODE.png)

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
| `app/` | Contains models that interact with the database. |
| `routes/` | Organizes navigation throughout the application. |
| `resources/` | Stores CSS, JavaScript, and image resources before compilation. |
| `public/` | Contains images, CSS, JavaScript, and uploaded files. |
| `config/` | Manages mail, cache, sessions, authentication, and services.|
| `database/` | Contains seeders for inserting sample data. |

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
| 1 | PHP version check | `screenshots/PHP V.png` |
| 2 | Composer version check | `screenshots/COMPOSER V.png` |
| 3 | Laravel Framework version | `screenshots/laravel version.png` |
| 4 | Git version check | `screenshots/GIT.png` |
| 5 | MySQL version check | `screenshots/MYSQL.png` |
| 6 | VS Code environment | `screenshots/VSCODE.png` |
| 7 | Laravel dev server running | `screenshots/ARTISAN SERVE.png` |
| 8 | Customized homepage | `screenshots/HOMEPAGE.png` |

![PHP Version](screenshots/PHP%20V.png)
![Composer Version](screenshots/COMPOSER%20V.png)
![Laravel Version](screenshots/laravel%20version.png)
![Git Version](screenshots/GIT.png)
![MySQL Version](screenshots/MYSQL.png)
![VS Code](screenshots/VSCODE.png)
![Artisan Serve](screenshots/ARTISAN%20SERVE.png)
![Homepage](screenshots/HOMEPAGE.png)

---

## Reflection

Throughout this activity, I learned the fundamentals of Laravel and how it simplifies the development of modern web applications. Laravel is a PHP framework that follows the Model-View-Controller (MVC) architecture, which helps organize code into separate components. This structure makes applications easier to develop, understand, and maintain. I also learned how to install Laravel using Composer, configure the development environment, and create a basic project. In addition, I gained knowledge about routing, controllers, views, database migrations, models, and Blade templating. These features showed me how Laravel provides built-in tools that make web development faster, more organized, and more secure compared to writing everything from scratch.

While working on this activity, I encountered several challenges. One of the biggest difficulties was setting up the Laravel environment correctly. Installing Composer, configuring PHP, and making sure all the required dependencies were compatible took time and careful attention. There were also errors during the installation process, such as missing extensions or incorrect environment configurations. Another challenge was understanding the MVC architecture because it was different from the traditional way of writing PHP code. At first, it was confusing to determine where certain logic should be placed, whether in the model, controller, or view. However, by reading the documentation, watching tutorials, and practicing repeatedly, I gradually understood how each component works together. These challenges taught me the importance of patience, problem-solving, and continuous learning in programming.

Laravel is very important in client-server development because it provides an efficient way to build secure and scalable web applications. In a client-server architecture, the client sends requests while the server processes those requests and returns the appropriate response. Laravel handles this communication effectively through its routing system, controllers, middleware, and database management tools. It also includes built-in security features such as authentication, authorization, password hashing, CSRF protection, and SQL injection prevention. These features help developers create reliable applications while reducing security risks. Additionally, Laravel supports RESTful APIs, making it easier to connect web applications with mobile apps and other external systems.

The knowledge I gained from learning Laravel will be valuable in my future software development projects. As an aspiring IT professional, I now have a better understanding of how professional web applications are developed using a structured framework. This experience has strengthened my programming skills and introduced me to best practices in software development, such as writing clean code, organizing project files, and maintaining application security. In future projects, I can apply these concepts to develop more efficient, scalable, and maintainable systems. Overall, learning Laravel has increased my confidence in web development and has motivated me to continue improving my technical skills, knowing that these abilities will be beneficial in both academic projects and future professional work.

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