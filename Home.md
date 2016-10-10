### Gentelella

A Symfony skeleton application based on the twitter bootstrap with user account functionality

<br>

![Screenshot](https://github.com/krzysiekpiasecki/Gentelella/blob/master/web/assets/images/screenshot2.png)

<br>

### Live demo

[Gentelella on Heroku](https://gentelella.herokuapp.com)

<br>

### Main features

__functional__
- User account
- Log in / Log out
- Dashboard page
- Profile page,
- Contacts page,
- Calendar page,
- Error pages (403, 404, 500)

__non-functional__

- Symfony 3.x full stack web framework
- Application template based on the Twitter Bootstrap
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

Run the shell commands:

```bash
$ mysql
$ composer create-project krzysiekpiasecki/gentelella gentelella "2.0-beta"
$ cd gentelella
$ php bin/console fos:user:create admin admin@example.com password --super-admin
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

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