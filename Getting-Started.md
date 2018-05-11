## Requirements

- [PHP 7.1+](http://php.net/manual/en/)
- [MySQL 5.6+](https://dev.mysql.com/doc/refman/5.6/en/)
- [Node.js](https://nodejs.org/) (needed for frontend development/running the chat server)

We highly recommend using an editor/IDE with good PHP/Web Development support. 
- [Atom](https://atom.io/)
- [NetBeans](https://netbeans.org/)
- [PHPStorm](https://www.jetbrains.com/phpstorm/)
- [Sublime Text](https://www.sublimetext.com/) 
- [Visual Studio Code](https://code.visualstudio.com/)
- Emacs, Vim

## Running the site locally for development

To get the site up and running locally follow these steps according to your local environment.

### Development Environment Setup

**[XAMPP](https://www.apachefriends.org/download.html)** provides an easy setup to have PHP and MySQL/MariaDB on your system.

**XAMPP**

Edit php.ini (located at C:/php-7/php.ini on Windows) and uncomment the following
* extension=mysqli (around line 905)
* extension=pdo_mysql (around line 909)
* extension=curl (around line 894, needed for Facebook)

### Configuration

After installing all required software the site needs to be configured for your local needs.
A sensible set of default values is included in the environment configuration file (`.env`).

Copy `.env.example` to `.env`.

Windows:

	$ copy .env.example .env

MacOS/ Linux:

	$ cp .env.example .env

Adjust the contents of `.env` to match your local setup, the most important ones are:

1. `DB_*`: Enter the credentials of you local database instance
2. `APP_URL`: url path to where index.php can be found
3. `APP_STATIC_URL`: url to where static assets, like images, are stored. most likely the same as `APP_URL` in a local environment

### Install dependencies

First, the PHP dependencies have to be installed by using Composer. `composer.phar` is included and held up to date within the repository.

`composer.lock` includes the current state of dependencies and is therefor version controlled as well. This ensures that the production server has the exact same state of dependencies as the local instance.

To install all required dependencies run the following commands

	$ php composer.phar install

### Database setup

_TBD_ (run sql file/migrations and seed)

_**Parts of this page reference the framework branch that is currently in development. Those steps will not work with the current master branch. The [environment setup](https://github.com/RetroAchievements/RAWeb/wiki/Getting-Started#running-the-site-locally-for-development) however is universal.**_

## WIP framework branch: Quick Start

_Note: if you don't have PHP / MySQL running on your system yet please follow the setup guide below._

    # clone project to webroot
    git clone git@github.com:retroachievements/RAWeb.git RAWeb
    cd RAWeb

    # copy and modify .env file for your local environment
    # (use copy instead of cp command on Windows)
    cp .env.example .env

    # edit and adjust .env file contents 
    # (db credentials, app url, for static url use the same as app url)

    # install php dependencies
    php composer.phar install

    # generate local encryption key
    php artisan key:generate

    # setup and install database
    php artisan migrate

    # create fake data
    php artisan db:seed

    # refresh database
    php artisan migrate:fresh --seed

    # run feature and unit tests
    vendor/bin/phpunit

    # run server (a proper local webserver setup is recommended)
    php artisan serve

### WIP framework branch: Development Environment Setup

Please make sure that your system meets [Laravel's requirements](https://laravel.com/docs/5.6/installation#server-requirements). Alternatively you can run the site in a virtual machine, **[Homestead](https://laravel.com/docs/homestead)** as suggested in the Laravel docs.

On **Mac** you can also use **[Laravel Valet](https://laravel.com/docs/valet)**.

A **[Docker](https://www.docker.com/)** file will be provided in the repository as well if you prefer that option.
