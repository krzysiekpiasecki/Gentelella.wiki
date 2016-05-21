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
    $ bower install
    $ php bin/console server:run 127.0.0.1:8080 [--env=prod]


```

Type the URL in your web browser

```

    http://127.0.0.1:8080

```

##### ! Bower
```html
If you are not familiar with bower manager visit the site http://bower.io
```

# Running tests

From the root of Gentelella project run shell command

```bash


    $ php ./vendor/bin/phpunit


```

# Include

- Base application layout for quick start.
- Full template preview inside an application.
- Switching between application and template.
- Error pages 403, 404, 500 (development and production)
- Managing front-end assets with bower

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