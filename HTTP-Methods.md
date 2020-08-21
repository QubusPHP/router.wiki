Sometimes you might need to create a route that accepts multiple HTTP verbs. For this you can use the `map` method. However, If you need to match all HTTP verbs, you can use the `any` method.

```php
$router->map(['GET', 'POST'], '/', function() {
  // ...
});

$router->any('test', function() {
  // ...
});
```