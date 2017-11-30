### Gentelella

A Symfony skeleton application with user account functionality based on the Twitter Bootstrap and Gentelella template.


<br>

![Screenshot](https://github.com/krzysiekpiasecki/Gentelella/blob/master/web/assets/images/screenshot2.png)

<br>

### Live demo

[Gentelella has been installed on Heroku cloud](https://gentelella.herokuapp.com)

Application has been deployed with credentials: ```admin``` ```password```

<br>

### Main features

__functional__
- User account
- Log in / Log out
- Dashboard page
- Profile page,
- Error pages (403, 404, 500)

__non-functional__

- Symfony 3.x full stack web framework
- Application templates based on the Twitter Bootstrap and Gentelella template
- bower.json file

<br>

### Requirements

- MySQL or related
- PHP
- Composer
- Bower

<br>


### Install and run the application

```bash
$ composer create-project krzysiekpiasecki/gentelella gentelella "dev-master"
$ cd gentelella
$ composer setup
$ composer test
$ php bin/console fos:user:create --super-admin
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

[See the INSTALL.md file](https://github.com/krzysiekpiasecki/Gentelella/blob/master/INSTALL.md)