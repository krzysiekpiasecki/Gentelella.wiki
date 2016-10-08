### Gentelella

Symfony skeleton application based on twitter bootstrap with user account.

<br>

![Screenshot](https://github.com/krzysiekpiasecki/Gentelella/blob/master/web/assets/images/screenshot.png)

<br>

### Demo

[Live preview on Heroku](https://gentelella.herokuapp.com)

<br>

### Main features

__functional__

- [x] Application template
- [x] User entity
- [x] Log in / Log out
- [x] Dashboard page
- [x] Profile page
- [x] Error pages (403, 404, 500)

__non-functional__

- [x] Symfony 3.x full stack web framework
- [x] Twitter Bootstrap
- [x] bower.json file
- [x] Heroku environment

<br>

### Requirements

- [x] MySQL or related
- [x] PHP
- [x] Composer
- [x] Bower

<br>

### Installing and running the application

You have to be running mysql server to successfully install and run the application.

> You have to be careful. The installation process will drop a local database named 'gentelella'.

Run shell commands:

```bash
$ composer create-project krzysiekpiasecki/gentelella gentelella "2.0-beta"
$ cd gentelella
$ php bin/console fos:user:create admin admin@example.com password --super-admin
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

After starting a HTTP server you can log into an application using given credentials:

- [x] user: admin
- [x] password: password

<br>

### Testing the application

From the root of the project run shell command

```bash
$ php vendor/bin/phpunit
```
