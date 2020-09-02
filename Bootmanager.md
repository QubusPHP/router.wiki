Sometimes you might find it necessary to store urls in a database, file or similar. In this example, we want the url `/router/article/view/1/` to load the route `/router/hello-world/` which the router knows, because it's defined in the routing file (i.e. routes.php). Please note the that `/router` part of the url is an example of when the route is installed in a subdirectory. For this example, the route is installed in a subdirectory named `router`.

To interfere with the router, we create a class that implements the `Qubus\Router\Interfaces\RouterBootManagerInterface` interface. This class will be loaded before any other rules in routes.php and allow us to "change" the current route, if any of our criteria are fulfilled (like coming from the url `/router/article/view/1/`).
```php
<?php

namespace Mvc\App\Rules;

use Qubus\Router\Router;
use Qubus\Router\Http\Request;
use Qubus\Router\Interfaces\RouterBootManagerInterface;

class CustomRouterRules implements RouterBootManagerInterface
{

    /**
     * Called when router is booting and before the routes are loaded.
     *
     * @param \Qubus\Router\Router $router
     * @param \Qubus\Router\Http\Request $request
     */
    public function boot(Router $router, Request $request): void
    {
        $rewriteRules = [
            '/router/article/view/1/' => '/router/hello-world/'
        ];

        foreach ($rewriteRules as $url => $rule) {
            /**
             * If the current url matches the rewrite url, we use our custom route.
             */
            if ($request->getUrl()->getPath() === $url) {
                $request->setRewriteUrl($rule);
            }
        }
    }
}
```
The last thing we need to do, is to add our custom boot-manager to the `routes.php` file. You can create as many bootmanagers as you like and easily add them in your `routes.php` file.
```php
$router->addBootManager(new \Mvc\App\Rules\CustomRouterRules());
```