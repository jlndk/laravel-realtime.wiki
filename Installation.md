
First add this package via composer:

``` bash
$ composer require jlndk/laravel-realtime
```

Then add the `RealtimeServiceProvider` to the `providers` array in `config/app.php`

``` php
Jlndk\LaravelRealtime\Providers\RealtimeServiceProvider::class,
```

After the service provider is added, you need to publish the relevant files:
``` bash
$ php artisan vendor:publish --tag=all
```

Finally add the `RealtimeEventServiceProvider` to the `providers` array in `config/app.php`

``` php
App\Providers\RealtimeEventServiceProvider::class,
```
