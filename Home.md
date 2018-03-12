RAWeb is a "flat" [PHP](http://www.php.net/) project, meaning requests to the server are handled by individual php files within the `public` folder. These files include `lib/bootstrap.php` which takes care of including all function libraries and classes that might be needed for processing requests.

The project is encapsuled in a [Laravel](https://laravel.com/docs/) application to gradually extend and enhance the feature set of the application.

Vendor libraries are pulled in by [Composer](https://getcomposer.org/), PHP's own dependency manager. 

[MySQL](https://dev.mysql.com/doc/refman/5.6/en/) is used as database engine.

Chat is a standalone [Node.js](https://nodejs.org/) application which handles real-time messaging.

### Directory Layout

Here's a rough overview of what can be found where:

```
/chat -> chat nodejs application
/database -> initial database setup scripts, migrations & seeds 
/lib -> bootstrap & main function libraries
/public -> scripts and assets exposed publicly
/src -> PHP classes, autoloaded by Composer
/tests -> unit and acceptance tests run by PHPUnit
```
