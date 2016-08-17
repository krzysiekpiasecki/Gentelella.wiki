# Gentelella

Gentelella is a free to use Bootstrap admin template developed and maintained by Colorlib and Aigars Silkalns integrated into Symfony web application framework.


![Template preview](http://krzysiekpiasecki.github.io/Gentelella/img/preview.png)


<br>

### Live demo

[Live preview](https://gentelella.herokuapp.com/admin/index) is installed on Heroku.

<br>

### Requirements

- [PHP](http://php.net) - Scripting language that is especially suited to web development
- [Composer](https://getcomposer.org) - Dependency Manager for PHP
- [Bower](http://bower.io) - A package manager for the web

<br>

### Inside the application

- Symfony 3.x full stack framework

- Generic Symfony application layout based on Gentelella template for quick start

- Preview of full original Gentelella template

- Switching between the application and the original template preview

- Handling application errors with Gentelella error templates

- Managing front-end assets with the Bower manager via bower.json file

<br>

### Installing and running the application

To install and run the application locally execute the shell commands:

**Composer**
```bash
$ composer create-project krzysiekpiasecki/gentelella gentelella
$ cd gentelella
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

**Git**

```bash
$ git clone https://github.com/krzysiekpiasecki/Gentelella.git gentelella
$ cd gentelella
$ composer install
$ php bin/console server:run 127.0.0.1:8080 --env=prod
```

<br>

### Testing the application

From the root of the application run the shell command:

```bash
$ php vendor/bin/phpunit
```

<br>

### License
The MIT License - Copyright (c) 2016 Krzysztof Piasecki

<br>

### Credits

Gentelella - Admin template developed and maintained by Colorlib and Aigars Silkalns


