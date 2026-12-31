---
title: "Deployment"
description: "Deploy CakePHP applications to production. Configure security, optimize performance, set document root, manage dependencies, and run migrations."
---

# Deployment

Once your app is ready to be deployed there are a few things you should do.

## Moving files

You can clone your repository onto your production server and then checkout the
commit/tag you want to run. Then, run `composer install`. While this requires
some knowledge about git and an existing install of `git` and `composer`
this process will take care about library dependencies and file and folder
permissions.

Be aware that when deploying via FTP you will have to fix file and
folder permissions.

You can also use this deployment technique to setup a staging or demo-server
(pre-production) and keep it in sync with your local environment.

## Adjusting Configuration

You'll want to make a few adjustments to your application's configuration for
a production environment. The value of `debug` is extremely important.
Turning debug = `false` disables a number of development features that should
never be exposed to the Internet at large. Disabling debug changes the following
features:

- Debug messages, created with `pr()`, `debug()` and `dd()` are
  disabled.
- Core CakePHP caches duration are defaulted to 365 days, instead of 10 seconds
  as in development.
- Error views are less informative, and generic error pages are displayed
  instead of detailed error messages with stack traces.
- PHP Warnings and Errors are not displayed.

In addition to the above, many plugins and application extensions use `debug`
to modify their behavior.

You can check against an environment variable to set the debug level dynamically
between environments. This will avoid deploying an application with debug
`true` and also save yourself from having to change the debug level each time
before deploying to a production environment.

For example, you can set an environment variable in your Apache configuration:

    SetEnv CAKEPHP_DEBUG 1

And then you can set the debug level dynamically in **app_local.php**:

```php
$debug = (bool)getenv('CAKEPHP_DEBUG');

return [
    'debug' => $debug,
    .....
];
```

It is recommended that you put configuration that is shared across all
of your application's environments in **config/app.php**. For configuration that
varies between environments either use **config/app_local.php** or environment
variables.

## Check Your Security

If you're throwing your application out into the wild, it's a good idea to make
sure it doesn't have any obvious leaks:

