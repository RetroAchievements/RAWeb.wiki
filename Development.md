Please see the contribution guidelines (TBD). -> _TBD (fork, run tests, pull request with issue reference)_

## Backend Development

### Keep it up to date

After pulling commits from the repository there is a chance that composer dependencies were updated as well.
Run the following commands to stay up to date.

Install the current state of dependencies:

	$ php composer.phar install

Update dependencies themselves:

	$ php composer.phar update

Regenerate the autoloader file after making changes to the autoload configuration:

	$ php composer.phar dump-autoload

### Testing

Run the tests by using PHPUnit.

	$ vendor/bin/phpunit 

## Frontend Development

_TBD (install npm dependencies, npm run watch, templating engine?)_

## Chat Development

__TBD (install npm dependencies, run server)__