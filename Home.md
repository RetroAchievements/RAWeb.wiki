RAWeb is a "flat" [PHP](http://www.php.net/) project, meaning requests to the server are handled by individual php files within the `public` folder. These files include `lib/bootstrap.php` which takes care of including all function libraries and classes that might be needed for processing requests.

Vendor libraries are pulled in by [Composer](https://getcomposer.org/), PHP's own dependency manager. 

[MySQL](https://dev.mysql.com/doc/refman/5.6/en/) is used as database engine.

Chat is a standalone [Node.js](https://nodejs.org/) application which handles real-time messaging.

### Directory Layout

Here's a rough overview of what can be found where:

```
/chat -> chat nodejs application
/lib -> bootstrap & main function libraries
/public -> scripts and assets exposed publicly
/src -> RA specific PHP classes, autoloaded by Composer
```

### Upcoming: Migrating the project to Laravel

This is a work in progress and being worked on in the [framework branch](https://github.com/RetroAchievements/RAWeb/tree/framework).

**For contributors:** please stick to the master branch for now until the framework branch is ready. This will require a fresh local setup eventually.