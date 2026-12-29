# 6.0 Migration Guide

CakePHP 6.0 contains breaking changes, and is not backwards compatible with 5.x.
Before attempting to upgrade to 6.0 first upgrade to 5.3+ and resolve all
deprecation warnings.

## Behavior Changes

- All datasource connections require the `username`, `password` and
  `database` keys as default values have been removed to prevent accidental
  privileged user usage.
- The `ORM.mapJsonTypeForSqlite` configuration option has been removed. The
  SQLite adapter will map all columns with `json` in their names to the
  `JsonType` by default.
- `Cake\View\Widget\FileWidget` was removed as it was redundant. The standard
  input widget will be used for file inputs in 6.x.
- `Text::uuid()` now generates UUID v7 complaint strings instead of UUID v4.
- `Cake\Event\Event::getSubject()` can now return `null` if the event has no
  subject instead of throwing an exception.

- `Model.buildValidator` is now dispatched before the named validation method,
  allowing listeners to register providers used by `Validator::add()`. Listeners
  that inspect rules added by `validationDefault()` must account for this order.

- Calling behavior methods directly on the table instance is now opt-in.
  Behaviors no longer expose their public methods as mixin methods on the
  table unless they are attached with the `implementedMethods` configuration
  set to `true`, a map of `alias => method` pairs, or a list of method names.

- The immutable `with*()` methods of `Response`, `ServerRequest`,
  `Client\Response`, `Cookie` and `Link` are marked with PHP's `#[NoDiscard]`
  attribute. Calling them without using the returned object now emits a warning.
- `StaticConfigTrait::parseDsn()` now URL-decodes all DSN components, including
  the username, password, host and database name. Percent-encode literal `%`
  characters in DSNs.

## Breaking Changes

### Dependencies

- CakePHP 6.0 requires `cakephp/chronos` 4.x. Review the Chronos 4 changes if
  your application uses Chronos classes directly.
- The test suite requires PHPUnit 13. Update `phpunit/phpunit` in your
  `composer.json` and review the PHPUnit 12 and 13 changelogs.

### Renamed Methods

