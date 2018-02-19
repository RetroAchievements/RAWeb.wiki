Please see the [Contribution Guidelines](https://github.com/RetroAchievements/RAWeb/wiki/Contribution-Guidelines).

## Keep it up to date

After pulling commits from the repository there is a chance that composer dependencies were updated as well.
Run the following commands to stay up to date.

Install the current state of dependencies:

	$ php composer.phar install

Update dependencies themselves:

	$ php composer.phar update

Regenerate the autoloader file after making changes to the autoload configuration:

	$ php composer.phar dump-autoload

## Testing

Run the tests by using PHPUnit.

	$ vendor/bin/phpunit 