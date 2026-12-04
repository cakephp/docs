---
title: "Middleware"
description: "Implement CakePHP middleware: wrap requests in reusable layers, handle PSR-15 middleware, configure error handling, and build HTTP pipelines."
---

# Middleware

Middleware objects give you the ability to 'wrap' your application in re-usable,
composable layers of Request handling, or response building logic. Visually,
your application ends up at the center, and middleware is wrapped around the app
like an onion. Here we can see an application wrapped with Routes, Assets,
Exception Handling and CORS header middleware.

![image](/middleware-setup.png)

When a request is handled by your application it enters from the outermost
middleware. Each middleware can either delegate the request/response to the next
layer, or return a response. Returning a response prevents lower layers from
ever seeing the request. An example of that is the AssetMiddleware handling
a request for a plugin image during development.

![image](/middleware-request.png)

If no middleware take action to handle the request, a controller will be located
and have its action invoked, or an exception will be raised generating an error
page.

Middleware are part of the new HTTP stack in CakePHP that leverages the PSR-7
request and response interfaces. CakePHP also supports the PSR-15 standard for
server request handlers so you can use any PSR-15 compatible middleware available
on [The Packagist](https://packagist.org).

## Middleware in CakePHP

CakePHP provides several middleware to handle common tasks in web applications:

- `Cake\Error\Middleware\ErrorHandlerMiddleware` traps exceptions from the
  wrapped middleware and renders an error page using the
  [Error & Exception Handling](../development/errors) Exception handler.
- [Cake\Http\Middleware\HostHeaderMiddleware](#host-header-middleware)
  validates the request host against the application's trusted hosts.
- `Cake\Routing\AssetMiddleware` checks whether the request is referring to a
  theme or plugin asset file, such as a CSS, JavaScript or image file stored in
  either a plugin's webroot folder or the corresponding one for a Theme.
- `Cake\Routing\Middleware\RoutingMiddleware` uses the `Router` to parse the
  incoming URL and assign routing parameters to the request.
- `Cake\I18n\Middleware\LocaleSelectorMiddleware` enables automatic language
  switching from the `Accept-Language` header sent by the browser.
- `Cake\Http\Middleware\EncryptedCookieMiddleware` gives you the ability to
  manipulate encrypted cookies in case you need to manipulate cookie with
  obfuscated data.
- `Cake\Http\Middleware\BodyParserMiddleware` allows you to decode JSON, XML
  and other encoded request bodies based on `Content-Type` header.
- [Cake\Http\Middleware\HttpsEnforcerMiddleware](../security/https-enforcer)
  requires HTTPS to be used.
- [Cake\Http\Middleware\CsrfProtectionMiddleware](../security/csrf) adds
  double-submit cookie based CSRF protection to your application.
- [Cake\Http\Middleware\SessionCsrfProtectionMiddleware](../security/csrf)
  adds session based CSRF protection to your application.
- [Cake\Http\Middleware\CspMiddleware](../security/content-security-policy)
  makes it simpler to add Content-Security-Policy headers to your application.
- [Cake\Http\Middleware\SecurityHeadersMiddleware](../security/security-headers)
  makes it possible to add security related headers like `X-Frame-Options` to
  responses.
- [Cake\Http\Middleware\RateLimitMiddleware](../controllers/middleware/rate-limit)
  provides configurable rate limiting to protect against abuse and ensure fair
  usage of resources.

## Using Middleware

Middleware can be applied to your application globally, to individual
routing scopes, or to specific controllers.

To apply middleware to all requests, use the `middleware` method of your
`App\Application` class. Your application's `middleware` hook method will be
called at the beginning of the request process, you can use the
`MiddlewareQueue` object to attach middleware:

```php
namespace App;

use Cake\Core\Configure;
use Cake\Error\Middleware\ErrorHandlerMiddleware;
use Cake\Http\BaseApplication;
use Cake\Http\MiddlewareQueue;

class Application extends BaseApplication
{
    public function middleware(MiddlewareQueue $middlewareQueue): MiddlewareQueue
    {
        // Bind the error handler into the middleware queue.
        $middlewareQueue->add(new ErrorHandlerMiddleware(Configure::read('Error'), $this));

        // Add middleware by classname.
        // As of 4.5.0 classname middleware are optionally resolved
        // using the DI container. If the class is not found in the
        // container then an instance is created by the middleware queue.
        $middlewareQueue->add(UserRateLimiting::class);

        return $middlewareQueue;
    }
}
```

In addition to adding to the end of the `MiddlewareQueue` you can do
a variety of operations:

```php
$layer = new \App\Middleware\CustomMiddleware;

// Added middleware will be last in line.
$middlewareQueue->add($layer);

// Prepended middleware will be first in line.
$middlewareQueue->prepend($layer);

// Insert in a specific slot. If the slot is out of
// bounds, it will be added to the end.
$middlewareQueue->insertAt(2, $layer);

// Insert before another middleware.
// If the named class cannot be found,
// an exception will be raised.
$middlewareQueue->insertBefore(
    'Cake\Error\Middleware\ErrorHandlerMiddleware',
    $layer,
);

// Insert after another middleware.
// If the named class cannot be found, the
// middleware will added to the end.
$middlewareQueue->insertAfter(
    'Cake\Error\Middleware\ErrorHandlerMiddleware',
    $layer,
);
```

If your middleware is only applicable to a subset of routes or individual
controllers you can use [Route scoped middleware](../development/routing#route-scoped-middleware),
or [Controller middleware](../controllers#controller-middleware).

### Adding Middleware from Plugins

Plugins can use their `middleware` hook method to apply any middleware they
have to the application's middleware queue:

```php
// in plugins/ContactManager/src/Plugin.php
namespace ContactManager;

use Cake\Core\BasePlugin;
use Cake\Http\MiddlewareQueue;
use ContactManager\Middleware\ContactManagerContextMiddleware;

class Plugin extends BasePlugin
{
    public function middleware(MiddlewareQueue $middlewareQueue): MiddlewareQueue
    {
        $middlewareQueue->add(new ContactManagerContextMiddleware());

        return $middlewareQueue;
    }
}
```

## Creating Middleware

Middleware can either be implemented as anonymous functions (Closures), or classes
which extend `Psr\Http\Server\MiddlewareInterface`. While Closures are suitable
for smaller tasks they make testing harder, and can create a complicated
`Application` class. Middleware classes in CakePHP have a few conventions:

- Middleware class files should be put in **src/Middleware**. For example:
  **src/Middleware/CorsMiddleware.php**
- Middleware classes should be suffixed with `Middleware`. For example:
  `LinkMiddleware`.
- Middleware must implement `Psr\Http\Server\MiddlewareInterface`.

Middleware can return a response either by calling `$handler->handle()` or by
creating their own response. We can see both options in our simple middleware:

```php
// In src/Middleware/TrackingCookieMiddleware.php
namespace App\Middleware;

use Cake\Http\Cookie\Cookie;
use Cake\I18n\Time;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Psr\Http\Server\MiddlewareInterface;

class TrackingCookieMiddleware implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler,
    ): ResponseInterface
    {
        // Calling $handler->handle() delegates control to the *next* middleware
        // In your application's queue.
        $response = $handler->handle($request);

        if (!$request->getCookie('landing_page')) {
            $expiry = new Time('+ 1 year');
            $response = $response->withCookie(new Cookie(
                'landing_page',
                $request->getRequestTarget(),
                $expiry,
            ));
        }

        return $response;
    }
}
```

Now that we've made a very simple middleware, let's attach it to our
application:

```php
// In src/Application.php
namespace App;

use App\Middleware\TrackingCookieMiddleware;
use Cake\Http\MiddlewareQueue;

class Application
{
    public function middleware(MiddlewareQueue $middlewareQueue): MiddlewareQueue
    {
        // Add your simple middleware onto the queue
        $middlewareQueue->add(new TrackingCookieMiddleware());

        // Add some more middleware onto the queue

        return $middlewareQueue;
    }
}
```

## Host Header Middleware

::: info Added in version 5.5.0
:::

`HostHeaderMiddleware` protects against Host header injection by validating the
host in the request URI.

In `src/Application.php`, import `Cake\Http\Middleware\HostHeaderMiddleware`
and add it to the middleware queue immediately after `ErrorHandlerMiddleware`,
before middleware that serves assets, routes requests, or redirects. If your
application already uses `App\Middleware\HostHeaderMiddleware` from the app
skeleton, switch its import to the core class and use the existing queue entry.

```php
$middlewareQueue->add(new HostHeaderMiddleware());
```

For a single hostname, explicitly set `App.fullBaseUrl` to an absolute HTTP
or HTTPS URL such as `https://example.com`. When `App.trustedHostPatterns` is
omitted or empty, the middleware trusts only the hostname in `App.fullBaseUrl`.

For multiple hosts, add `trustedHostPatterns` under `App` in `config/app.php`.

```php
'App' => [
    'trustedHostPatterns' => [
        '^example\.com$',
        '^[a-z0-9-]+\.preview\.example\.com$',
    ],
],
```

Patterns are case-insensitive regular expressions without delimiters. Use `^`
and `$` to match the entire host. Matching uses the host alone, regardless of
scheme or port. The example allows `example.com` and single-level subdomains
such as `feature-123.preview.example.com`.

A nonempty list defines the entire allowlist. Include your canonical hostname
in the list if you want to accept requests to it. `App.fullBaseUrl` is optional
for host validation when the list is nonempty. Absolute URL generation is
configured separately through `App.fullBaseUrl`.

The named constructor arguments `trustedHostPatterns` and `fullBaseUrl`
override their respective application settings. An explicit empty array
selects the base URL fallback even if `App.trustedHostPatterns` is configured.

```php
$middlewareQueue->add(new HostHeaderMiddleware(
    trustedHostPatterns: ['^example\.com$', '^api\.example\.com$'],
));
```

Validation runs in both debug and production modes. To allow any nonempty host
in local development, set `App.trustedHostPatterns` to `['*']` in
`config/app_local.php`.

An empty or untrusted request host results in HTTP 400. Invalid host
configuration, including a missing fallback URL or a regular expression that
fails to compile or run, results in HTTP 500. Malformed patterns also emit a
PHP warning.

## Routing Middleware

Routing middleware is responsible for applying your application's routes and
resolving the plugin, controller, and action a request is going to:

```php
// In Application.php
public function middleware(MiddlewareQueue $middlewareQueue): MiddlewareQueue
{
    // ...
    $middlewareQueue->add(new RoutingMiddleware($this));
}
```

## Encrypted Cookie Middleware

If your application has cookies that contain data you want to obfuscate and
protect against user tampering, you can use CakePHP's encrypted cookie
middleware to transparently encrypt and decrypt cookie data via middleware.
Cookie data is encrypted via OpenSSL using AES:

```php
use Cake\Http\Middleware\EncryptedCookieMiddleware;

$cookies = new EncryptedCookieMiddleware(
    // Names of cookies to protect
    ['secrets', 'protected'],
    Configure::read('Security.cookieKey'),
);

$middlewareQueue->add($cookies);
```

> [!NOTE]
> It is recommended that the encryption key you use for cookie data, is used
> *exclusively* for cookie data.

The encryption algorithms and padding style used by the cookie middleware are
backwards compatible with `CookieComponent` from earlier versions of CakePHP.

## Body Parser Middleware

If your application accepts JSON, XML or other encoded request bodies, the
`BodyParserMiddleware` will let you decode those requests into an array that
is available via `$request->getParsedData()` and `$request->getData()`. By
default only `json` bodies will be parsed, but XML parsing can be enabled with
an option. You can also define your own parsers:

```php
use Cake\Http\Middleware\BodyParserMiddleware;

// only JSON will be parsed.
$bodies = new BodyParserMiddleware();

// Enable XML parsing
$bodies = new BodyParserMiddleware(['xml' => true]);

// Disable JSON parsing
$bodies = new BodyParserMiddleware(['json' => false]);

// Add your own parser matching content-type header values
// to the callable that can parse them.
$bodies = new BodyParserMiddleware();
$bodies->addParser(['text/csv'], function ($body, $request) {
    // Use a CSV parsing library.
    return Csv::parse($body);
});
```