- Ensure you are using the [Csrf Middleware](security/csrf#csrf-middleware) component or middleware.
- You may want to enable the [Form Protection Component](controllers/components/form-protection) component.
  It can help prevent several types of form tampering and reduce the possibility
  of mass-assignment issues.
- Ensure your models have the correct [Validation](core-libraries/validation) rules
  enabled.
- Check that only your `webroot/` directory is publicly visible, and that your
  secrets (such as your app salt, and any security keys) are private and unique
  as well.

## Set Document Root

Setting the document root correctly on your application is an important step to
keeping your code secure and your application safer. CakePHP applications
should have the document root set to the application's `webroot`. This
makes the application and configuration files inaccessible through a URL.
Setting the document root is different for different webservers. See the
[Url Rewriting](installation#without-url-rewriting) documentation for webserver specific
information.

In all cases you will want to set the virtual host/domain's document to be
`webroot/`. This removes the possibility of files outside of the webroot
directory being executed.

<a id="symlink-assets"></a>

## Improve Your Application's Performance

Class loading can take a big share of your application's processing time.
In order to avoid this problem, it is recommended that you run this command in
your production server once the application is deployed:

    php composer.phar dumpautoload -o

Since handling static assets, such as images, JavaScript and CSS files of
plugins, through the `Dispatcher` is incredibly inefficient, it is strongly
recommended to symlink them for production. This can be done by using
the `plugin` command:

    bin/cake plugin assets symlink

The above command will symlink the `webroot/` directory of all loaded plugins
to appropriate path in the app's `webroot/` directory.

If your filesystem doesn't allow creating symlinks the directories will be
copied instead of being symlinked. You can also explicitly copy the directories
using:

    bin/cake plugin assets copy

CakePHP uses `assert()` internally to provide runtime type checking and
provide better error messages during development. You can have PHP skip these
assertions by updating your `php.ini` to include:

```ini
; Turn off assert() code generation.
zend.assertions = -1
```

Skipping code generation for `assert()` will yield faster runtime performance,
and is recommended for applications that have good test coverage or that are
using a static analyzer.

## Deploying an update

On each deploy you'll likely have a few tasks to co-ordinate on your web server. Some typical ones
are:

1. Install dependencies with `composer install`. Avoid using `composer update` when doing deploys as you could get unexpected versions of packages.
2. Run database [migrations](migrations) with either the Migrations plugin
    or another tool.
3. Clear model schema cache with `bin/cake schema_cache clear`. The [Schema Cache Tool](console-commands/schema-cache)
    has more information on this command.

## Sequential HTTP workers

CakePHP 6 provides an experimental `Cake\Runtime\HttpWorker` for runtimes that
serve one request at a time in each worker. Existing PHP-FPM applications can
keep their current front controller.

The worker bootstraps the application and its plugins once. Each call to
`serve()` builds middleware, runs the request, closes the session and sends
the response. After a successful send it dispatches `Server.terminate`.
Cleanup also runs when middleware or the response sender throws.

### FrankenPHP

In a dedicated deployment, use this as the worker front controller in
`webroot/index.php` and configure [FrankenPHP worker mode](https://frankenphp.dev/docs/worker/)
to run that file. Set `App.fullBaseUrl` explicitly before starting the worker.

```php
<?php
declare(strict_types=1);

use App\Application;
use Cake\Runtime\HttpWorker;

require dirname(__DIR__) . '/vendor/autoload.php';

ignore_user_abort(true);
$worker = new HttpWorker(new Application(dirname(__DIR__) . '/config'));
$handle = $worker->serve(...);
while (frankenphp_handle_request($handle)) {
    gc_collect_cycles();
}
```

With no arguments, `serve()` reads the current request from globals and
emits the response through PHP. Restart workers when deploying code or
changing bootstrap configuration.

### RoadRunner and Swoole

A runtime that provides PSR-7 requests can supply a response callback.
For example, given a RoadRunner PSR-7 worker named `$http`, use the following
loop after loading the autoloader and creating the CakePHP worker.

```php
while ($request = $http->waitRequest()) {
    $worker->serve($request, $http->respond(...));
}
```

`HttpWorker::serve()` converts incoming PSR-7 requests automatically.
It uses the configured application base path and honors method overrides.
The converted request reads headers from the PSR-7 message, so headers
removed by earlier middleware stay removed. If you use `Server::run()`
directly, call `ServerRequestFactory::fromPsr7()` first when your middleware
needs a CakePHP request.

For Swoole, use an adapter that converts incoming requests to PSR-7 and writes
the PSR-7 response to the native response object. Disable overlapping requests
within each worker. Concurrent coroutines can access the same global state.

CLI runtimes need a session adapter for persistent browser sessions. For
stateless endpoints the default CLI session lasts for one request. To provide
a custom session, pass `ServerRequestFactory::fromPsr7($request, $session)`
from `Cake\Http` to `serve()`. The adapter must also handle session cookies.
If you send a response outside `serve()` and `Server::emit()`, call
`Server::terminate($request, $response)` on your server instance after sending.

### Reviewing application state

- Move request-dependent bootstrap code into middleware. Bootstrap runs
  before the first HTTP request is available.
- Register [scoped services](development/dependency-injection#scoped-services)
  for user, tenant and request data. Review plugins and shared objects for
  references to previous requests.
- Use the CakePHP event manager. Application and plugin `eventListeners()`
  run in their usual registration order during bootstrap. The worker resolves
  their handlers again on first use in each request. Keep event names and
  priorities stable and register stateful listeners as scoped services.
  Inspect tracked events before the request finishes.
- Configure tables with `TableLocator::setConfig()` and load them inside
  the request. The worker rejects preloaded tables, locators that do not
  extend `TableLocator`, and requests starting inside an open CakePHP
  transaction. This prevents sharing mutable tables across requests or
  rolling back transactions owned by the caller.
- The worker restores routing, configuration values, locale and database
  connection aliases. It rolls back open CakePHP database transactions.
  Objects stored in configuration, custom registries, external connections
  and application statics may still hold mutable state. Test with consecutive requests from different users.
- Let the runtime replace the process after an unhandled error. A failed
  cleanup can leave the worker unable to serve another request.
