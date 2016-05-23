#Gentelella

Gentelella Admin theme is a free to use Bootstrap admin template developed and maintained by [Colorlib](https://colorlib.com) and Aigars Silkalns integrated into Symfony full stack framework.

# Gentelella preview

Before you want to install the Gentelella template inside a Symfony framework take a look into [live demo](https://gentelella.herokuapp.com/admin/index) 


# Inside the repository

- Symfony 3.x full stack framework
- Generic Symfony application layout based on Gentelella template for quick start
- Preview of full Gentelella template
- Switching between the application and the template
- Handling application errors with Gentelella error pages (development and production)
- Managing front-end assets with the Bower


# Installing and running the Gentelella

### Manual installation

Run shell commands

```bash


    $ git clone https://github.com/krzysiekpiasecki/Gentelella.git
    $ cd Gentelella
    $ composer install
    $ bower install
    $ php bin/console server:run 127.0.0.1:8080 [--env=prod]


```

Type the URL in your web browser

```
    http://127.0.0.1:8080
```

__! Bower__
```html
    If you are not familiar with bower manager visit the site http://bower.io
```

# Running tests

From the root of Gentelella project run shell command

```bash


    $ php ./vendor/bin/phpunit


```