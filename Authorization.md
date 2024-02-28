# Default

In default Chronos installed without authorization, but in production must be set auth for normal uses.

Settings for middlewares in config `chronos.php`

```php
'middlewares' => [
  'web',
  // 'auth',
  // 'Tkachikov\Chronos\Http\Middleware\Authorize',
],
```

# Auth

If we installed other packages with auth (example: laravel/breeze) must be uncommitted `auth` middleware:

```php
'middlewares' => [
  'web',
  'auth',
  // 'Tkachikov\Chronos\Http\Middleware\Authorize',
],
```

# Custom auth

For setting auth only admin or only any users need uncommitted Chronos middleware:

```php
// ...
'middlewares' => [
  'web',
  'auth',
  'Tkachikov\Chronos\Http\Middleware\Authorize',
],
```
and change statements validation in ChronosServiceProvider in your project:

```php
protected function gate(): void
{
  Gate::define('viewChronos', function ($user) {
    return in_array($user->email, [
      //
    ]);
  });
}
```

Example for only any users:

```php
protected function gate(): void
{
  Gate::define('viewChronos', function ($user) {
    return in_array($user->email, [
      'admin@admin.com',
      'taylor@otwell.com',
    ]);
  });
}
```

Example for custom roles:

```php
protected function gate(): void
{
  Gate::define('viewChronos', function ($user) {
    return $user->isAdmin();
  });
}
```