## Requirements

To install this package you will need:
 - PHP ^5.6
 - Laravel 5.3+

## Install

You can install the package via composer:

```bash
$ composer require renatomarinho/laravel-page-speed
```
### Laravel 5.5 and up
 
Laravel 5.5+ uses Package Auto-Discovery, so doesn't require you to manually add the ServiceProvider.

### Laravel 5.4 or 5.3

In your **config/app.php** add `RenatoMarinho\LaravelPageSpeed\ServiceProvider::class` to providers array: 

```php
'providers' => [
    ...
    RenatoMarinho\LaravelPageSpeed\ServiceProvider::class,
],
```

### Publish configuration file

Copy the package config to your local config with the publish command:

`php artisan vendor:publish --provider="RenatoMarinho\LaravelPageSpeed\ServiceProvider"`