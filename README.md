Project Title
Mini Project 01: Professional Laravel Development Environment Setup

Introduction
Laravel is a free and open-source PHP web framework designed for building web applications following the MVC (Model-View-Controller) architectural pattern. It simplifies common tasks such as authentication, routing, sessions, and caching, making development faster and more organized.

Client-Server Technologies are the foundation of modern web systems — where the client (browser/device) sends requests, and the server processes and returns responses. This setup is essential for creating scalable, secure, and efficient applications.

The purpose of this project is to set up a complete and professional development environment, verify all required tools, create a basic Laravel application, and document the entire process properly using version control.

Objectives
✅ Install and configure all required development tools correctly
✅ Verify the versions of PHP, Composer, Laravel, Git, MySQL, and VS Code
✅ Create and run a new Laravel project successfully
✅ Customize the default homepage with personal information
✅ Organize files, screenshots, and documentation properly
✅ Use Git and GitHub for version control and project submission

Development Environment
| Tool / Component | Details |
|---|---|
| Operating System | *Windows 11* |
| PHP Version | *8.5.9* |
| Laravel Installer Version | *5.31.1* |
| Composer Version | *2.10.2* |
| Git Version | *2.51.0.windows.2* |
| MySQL Version | *8.0.46* |
| Visual Studio Code | *Latest Stable Version* |

Installation Steps
1. *Install PHP*: Download from windows.php.net, extract files, and add folder to System PATH. Verify using: php -v
2. *Install Composer*: Run the installer from getcomposer.org. Verify using: composer -V
3. *Install Laravel Installer*: Open CMD and run: composer global require laravel/installer. Verify using: laravel -V
4. *Install Git*: Download from git-scm.com and follow setup. Verify using: git --version
5. *Install MySQL*: Download MySQL Installer, install Server and Workbench. Verify using: mysql --version
6. *Install VS Code*: Download from code.visualstudio.com and install recommended extensions.
7. *Create Laravel Project*: Run: composer create-project laravel/laravel hello-laravel
8. *Run Application*: Go to project folder → run: php artisan serve → open http://127.0.0.1:8000

(All verification steps are shown in the Screenshots section below)

Project Structure
- **app/** – Contains the core code of the application (Models, Controllers, Middleware)
- **routes/** – Defines all URL paths and what code runs when a user visits a page
- **resources/** – Holds view files, CSS, JavaScript, and images used in the frontend
- **public/** – The entry point of the app; contains publicly accessible files like index.php
- **config/** – All configuration settings for database, app, mail, and other services
- **database/** – Stores database migrations, seeders, and SQLite database files

Problems Encountered
1. *PHP and Composer not recognized in CMD* – Even after installation, commands showed “not recognized as internal command”
2. *Default Laravel homepage not reflecting changes* – Edits made in VS Code did not appear on the browser immediately
3. *File extension error with README* – File automatically saved as .txt instead of .md causing display issues on GitHub

Solutions
1. *Fixed PATH variable*: Added the PHP folder and Composer’s vendor/bin folder to System Environment Variables, then restarted CMD
2. *Cleared cache and restarted server*: Ran php artisan optimize:clear and stopped/started php artisan serve again
3. *Showed file extensions in Windows*: Enabled “File name extensions” in the View tab, then renamed the file correctly to README.md

Screenshots
| Description | File Name |
|---|---|
| PHP Version Verification | php-version.png |
| Composer Version Verification | composer-version.png |
| Laravel Installer Version | laravel-version.png |
| Git Version | git-version.png |
| MySQL Version | mysql-version.png |
| Visual Studio Code Interface | vscode.png |
| Laravel Server Running | artisan-serve.png |
| Customized Laravel Homepage | hello-laravel-homepage.png |

Reflection
Throughout this activity, I learned that setting up a development environment requires patience and attention to detail. I realized that every tool must work together properly — if one is missing or misconfigured, the whole system will not run. I gained hands-on experience in troubleshooting common issues like path errors, file naming problems, and server configurations.

The challenges I faced taught me how to search for solutions, read documentation carefully, and understand how different technologies connect with one another. I learned that Laravel follows organized structures that make it easier to build and maintain large projects compared to plain PHP coding.

Laravel is very important in client-server development because it provides a solid foundation that handles security, database connections, and request handling efficiently. It bridges the gap between what the user sees and what happens behind the scenes on the server.

This knowledge will help me greatly in future projects because I now understand how to prepare my workspace properly before coding. Mastering version control with Git and GitHub will also help me collaborate better with classmates and developers, track changes safely, and build professional habits that are needed in the IT industry.

References
Laravel. (2024). Laravel Documentation. https://laravel.com/docs

PHP Group. (2024). PHP: Hypertext Preprocessor Documentation. https://www.php.net/docs.php

Composer. (2024). Composer Documentation. https://getcomposer.org/doc/

Git. (2024). Git Reference Manual. https://git-scm.com/doc
