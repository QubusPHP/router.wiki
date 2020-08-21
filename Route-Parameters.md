Parameters can be defined on routes using the `{keyName}` syntax. When a route matches a contained parameter, an instance of the `RouteParams` object is passed to the action.

```php
use Qubus\Router\RouteParams;

$router->map(['GET'], 'posts/{id}', function(RouteParams $params) {
    return $params->id;
});
```

If you need to add constraints to a parameter, you can pass a regular expression pattern to the `where()` method of the defined `Route`:

```php
$router->map(['GET'], 'post/{id}/comment/{commentKey}', function(RouteParams $params) {
    return $params->id;
})->where('id', '[0-9]+')->where('commentKey', '[a-zA-Z]+');

// or

$router->map(['GET'], 'post/{id}/comment/{commentKey}', function(RouteParams $params) {
    return $params->id;
})->where([
    'id', '[0-9]+',
    'commentKey', '[a-zA-Z]+',
]);
```

## Optional route Parameters

Sometimes you may want to use optional route parameters. To achieve this, you can add a `?` after the parameter name:

```php
$router->map(['GET'], 'posts/{id?}', function(RouteParams $params) {
    if (isset($params->id)) {
        // Parameter is set.
    } else {
        // Parameter is not set.
    }
});
```