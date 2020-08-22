Routes can be named so that their URL can be generated programatically:

```php
$router->map(['GET'], 'post/all', function () {})->name('posts.index');

$url = $router->url('posts.index');
```

If the route requires parameters, you can pass an associative array as a second parameter:

```php
$router->map(['GET'], 'post/{id}', function () {})->name('posts.show');

$url = $router->url('posts.show', ['id' => 123]);
```

If a parameter fails the regex constraint applied, a `RouteParamFailedConstraintException` will be thrown.