### Gentelella

Symfony skeleton application based on twitter bootstrap with user account.

<br>

![Screenshot](https://github.com/krzysiekpiasecki/Gentelella/blob/master/web/assets/images/screenshot2.png)

<br>

### Demo

[Live preview on Heroku](https://gentelella.herokuapp.com)

<br>

### Main features

__functional__

- Application template
- User entity
- Log in / Log out
- Dashboard page
- Profile page
- Error pages (403, 404, 500)

__non-functional__

- Symfony 3.x full stack web framework
- Twitter Bootstrap
- bower.json file
- Heroku environment

<br>

### Requirements

- MySQL or related
- PHP
- Composer
- Bower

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

<br>

If your installation failed because of sql server you should manually install the assets.

```bash
$ bower install
```


After starting a HTTP server you can log into an application using given credentials:

- user: admin
- password: password

<br>

### Testing the application

From the root of the project run shell command

```bash
$ php vendor/bin/phpunit
```