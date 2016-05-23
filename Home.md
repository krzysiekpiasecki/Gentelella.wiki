#Gentelella

Gentelella Admin theme is a free to use Bootstrap admin template developed and maintained by Colorlib and Aigars Silkalns integrated into Symfony full stack framework.

# Live demo

Before you want to install the Gentelella template inside a Symfony framework [see the live demo](https://gentelella.herokuapp.com/admin/index).


# Inside the repository

- Symfony 3.x full stack framework
- Generic Symfony application layout based on Gentelella template for quick start
- Preview of full Gentelella template
- Switching between the application and the template
- Handling application errors with Gentelella error pages (development and production)
- Managing front-end assets with the Bower manager via bower.json file


# Installing and running the Gentelella

__! BOWER REQUIRED__
```html
    If you are not familiar with Bower manager visit the site http://bower.io
```

### Installing with shell commands

```bash

    $ git clone https://github.com/krzysiekpiasecki/Gentelella.git
    $ cd Gentelella
    $ composer install

```

### Installing with the Composer

```bash
    $ composer create-project krzysiekpiasecki/gentelella
```

### Running the application
```bash
    $ php bin/console server:run 127.0.0.1:8080 --env=prod
```

Type the URL in your web browser

```
    http://127.0.0.1:8080
```

# Running tests

From the root of Gentelella project run shell command

```bash
    $ php ./vendor/bin/phpunit
```