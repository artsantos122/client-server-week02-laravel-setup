Project Title
Mini Project 01: Setting Up Professional Laravel Development Environment

Introduction
Laravel is one of the most popular open-source web frameworks written in PHP. It follows the Model-View-Controller (MVC) pattern, which helps developers write clean, organized, and maintainable code. It comes with built-in tools for routing, authentication, database handling, and more, making it easier to build modern web applications.

Client-Server Technologies form the backbone of how websites and applications work today. In this setup, the client sends requests, and the server processes them and sends back the right response. Understanding this relationship is very important for anyone who wants to build systems that work properly over the internet.

This project aims to install and configure all necessary tools, create a working Laravel application, and document the whole process clearly using version control and proper documentation.

Objectives
Successfully install and verify all required development software
Check and record the correct versions of PHP, Composer, Laravel, Git, MySQL, and VS Code
Create and run a new Laravel project locally
Edit the default page to show my personal details
Organize all files, images, and documentation properly
Use Git and GitHub to save and share my project

Development Environment
| Component | Details |
|---|---|
| Operating System | Windows 11 |
| PHP Version | 8.5.9 |
| Laravel Version | 5.31.1 |
| Composer Version | 2.10.2 |
| Git Version | 2.51.0 |
| MySQL Version | 8.0.46 |
| Visual Studio Code | Latest Version |

Installation Steps
1. *Install PHP*: Download the latest PHP version, extract it, and add its folder to the System PATH. Check if it works using php -v.
2. *Install Composer*: Run the installer file and follow the instructions. Confirm installation with composer -V.
3. *Install Laravel*: Use the command composer global require laravel/installer then verify with laravel -V.
4. *Install Git*: Download and run the setup file. Check version using git --version.
5. *Install MySQL*: Install the server and tools. Run mysql --version to confirm.
6. *Install VS Code*: Download and install the code editor for easier file management.
7. *Start Laravel Project*: Open CMD, go to your folder, and run composer create-project laravel/laravel hello-laravel.
8. *Run the App*: Enter the project folder and run php artisan serve. Open the link shown in your browser.

(All steps are proven with screenshots in the section below)

Project Structure
**app/** – Holds the main logic of the application like controllers and models
**routes/** – Contains all links or URLs that the application responds to
**resources/** – Stores the visual files such as HTML, CSS, and images
**public/** – The main folder accessible by anyone visiting the website
**config/** – Contains all settings for database, application, and other services
**database/** – Keeps database files, tables structure, and sample data

Problems Encountered
1. *Command not recognized* – Even after installing PHP and Composer, CMD did not recognize the commands
2. *Changes not showing* – When I edited the homepage, the old content still appeared in the browser
3. *File extension error* – My documentation file always saved as text file instead of the correct format

Solutions
1. *Updated System Path*: I added the correct folders to the Environment Variables and restarted my computer
2. *Restarted Server*: I stopped the running server and started it again to load the new changes
3. *Showed File Extensions*: I enabled the option to see file names properly so I could rename it correctly

Screenshots
| Description | File Name |
|PHP Version | php-version.png |
| Composer Version | composer-version.png |
| Laravel Version | laravel-version.png |
| Git Version | git-version.png |
| MySQL Version | mysql-version.png |
| Visual Studio Code | vscode.png |
| Server Running | artisan-serve.png |
| Custom Homepage | hello-laravel-homepage.png |

Reflection
Doing this activity taught me that setting up the environment is just as important as writing the code itself. I learned that every tool has a specific purpose and they all need to work together perfectly. At first, it was confusing when commands did not work right away, but looking for answers and reading instructions helped me understand how each part connects.

The hardest part for me was fixing the settings so that all programs could be found by the system. But once I got it right, I felt more confident moving forward. I realized that Laravel is designed to make development easier and more organized, which is very helpful in client-server systems where clarity and structure are needed.

This experience will be very useful for my future projects. I now know how to prepare my workspace properly, how to handle simple errors, and how to keep my work safe using version control. These are skills that I know will help me become a better developer as I continue my studies.

References
Laravel. (2026). Laravel Documentation. https://laravel.com/docs

The PHP Group. (2026). PHP Official Documentation. https://www.php.net/docs.php

Composer. (2026). Package Manager Documentation. https://getcomposer.org/doc/

Git. (2026). Git Documentation. https://git-scm.com/doc