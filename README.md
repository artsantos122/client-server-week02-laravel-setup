Mini Project 01: Professional Laravel Development Environment Setup

Introduction
Laravel is a modern PHP web framework that follows the Model-View-Controller (MVC) pattern, making it easier and faster to build secure and scalable web applications. Client-Server Technologies are the foundation of web development — where the client sends requests, and the server processes and returns responses. This project aims to set up a complete local development environment for Laravel applications, following professional standards.

Objectives
1. Install and configure all required tools: PHP, Composer, Laravel, Git, MySQL, and Visual Studio Code.
2. Verify that every tool is installed correctly using command-line checks.
3. Create and run a working Laravel application locally.
4. Customize the default homepage with student information.
5. Use Git for version control and host the project on GitHub.
6. Document the entire process clearly using Markdown.

Development Environment
- *Operating System:* Windows 11
- *PHP Version:* 8.3.9
- *Composer Version:* 2.8.5
- *Laravel Installer Version:* 5.31.1
- *Git Version:* [Ilagay ang lumabas nung nag-type ka ng `git --version`]
- *MySQL Version:* 8.0.46
- *Visual Studio Code:* Latest Stable Version

Installation Steps
1. Downloaded PHP 8.x, set extension_dir, enabled required extensions (fileinfo, sqlite3, pdo_sqlite), and added PHP to System PATH.
2. Installed Composer globally and verified the installation.
3. Installed Laravel Installer via Composer: composer global require laravel/installer.
4. Installed Git and configured system PATH.
5. Installed MySQL Server 8.0 and added the bin folder to System PATH.
6. Installed Visual Studio Code for code editing.
7. Created Laravel project: composer create-project laravel/laravel hello-laravel.
8. Generated application key: php artisan key:generate.
9. Changed session driver to file in .env to avoid database errors.
10. Ran the server: php artisan serve.
11. Modified resources/views/welcome.blade.php to display student details.

Project Structure
- **app/** – Contains core application logic, models, and controllers.
- **bootstrap/** – Initializes the framework and loads configuration.
- **config/** – All configuration files for database, app, sessions, and more.
- **database/** – Stores database file, migrations, and seeders.
- **public/** – The entry point of the application and public assets.
- **resources/** – View files, CSS, and other frontend assets.
- **routes/** – Defines all application URLs and what they do.

Problems Encountered and Solutions
| Problem | Solution |
|---|---|
| fileinfo extension not found | Removed the semicolon ; before extension=fileinfo in C:\PHP\php.ini |
| mysql command not recognized | Added C:\Program Files\MySQL\MySQL Server 8.0\bin to System Environment Variables |
| Missing application key | Ran php artisan key:generate |
| SQLite driver not found | Enabled extension=sqlite3 and extension=pdo_sqlite in php.ini |
| No such table: sessions | Changed SESSION_DRIVER=database to SESSION_DRIVER=file in .env |

Screenshots
All verification and output screenshots are stored inside the **screenshots/** folder:
- php-version.png
- composer-version.png
- laravel-version.png
- git-version.png
- mysql-version.png
- vscode.png
- artisan-serve.png
- hello-laravel-homepage.png

Reflection
Setting up this Laravel development environment taught me that proper configuration is the most important part of development. I learned how to troubleshoot common issues like missing extensions, system path problems, and environment settings — skills that I will use in every project I build. I realized that Laravel simplifies many complex tasks, but understanding how each part works is still necessary. This activity showed me how client and server communicate, and how tools work together to create functional web applications. This experience gave me the confidence to handle more complex projects in the future, especially when working with databases, version control, and deployment.

References
- Laravel Documentation. (2026). Laravel - The PHP Framework For Web Artisans. https://laravel.com/docs
- PHP Documentation. (2026). PHP: Hypertext Preprocessor. https://www.php.net/docs.php
- Composer Documentation. (2026). Dependency Management for PHP. https://getcomposer.org/doc/
- Git Documentation. (2026). Git - Distributed Is Everyone’s Business. https://git-scm.com/doc