### Gentelella

Symfony web application with excellent admin template

<br>

![Screenshot](https://github.com/krzysiekpiasecki/Gentelella/blob/master/web/assets/images/screenshot.png)

<br>

### Live demo

[Gentelella application is installed on Heroku](https://gentelella.herokuapp.com).

To log into the application use credentials: <strong>admin</strong> <strong>password</strong>

<br>

### Requirements

- [MySQL or related](https://dev.mysql.com/downloads/mysql) - Relational database management system.
- [PHP](http://php.net) - Scripting language that is especially suited to web development.
- [Composer](https://getcomposer.org) - Dependency Manager for PHP.
- [Bower](http://bower.io) - A package manager for the web assets.

<br>

### Inside the application

- Symfony 3.x full stack web framework
- Managing front-end assets with the Bower manager via bower.json file
- Generic application layout.
- Login and logout user from the application.
- Handling application errors with error templates.
- Foundation template preview.


<br>

### Installing and running the application

You have to be running mysql server to successfully install and run the application.

> You have to be careful. The installation process will drop a local database named 'gentelella'.

Run shell commands:

```bash
$ composer create-project krzysiekpiasecki/gentelella gentelella
$ cd gentelella
$ php bin/console fos:user:create admin admin@example.com password --super-admin
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

After starting a HTTP server you can log into an application using given credentials:

- user: admin
- password: password


<br>

### Testing the application

From the root of the application run the shell command:

```bash
$ php vendor/bin/phpunit
```