It is common to group similar routes behind a common prefix. This can be achieved using Route Groups:

```php
$router->group(['prefix' => 'page'], function ($group) {
    $group->map(['GET'], 'route1', function () {}); // `/page/route1`
    $group->map(['GET'], 'route2', function () {}); // `/page/route2§`
});
```