Methods starting with a `_` have been renamed to **remove the leading underscore**.
You can find a full list of adjusted methods in the [cakephp/upgrade tool](https://github.com/cakephp/upgrade/blob/6.x/config/rector/sets/cakephp60.php).

Some methods have also been renamed to better reflect their purpose. These are:

| Class                                 | Old Method(s)                                       | New Method(s)                                          |
|---------------------------------------|-----------------------------------------------------|--------------------------------------------------------|
| `Cake\Collection\ExtractTrait`        | `_extract()`                                        | `extractColumn()`                                      |
| `Cake\Console\ConsoleOutput`          | `_write()`                                          | `writeStream()`                                        |
| `Cake\Form\Form`                      | `_execute()`                                        | `process()`                                            |
| `Cake\Http\Client`                    | `_sendRequest()`                                    | `processRequest()`                                     |
| `Cake\Http\ServerRequest`             | `_is()`                                             | `isType()`                                             |
| `Cake\Http\Client\Adapter\Stream`     | `_send()`                                           | `processRequest()`                                     |
| `Cake\Http\Cookie\Cookie`             | `resolveSameSiteEnum()`                             | `resolveSameSite()`                                    |
| `Cake\I18n\DateFormatTrait`           | `_parseDateTime()`                                  | `processDateTime()`                                    |
| `Cake\Mailer\Transport\SmtpTransport` | `_connect()`<br>`_disconnect()`                     | `connectSmtp()`<br>`disconnectSmtp()`                  |
| `Cake\ORM\Table`                      | `_saveMany()`<br>`_deleteMany()`                    | `doSaveMany()`<br>`doDeleteMany()`                     |
| `Cake\ORM\Behavior\TreeBehavior`      | `_moveUp()`<br>`_moveDown()`<br>`_removeFromTree()` | `doMoveUp()`<br>`doMoveDown()`<br>`doRemoveFromTree()` |
| `Cake\ORM\Association\HasMany`        | `_unlink()`                                         | `doUnlink()`                                           |
| `Cake\ORM\Query\SelectQuery`          | `_decorateResults()`<br>`_execute()`                | `ormDecorateResults()`<br>`ormExecute()`               |
| `Cake\Utility\Hash`                   | `_filter()`<br>`_merge()`                           | `doFilter()`<br>`doMerge()`                            |
| `Cake\Utility\Text`                   | `_wordWrap()`                                       | `doWordWrap()`                                         |
| `Cake\Utility\Xml`                    | `_fromArray()`<br>`_toArray()`                      | `doFromArray()`<br>`doToArray()`                       |
| `Cake\View\View`                      | `_render()`                                         | `renderFile()`                                         |
| `Cake\View\Helper\PaginatorHelper`    | `_numbers()`                                        | `buildNumbers()`                                       |

### Renamed Properties

Properties starting with a `_` have been renamed to **remove the leading underscore**.
You can find a full list of adjusted properties in the
[cakephp/upgrade tool](https://github.com/cakephp/upgrade/blob/6.x/config/rector/sets/cakephp60.php).

Some properties have also been renamed to better reflect their purpose. These are:

- `Cake\ORM\Entity`
  - `$_accessible` has been renamed to `patchable`
  - `$_fields` has been renamed to `dynamicFields`. Fields backed by declared
    class properties are no longer stored in this array.
- `Cake\View\View`
  - `$_helpers` has been renamed to `helperRegistry` as `$helpers` already exists to hold the configuration

### Renamed Classes

- `Cake\Database\DriverFeatureEnum` has moved to `Cake\Database\Enum\DriverFeature`.
- `Cake\Http\Cookie\SameSiteEnum` has moved to `Cake\Http\Cookie\Enum\SameSite`.
- The `Cake\Command\Helper` namespace has been removed. Use the
  `Cake\Console\Helper` namespace for `BannerHelper`, `ProgressHelper`,
  `TableHelper`, and `TreeHelper`.
- The `Cake\ORM\Query` class alias has been removed. Use
  `Cake\ORM\Query\SelectQuery`.
- `Cake\Container\DefinitionContainerInterface` has been renamed to
  `Cake\Container\ContainerInterface`.

### Method Signatures

- All fluent methods now declare a `static` return type. Update return types
  in overridden methods and interface implementations accordingly. This affects
  methods on classes and interfaces such as `Controller`, `Table`, `EntityInterface`,
  `EventInterface`, `Mailer`, and `ViewBuilder`. The
  [upgrade tool](https://github.com/cakephp/upgrade/blob/6.x/config/rector/sets/cakephp60.php)
  contains the full list.
- The following methods now return `void`: `ServerRequest::allowMethod()`,
  `Configure::load()`, `ResponseEmitter::emit()`, `Session::close()`,
  `Table::deleteOrFail()`, `Table::deleteManyOrFail()`,
  `FixtureInterface::insert()` and `truncate()`,
  and `ConsoleInputArgument::validateChoice()` and
  `ConsoleInputOption::validateChoice()`. Remove assignments and conditions
  that depend on their former return values. Handle exceptions where applicable.
- The controller callbacks `Controller::beforeFilter()`, `beforeRender()`,
  `afterFilter()` and `beforeRedirect()` now declare a `void` return type. Add
  `: void` to overrides in your controllers, including `ErrorController`.
- The callback parameters of `CsrfProtectionMiddleware::skipCheckCallback()`,
  `SessionCsrfProtectionMiddleware::skipCheckCallback()`, `View::cache()`,
  `TestCase::withErrorReporting()`, `Table::executeTransaction()`,
  `AttributeCollection::filter()`, `ValidationSet::allowEmpty()` and
  `ValidationSet::requirePresence()` now require a `Closure` instead of a general
  `callable`. `ResultSetFactory::getDtoHydrator()` now returns a `Closure`.
- Class constants in the core now declare types, for example
  `public const string BUILD_VALIDATOR_EVENT`. Subclasses that redefine these
  constants must declare a compatible type.
- Several methods that were previously only annotated with `@method` are now
  declared on their interfaces. Custom implementations must add them:
  - `CollectionInterface::any()`
  - `Datasource\QueryInterface::firstOrFail()` and `andWhere()`
  - `Database\Schema\CollectionInterface::listTablesWithoutViews()`
  - `TableSchemaInterface::column()`, `index()` and `constraint()`
  - `PluginInterface::events()`
- `CollectionInterface::groupBy()` has a new `bool $preserveKeys = false`
  parameter. Update custom collection implementations accordingly.
- `Table::updateAll()`, `deleteAll()` and `exists()` now accept
  `ExpressionInterface|Closure|array|string|null` for their conditions. Widen
  the parameter types of overrides.

### Console

- The `validChoice` method on `ConsoleInputArgument` and `ConsoleInputOption` has been renamed to `validateChoice`.
- `Cake\Console\ConsoleIoInterface` has been added and is implemented by
  `ConsoleIo`. The verbosity constants are defined on the interface. Type hints
  have changed from `ConsoleIo` to `ConsoleIoInterface` in
  `CommandInterface::run()`, `BaseCommand::run()`, `executeCommand()`,
  `beforeExecute()`, `afterExecute()`, `CommandRunner::run()`,
  `ConsoleOptionParser::parse()` and the `Cake\Console\Helper` constructor.
  Update the signatures of overridden methods.
- `ConsoleInputArgument::__construct()` no longer accepts an array of
  properties as its first argument. Pass the name as a string and use named
  arguments for the other properties, or use `ConsoleOptionParser::addArgument()`.

### Command

- Command args and io are now available as properties instead of them being
  passed down to the execute method. See the current state of
  [Commands](../console-commands/commands.md) for examples.
- `CommandInterface::run()` now has the signature
  `run(array $argv, ?ConsoleIoInterface $io = null): ?int`. Commands must extend
  `BaseCommand`; implementing `CommandInterface` alone is no longer sufficient
  for `CommandRunner`.
- `BaseCommand::displayHelp()` and `setOutputLevel()` no longer receive the
  arguments and io objects. Argument parsing has moved to the new
  `parseArguments()` hook, and `setIo()` is now public.
- `executeCommand()` reuses the calling command's io object when no io is
  passed, instead of creating a new `ConsoleIo`.
- Protected helper methods of core commands, such as
  `RoutesGenerateCommand::splitArgs()`, `I18nExtractCommand` and
  `PluginAssetsTrait` methods, no longer take `$args` and `$io` parameters.
  Update subclasses of core commands accordingly.

### Core

- Classes using `StaticConfigTrait` now provide their DSN class map by
  overriding `protected static function initDsnClassMap(): array`. The
  `$dsnClassMap` property is declared by the trait and initialized lazily, so
  redeclaring it in your class causes a fatal error. Use `getDsnClassMap()` to
  read the map.
- `EventAwareApplicationInterface::pluginEvents()` and
  `BaseApplication::pluginEvents()` have been removed.

### Event

- The signature of `EventManagerInterface::on()` has changed. The 2nd and 3rd
  parameters have been swapped. Calls which pass an options array as the 2nd
  argument will need to be updated to pass it as the 3rd argument instead or
  use named parameters.
- `EventList` no longer implements `ArrayAccess`. Use `hasEvent()`, iteration,
  or `add()` instead.
- `EventManager::callListener()` now takes a `Closure`, and listeners are
  stored as closures. This affects `EventManager` subclasses.

### Dependency Injection

- CakePHP now uses `Cake\Container\Container` by default and no longer requires
  `league/container`. Remove the old `App.container = 'cake'` config option. To use a
  custom container, set `App.container` to a class name implementing
  `Cake\Container\ContainerInterface`.
- Replace `Cake\Core\Container`, `Cake\Core\ContainerInterface` and
  `Cake\Core\ServiceProvider` with their `Cake\Container` equivalents.
- Auto-wiring and its resolution cache are enabled by default. Remove delegation
  to `League\Container\ReflectionContainer`; use `disableAutoWiring()` and
  `enableAutoWiring()` to configure the built-in resolver. See
  [Auto-wiring](../development/dependency-injection#auto-wiring) for details.
- `Container::defaultToShared()`, `enableAutoWiring()` and `disableAutoWiring()`
  return `static`. Update the return types of overrides accordingly.
- With auto-wiring enabled, `Container::has()` returns `true` for any class
  that can be autoloaded. Use `hasDefinition()` to check whether a service has
  been registered explicitly.

### Datasource

- `Datasource/Paging/PaginatedInterface` now extends `IteratorAggregate`
  instead of `Traversable`.
- `EntityTrait::isEmpty()` has been dropped in favor of `hasValue()`.

### Database

- The comparison methods on `Cake\Database\Expression\QueryExpression` have
  been renamed to match the predicate functions. The old names have been removed:

  | Previous method | New method |
  | --- | --- |
  | `eq()` | `equals()` |
  | `notEq()` | `notEquals()` |
  | `gt()` | `greaterThan()` |
  | `gte()` | `greaterThanOrEquals()` |
  | `lt()` | `lessThan()` |
  | `lte()` | `lessThanOrEquals()` |

  Update method calls and overrides in subclasses. Arguments, binding types,
  and fluent chaining keep their existing behavior. The
  [upgrade tool](6-0-upgrade-guide#upgrade-tool-use) includes these renames in its
  `cakephp60` rules. See
  [Building Conditions with Expressions](../orm/query-builder#building-conditions-with-expressions)
  for updated examples.

- Binary columns now use `binary` for fixed-length data and `varbinary` for
  variable-length data. In migration `addColumn()` calls, remove
  `'fixed' => true` from fixed-length `binary` columns, and change variable-length
  `binary` columns to `varbinary`. The `fixed` option is no longer used;
  `TableSchemaInterface::TYPE_VARBINARY` is available for the new type.

- The `Mysql` driver no longer detects MariaDB servers.
  `Mysql::isMariadb()`, `Mariadb::isMariadb()`, the `Mysql::SERVER_TYPE_*`
  constants and `Mysql::$serverType` have been removed. Use
  `'driver' => Mariadb::class` for MariaDB connections to get correct feature
  detection. `Mariadb::$featureVersionMap` has been renamed to
  `$featureVersions`.
- `FunctionsBuilder::cast()` now returns a `CastExpression` instead of a
  `FunctionExpression`.
- `ComparisonExpression`, `BetweenExpression`, `TupleComparison` and
  `StringExpression` now implement `TypedResultInterface`. When these
  expressions are selected as fields, comparison results are cast to booleans.
- `Query::newExpr()` has been removed. Use `expr()` instead.
- `TypeFactory::getMap()` no longer accepts a type argument. Use
  `getMapped()` to look up a single type.
- `Cake\Database\ConstraintsInterface` has been removed.
- `SchemaDialect` has been reworked for custom drivers: `listTablesSql()` is
  now protected and abstract, `listTablesWithoutViewsSql()` was added, and
  `describeColumns()`, `describeIndexes()`, `describeForeignKeys()`,
  `describeOptions()` and `columnDefinitionSql()` are abstract. The
  `describe*Sql()` and `convert*Description()` methods have been removed.

### Error

- `Debugger::outputMask()`, `setOutputMask()` and the `outputMask`
  configuration option have been removed. Sensitive keys are no longer masked
  in debug output.
- `dd()` now accepts any number of variables and dumps each of them. The
  `$showHtml` parameter has been removed.
- `ErrorLoggerInterface` now extends `Psr\Log\LoggerInterface`. Custom error
  loggers must implement the PSR-3 logging methods.

### Http

CakePHP now provides its own PSR-7 HTTP message implementations and no longer
requires `laminas/laminas-diactoros`. Replace direct uses of the following
Diactoros classes with their CakePHP equivalents, including in test fixtures:

| Previous class                                | Replacement                           |
|-----------------------------------------------|---------------------------------------|
| `Laminas\Diactoros\Uri`                       | `Cake\Http\Uri`                       |
| `Laminas\Diactoros\Stream`                    | `Cake\Http\Stream`                    |
| `Laminas\Diactoros\UploadedFile`              | `Cake\Http\UploadedFile`              |
| `Laminas\Diactoros\Response\RedirectResponse` | `Cake\Http\Response\RedirectResponse` |
| `Laminas\Diactoros\MessageTrait`              | `Cake\Http\MessageTrait`              |

CakePHP's PSR-17 factories now create CakePHP objects. Type against the PSR
interfaces when your code accepts multiple implementations. If your application
still uses other Diactoros classes or functions, declare
`laminas/laminas-diactoros` as a direct dependency. CakePHP also no longer requires
`laminas/laminas-httphandlerrunner`; declare it directly if your application uses it.

- `RequestFactory::createRequest()` now declares `Cake\Http\Client\Request`
  as its return type. `ResponseFactory::createResponse()` now declares
  `Cake\Http\Response`. The stream, URI, and uploaded-file factories return their
  corresponding CakePHP classes. Update overridden methods to use compatible
  return types.
- Custom HTTP client authentication strategies must implement
  `Cake\Http\Client\Auth\AuthenticationInterface`. Strategies used with the
  `proxy` option must also implement
  `Cake\Http\Client\Auth\ProxyAuthenticationInterface`. Update overrides of
  `Client::createAuth()` to return `AuthenticationInterface`. See
  [Custom Authentication Strategies](../core-libraries/httpclient#custom-authentication-strategies).
- `ServerRequestFactory::createServerRequest()` now declares
  `Cake\Http\ServerRequest` as its return type, and `Client::sendRequest()`
  declares `Cake\Http\Client\Response`.
- `Client::createRequest()`, `doRequest()`, `post()`, `put()`, `patch()`,
  `delete()`, `options()` and `trace()` now accept `array|string|null` for their
  `$data` argument. Update the signatures of overrides accordingly.
- `Client::createAuth()` no longer accepts an `$options` argument, and
  authentication classes are constructed with only the client. The deprecated
  `$options` argument of `Client\Auth\Digest::__construct()` has been removed.
- The HTTP client cookie jar follows RFC 6265 more closely. Cookies without a
  `Domain` attribute are only sent to the host that set them, IP hosts do not
  use suffix matching, path matching respects segment boundaries, and the
  default cookie path is the directory of the request path.
- `Client\Message::cookies()` has been removed. Use
  `Client\Response::getCookies()` instead.
- `ResponseEmitter::__construct()` has a new `$flushOutputBuffers` parameter
  and `emit()` has a new `?bool $bodyIsRange` parameter. Non-seekable bodies are
  streamed, and no body is sent for `1xx` and `205` responses.
- `CsrfProtectionMiddleware` no longer accepts unsalted hexadecimal CSRF
  tokens created by older CakePHP versions, and `isHexadecimalToken()` has been
  removed. Clients with an old token cookie receive a new token after a failed
  check.
- `Cookie::expand()` and `CookieCryptTrait` no longer parse the CakePHP 1.x
  `key|value,key2|value2` cookie format. Such values are returned as strings.
- The `$value` argument of `HttpException::setHeader()` is now required and no
  longer accepts `null`.
- When following a `303` redirect, the HTTP client now changes non-`HEAD`
  requests to `GET` and removes the request body and its associated headers.
  Redirects to a different scheme, host, or port remove the original
  `Authorization` and `Cookie` headers; matching cookies from the client's cookie
  jar are then applied. Relative redirect locations are resolved against the
  current request URL. Redirect targets must use HTTP or HTTPS and have a host.
- `Client\Response` now defaults to status `200` when constructed without a
  status line. Its body constructor argument accepts a string or
  `Psr\Http\Message\StreamInterface`; a supplied stream is used as-is.
- HTTP message header mutations validate header names and values. Invalid names,
  control characters in values, and empty value arrays throw
  `InvalidArgumentException`. Use `withoutHeader()` to remove a header.
- When the HTTP client decodes a gzip response body, it removes the
  `Content-Encoding` and `Content-Length` headers so they describe the decoded
  body. Invalid gzip data raises `Cake\Core\Exception\CakeException`.
- `CallbackStream` no longer extends the Diactoros implementation. Its callback
  runs once when the contents are read, and subsequent reads return an empty
  string. It cannot be rewound or read in chunks using `read()`.
- `JsonStreamResponse` validates its options when constructed and when calling
  `withStreamOptions()`. Invalid option types or values, such as an unsupported
  `format` or a non-positive `flushEvery`, throw `InvalidArgumentException`.

- Using `$request->getParam('?')` to get the query params is no longer possible.
  Use `$request->getQueryParams()` instead.
- The methods `_getCookies()`, `_getJson()`, `_getXml()`, `_getHeaders()`
  and `_getBody()` have been removed. Use/Overwrite their non-prefixed public alternative instead.

- URL parsing now uses PHP 8.5's `Uri\WhatWg\Url` and `Uri\Rfc3986\Uri`
  parsers. Review malformed or relative URL inputs and exception handling. In
  particular, `Client::createFromUrl()` can now throw
  `Uri\WhatWg\InvalidUrlException` for inputs previously rejected with
  `InvalidArgumentException`. See
  [Creating Scoped Clients](../core-libraries/httpclient#http_client_scoped_client).

### I18n

- `Number::DEFAULT_LOCALE` has been removed. `Number` falls back to
  `I18n::getLocale()` when no locale is given. Use `I18n::DEFAULT_LOCALE` if you
  need the constant.
- `DateTime::toQuarter(true)` is no longer supported. Use `toQuarterRange()`.
  `TimeHelper::toQuarter()` now always returns an integer.

### ORM

- The `_accessible` property inside Entities has been renamed to `patchable`
  to better reflect its purpose.
- `setAccess` method has been renamed to `setPatchable`.
- `getAccessible` method has been renamed to `getPatchable`.
- `isAccessible` method has been renamed to `isPatchable`.
- The `accessibleFields` option used in e.g. ORM Queries has been
  renamed to `patchableFields`.
- `TranslateTrait::translation()` now only retrieves an existing translation
  and returns `null` when none exists. Use `getOrCreateTranslation()` if the
  previous create-on-access behavior is needed.
- `SelectQuery::disableHydration()` has been removed. Use
  `Table::unhydratedFind()` to fetch arrays instead of entities.
- In the `associated` option of `newEntity()`, `patchEntity()` and `save()`,
  every string key that is not a known option (such as `onlyIds`, `validate`,
  `patchableFields`, `fields` or `atomic`) is treated as an association name.
  Previously only keys starting with an uppercase letter were treated as
  associations. Remove unknown option keys such as `accessibleFields`.
- `Association::__construct()` now has the signature
  `__construct(string $alias, Table $sourceTable, array $options = [])`, and
  `AssociationCollection::load()` takes the source table before `$options`.
  The `sourceTable` option is no longer used.
- `Table::getDisplayField()` no longer returns `null`.

### Router

- `RouteBuilder` has adjusted the signature of `scope()`, `prefix()`, `plugin()`
  and `resources()` so the 2nd and 3rd parameters have been swapped.
  We recommend using named parameters to prevent confusion and make the code more readable.
- The `$options` parameter of `RouteBuilder::plugin()` has been renamed to
  `$params`. The callbacks of `scope()`, `prefix()` and `plugin()` are now
  required and must be a `Closure`.
- `RouteBuilder::connect()` no longer accepts a `Route` instance. Use
  `RouteBuilder::add()` for prebuilt route objects. The first parameter of
  `connect()` and `redirect()` has been renamed from `$route` to `$template`.
- `Route::$keys`, `Route::$options` and `Route::$defaults` can no longer be
  modified outside the route class. `Route::hostMatches()` is now protected and
  has a new `$hostPattern` parameter, and `persistParams()` has a new `$persist`
  parameter.
- `RedirectRoute::$redirect` is now protected. String redirect targets are
  passed as the `_redirect` default instead of `redirect`.

### Utility

- The default placeholder format for `Text::insert()` has been changed.
  They now use `{foo}` instead of `:foo`. You can get the old
  behavior by using the `before` and `after` keys of `$options`.
- `Text::parseFileSize()` now uses `null` as the default for `$default`. When
  `$default` is `null` an exception is thrown for invalid sizes. Passing `false`
  is no longer allowed.

### Validation

- `ValidationRule` has been rewritten. Its constructor takes the rule closure,
  name, message, `on` condition, `last` flag and pass arguments, which are
  exposed as public readonly properties. `get()` and `isLast()` have been
  removed, and `process()` no longer receives the providers.
- Rule providers are now resolved when a rule is added with `Validator::add()`.
  Call `setProvider()` before adding rules that use the `provider` key.

### View

- `'escape'`/`'escapeTitle'` keys have now been separated cleanly into `escape` for escaping content/labels, and
  `'escapeAttributes'` for HTML attributes respectively. They also don't overlap anymore, so if you need to prevent escaping
  on content and attributes, make sure to set them both to false.
- `title` has been renamed to `content` in scopes where this is not an attribute, but content or label element, specifically:
  `'item'`/`itemWithoutLink` breadcrumb templates.
- `multicheckboxTitle` template of FormHelper is now `multicheckboxLabel`.

- `FormHelper` now defaults `nestedCheckboxAndRadio` to `false`, placing
  checkbox and radio inputs before their labels. Set it to `true` to retain
  nesting, or use `nestedInput` on individual controls. Review CSS selectors
  that depend on the old markup.
- The default `radioWrapper` template is now
  `<div class="radio">{{input}}{{label}}</div>`. Custom wrappers must include
  `{{input}}` as well as `{{label}}` when inputs are not nested.
- Multicheckbox option labels cannot be disabled. Use an array for label
  attributes when calling `multiCheckbox()`; direct `MultiCheckboxWidget`
  callers must also pass an array for `label`.
- The default FormHelper container templates have changed. `inputContainer` is
  now `<div class="{{containerClass}}">{{content}}{{error}}</div>`, and
  `inputContainerError` and `requiredClass` are empty by default. Containers no
  longer receive the input type, `required` or `error` CSS classes, and the
  `{{required}}` template variable has been removed. Set `requiredClass` to add
  a class to required controls, and define `inputContainerError` or
  `{type}Container` templates if your CSS depends on the old classes.
- `BreadcrumbsHelper::add()`, `prepend()` and `insertAt()` have renamed their
  `$title` parameter to `$content`. Crumb arrays passed to `addMany()` and
  `prependMany()` or returned by `getCrumbs()` use the `content` key instead of
  `title`. Passing an array of crumbs to `add()` or `prepend()` is no longer
  supported.
- `Cell::__construct()` is now `final`. Move constructor logic to
  `initialize()`.
- `MissingTemplateException` now requires a string filename as its first
  argument. `MissingElementException::__construct()` now takes the element name,
  file and search paths.
- `HtmlHelper::tableCells()` no longer accepts `true` for `$oddTrOptions` or
  `false` for `$evenTrOptions`. Use the `$useCount` and `$continueOddEven`
  parameters instead.
- `StringTemplate::addClass()` requires an array as its first argument and
  always returns an array.

## New Features

### AttributeResolver

- The new `Cake\AttributeResolver` package discovers and caches PHP attributes
  in your application and plugins. The `attributes list` and `attributes warm`
  commands inspect and prebuild the cache. See
  [Attribute Resolver](../core-libraries/attribute-resolver).

### Dependency Injection

- Parameter attributes implementing
  `Cake\Container\Attribute\ContextualAttributeInterface` can resolve values
  based on the parameter being injected. See
  [Contextual Attributes](../development/dependency-injection#contextual-attributes).

### Database

- Namespaced predicate functions build field-keyed conditions with bound values.
  They support comparisons, ranges, membership, null checks, and custom SQL
  operators. The returned immutable predicates can be reused across queries.
  See [Predicate Functions](../orm/query-builder#predicate-functions).

### Http

- The HTTP client supports live response bodies through the Stream adapter with
  the `stream` and `readTimeout` options. See
  [Streaming Responses](../core-libraries/httpclient#streaming-responses).
- `Client\Response::getJsonArray()` provides strict JSON array decoding, and
  `getJsonAs()` passes decoded data to an application-defined validating decoder.
  See [Reading JSON and XML Response Bodies](../core-libraries/httpclient#http-client-xml-json).

### Event

- Event subscriptions can now be declared on listener classes and methods with
  the repeatable `Cake\Event\Attribute\EventListener` attribute. Register them
  through `EventManager::registerAttributeListeners()` or
  `AttributeEventListenerConnector`, with support for constructor dependency
  injection and named event managers. See
  [Registering Listeners with Attributes](../core-libraries/events#registering-listeners-with-attributes)
  for configuration and examples.

### ORM

- Entities can now map fields to real class properties, including typed
  properties and PHP 8.4 asymmetric visibility/property hooks. When changing
  declared fields inside entity methods, continue to use `set()`/`patch()` if
  you need dirty tracking and related entity bookkeeping.

### Router

- Attribute routing is now available via `RouteBuilder::connectAttributes()` and the
  new `Cake\Routing\Attribute` namespace. Routes can be defined directly on controller
  classes and actions using PHP attributes such as `#[Get]`, `#[Post]`, `#[Scope]`,
  `#[Resource]`, and more. See [Attribute Routing](../development/attribute-routing)
  for full documentation.
- The application's **config/routes.php** file is now optional. Applications
  that only use attribute routing can remove it.

### View

- `HtmlString` and the `Cake\View\html()` function wrap trusted markup, while
  `HtmlString::render()` escapes ordinary strings and preserves values
  implementing the new `HtmlStringable` interface. Supported HtmlHelper and
  FormHelper content arguments accept these values without disabling escaping.
  See [Rendering Trusted HTML](../views#rendering-trusted-html) for usage and
  escaping rules.
- `TreeHelper` renders hierarchical data as nested HTML markup from MPTT rows,
  `find('threaded')` results, or flat rows with a level field. It supports
  marking the active path, hiding unrelated branches, splitting long lists, and
  adding item attributes. See [Tree](../views/helpers/tree).
