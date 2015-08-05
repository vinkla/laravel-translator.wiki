# Configuration

Laravel Translator requires configuration. To get started, you'll need to publish all vendor assets:
```bash
php artisan vendor:publish
```

This will create a `config/translator.php` file in your app that you can modify to set your configuration. Also, make sure you check for changes to the original config file in this package between releases.

This also creates a default locales migration in your `database/migrations` directory.

#### Locale Eloquent Model
This option `locale` is your full namespaced path for the `Locale` Eloquent object.

#### Locale Identifier Column
This option `column` is the column in your `locales` table which you want to compare the current set locale in your application. This column is compared with the `App::getLocale()` method to fetch the translations.

#### Fallback Support
This option `fallback` check whether you want to use the fallback translations if the current translation doesn't exist.