Installation and integration instructions
* [Composer](#composer)
* [Publish](#publish)
* [Trait](#trait)

## Composer
To install the package, use the composer dependency manager by running the following command:
``` bash
$ composer require darkjinnee/eloquent-filter
```

## Publish
Publish configuration file `config/eloquent-filter.php` by running the following Artisan command.  
Configuration file will be placed in your application's config directory:
```bash
$ php artisan vendor:publish --provider="Darkjinnee\EloquentFilter\EloquentFilterServiceProvider"
```

## Trait
Before you start filtering, your user model must use `Darkjinnee\EloquentFilter\Traits\Filterable` trait:
```php
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Darkjinnee\EloquentFilter\Traits\Filterable;

class User extends Authenticatable
{
    use Filterable, HasFactory, Notifiable;
}
```
