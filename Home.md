Welcome to the RAWeb wiki!

## Getting Started

RAWeb is a "flat" [PHP](http://www.php.net/) project, meaning requests to the server are handled by individual php files within the `public` folder. These files include `lib/bootstrap.php` which takes care of including all function libraries and classes that might be needed for processing requests.

Vendor libraries are pulled in by [Composer](https://getcomposer.org/), PHP's own dependency manager. 

[MySQL](https://dev.mysql.com/doc/refman/5.6/en/) is used as database engine.

Chat is a standalone [Node.js](https://nodejs.org/) application which handles real-time messaging.

__Directory Layout__

Here's a rough overview of what can be found where:

```
/chat -> chat nodejs application
/database -> initial database setup scripts, migrations & seeds 
/lib -> bootstrap & main function libraries
/public -> scripts and assets exposed publicly
/src -> PHP classes, autoloaded by Composer
/tests -> unit and acceptance tests run by PHPUnit
```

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

### Setup

**Windows**

__TBD (XAMPP?)__

**MacOS**

__TBD (brew/laravel valet)__

**Linux**

__TBD__

**Virtual environments**

Docker

__TBD__

Homestead

__TBD__

### Configuration

After installing all required software the site needs to be configured for your local needs.
A sensible set of default values is included in the environment configuration file (`.env`).

Copy `.env.example` to `.env`.

Windows:

	$ copy .env.example .env

MacOS/ Linux:

	$ cp .env.example .env

1. Enter the credentials of you local database instance
2. Adjust `APP_URL` (url path to where index.php can be found) and `IMAGES_URL` (where images are stored) to match your local setup.

### Install dependencies

First, the PHP dependencies have to be installed by using Composer. `composer.phar` is included and held up to date within the repository.

`composer.lock` includes the current state of dependencies and is therefor version controlled as well. This ensures that the production server has the exact same state of dependencies as the local instance.

To install all required dependencies run the following commands

	$ php composer.phar install

### Database setup

_TBD_ (run sql file/migrations and seed)

## Development

Please see the contribution guidelines (TBD).

__TBD (fork, run tests, pull request with issue reference)__

### Backend Development

#### Keep it up to date

After pulling commits from the repository there is a chance that composer dependencies were updated as well.
Run the following commands to stay up to date.

Install the current state of dependencies:

	$ php composer.phar install

Update dependencies themselves:

	$ php composer.phar update

Regenerate the autoloader file after making changes to the autoload configuration:

	$ php composer.phar dump-autoload

#### Testing

Run the tests by using PHPUnit.

	$ vendor/bin/phpunit 

### Frontend Development

__TBD (install npm dependencies, npm run watch, templating engine?)__

### Chat Development

__TBD (install npm dependencies, run server)__