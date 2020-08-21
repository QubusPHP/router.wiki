You can dispatch a router by using [Laminas SapiEmitter](https://github.com/laminas/laminas-httphandlerrunner/blob/master/src/Emitter/SapiEmitter.php) and [Laminas Server Request Factory](https://github.com/laminas/laminas-diactoros/blob/master/src/ServerRequestFactory.php).

```php
/**
 * Step 4: Dispath the router.
 */
 use Laminas\Diactoros\ServerRequestFactory as Request;
 use Laminas\HttpHandlerRunner\Emitter\SapiEmitter as EmitResponse;

 return (new EmitResponse)->emit(
     $router->match(
         Request::fromGlobals(
             $_SERVER,
             $_GET,
             $_POST,
             $_COOKIE,
             $_FILES
         )
     )
 );

 /**
  * Or you can use the HttpPublisher:
  */
  use Laminas\Diactoros\ServerRequestFactory as Request;
  use Laminas\HttpHandlerRunner\Emitter\SapiEmitter as EmitResponse;
  use Qubus\Router\HttpPublisher;

  return (new HttpPublisher)->publish(
      $router->match(
          Request::fromGlobals(
              $_SERVER,
              $_GET,
              $_POST,
              $_COOKIE,
              $_FILES
          )
      ),
      null
  );
```