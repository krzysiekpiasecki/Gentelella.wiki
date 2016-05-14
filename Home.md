#Gentelella

Gentelella Admin theme is a free to use Bootstrap admin template developed and maintained by [Colorlib](https://colorlib.com) and Aigars Silkalns integrated into Symfony full stack framework.

> This template uses the default Bootstrap 3 styles along with a variety of powerful jQuery plugins and tools to create a powerful framework for creating admin panels or back-end dashboards.

>Theme uses several libraries for charts, calendar, from validation, wizard style interface, off-canvas navigation menu, text forms, date range, upload area, form autocomplete, range slider, progress bars, notifications and much more.

# Installing and running the Gentelella

### Manual installation

Run shell commands

```bash


    $ git clone https://github.com/krzysiekpiasecki/Gentelella.git
    $ cd Gentelella
    $ composer install
    $ php bin/console server:run 127.0.0.1:8080 [--env=prod]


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

# Preview of Gentelella

### /admin
Entry point for developers with a single blank page

![Site](https://github.com/krzysiekpiasecki/Gentelella/blob/master/site_page.png)

### /template
Original Gentelella template for quick preview during development

![Site](https://github.com/krzysiekpiasecki/Gentelella/blob/master/template_page.png)

### 404 page 
Integrated into an application in a production mode

![Site](https://github.com/krzysiekpiasecki/Gentelella/blob/master/404_page.png)

### 500 page 

Integrated into an application in a production mode
![Site](https://github.com/krzysiekpiasecki/Gentelella/blob/master/500_page.png)




# Roadmap

#### v1.2
- Update to next release of Gentelella template,
- Installing assets via Bower,
- Installing as project via Composer,
- Adding 403 page.

#### v2.0
- Integration with MenuBundle,
- Integration with UserBundle.
- Integration with Gravatar.com