If you'd rather use a class to group related route actions together you can pass a Controller String to `map()` instead of a closure. The string takes the format `{name of class}@{name of method}`. It is important that you use the complete namespace with the class name.

Example:

```php
// HelloWorldController.php
namespace \MyControllers;

class HelloWorldController
{
    public function sayHello()
    {
        return 'Hello World';
    }
}

// routes.php
$router->map(['GET'], 'hello-world', '\MyControllers\HelloWorldController@sayHello');
// or set default namespace
$router->setDefaultNamespace('\MyControllers');
$router->map(['GET'], 'hello-world', 'HelloWorldController@sayHello');
```