# Client-Server Week 02 - Laravel Setup

## 1. Project Title

**Client-Server Week 02 - Laravel Setup**

---

## 2. Introduction

### Brief Overview of Laravel

Laravel is an open-source PHP web application framework that follows the Model-View-Controller (MVC) architecture. It provides built-in tools and features that simplify web application development, making coding faster, cleaner, and more organized.

### Importance of Client-Server Technologies

Client-server technology enables communication between users (clients) and the server. It is an essential concept in web development because it allows users to request information and receive responses through the internet. Laravel uses this architecture to create dynamic and interactive web applications.

### Purpose of the Project

The purpose of this project is to install and configure Laravel, create a basic Laravel application, customize the homepage, and learn how to manage projects using Git and GitHub.

---

## 3. Objectives

The objectives of this activity are:

1. To install and set up the Laravel framework successfully.
2. To understand the basic structure and components of a Laravel project.
3. To run a Laravel application using the Artisan development server.
4. To customize the default Laravel homepage with personal information.
5. To learn how to use Git and GitHub for version control and project management.

---

## 4. Requirements

Before running the project, make sure the following software is installed:

- PHP 8.x
- Composer
- Laravel 12.x
- Git
- MySQL
- Visual Studio Code

---

## 5. Installation

1. Clone the repository.

```bash
git clone https://github.com/Dhenzelrainn/client-server-week02-laravel-setup.git
```

2. Open the project directory.

```bash
cd client-server-week02-laravel-setup
```

3. Install the project dependencies.

```bash
composer install
```

4. Create the environment file.

```bash
copy .env.example .env
```

5. Generate the application key.

```bash
php artisan key:generate
```

6. Run the database migrations.

```bash
php artisan migrate
```

7. Start the Laravel development server.

```bash
php artisan serve
```

Open your browser and visit:

```text
http://127.0.0.1:8000
```

---

## 6. Project Structure

- **app/** – Contains controllers, models, middleware, and other application logic.
- **routes/** – Defines the application's web and API routes.
- **resources/** – Stores Blade templates and frontend assets.
- **public/** – Contains publicly accessible files and the application's entry point.
- **config/** – Stores configuration files.
- **database/** – Contains migrations, factories, and seeders.

---

## 7. Author

**Name:** Dhenzel Rain P. Cruz

**Course:** Bachelor of Science in Information Technology (BSIT)

**Subject:** Client-Server Technologies

## Requirements

- PHP 8.2+
- Composer
- Laravel 12