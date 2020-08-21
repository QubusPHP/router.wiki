The example below shows you how you can catch the request object.
```php
use Laminas\Diactoros\ServerRequest as Request;
use Laminas\Diactoros\Response\JsonResponse;

$router->get('/', function (Request $request) {
    return new JsonResponse([
        'method'            => $request->getMethod(),
        'uri'               => $request->getUri(),
        'body'              => $request->getBody(),
        'parsedBody'        => $request->getParsedBody(),
        'headers'           => $request->getHeaders(),
        'queryParameters'   => $request->getQueryParams(),
        'attributes'        => $request->getAttributes()
    ]);
});
```