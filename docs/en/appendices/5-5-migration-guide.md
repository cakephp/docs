# 5.5 Migration Guide

The 5.5.0 release is backwards compatible with 5.0. It adds new functionality
and introduces new deprecations. Any functionality deprecated in 5.x will be
removed in 6.0.0.

## Upgrade Tool

The [upgrade tool](../appendices/migration-guides) provides rector rules for
automating some of the migration work. Run rector before updating your
`composer.json` dependencies:

```text
bin/cake upgrade rector --rules cakephp55 <path/to/app/src>
```

## Behavior Changes

### Console

- `--quiet` now also skips options defined with `prompt`. Previously these
  were asked while arguments were parsed, before `--quiet` took effect. A
  required option left without a value now fails with the usual missing option
  error instead of waiting for input.
- Commands are switched to non-interactive mode before `initialize()` runs, so
  prompts in `initialize()` respect `--quiet` and `--no-interaction` too.

### Database

- `Postgres` driver does not transform `CONCAT()` function expressions into `||` operations.
- `Postgres` driver does not transform `JSON_VALUE()` function expression into `JSONB_PATH_QUERY()`
  for versions 17 and newer.
- `BoolType` converts `t` to true to support how PostgreSQL returns boolean values from `JSON_VALUE()`.

### Http

- HTTP method overrides from `_method` or `X-Http-Method-Override` are normalized
  to uppercase. Invalid syntax and non-string values now raise
  `BadRequestException` (HTTP 400). See
  [HTTP Method Overrides](../controllers/request-response#http-method-overrides).

### ORM

- Joined association fields and contained association conditions now use the
  association name when registering column types. When the association name
  differs from the target table alias, such as when using `targetTable` or
  calling `Table::setAlias()`, fields such as datetime columns are now correctly
  converted to their PHP types instead of remaining strings.
- `Cake\ORM\Query\CommonQueryTrait::addDefaultTypes()` now accepts an optional
  second parameter, `?string $alias = null`, to register column types under a
  specific alias. It defaults to the table alias. Query subclasses overriding
  this method must add the optional parameter to their signature and pass it
  through when calling `parent::addDefaultTypes()`.

### Routing

- ``RouteBuilder::fallbacks()`` now emits a warning when used with debug
  mode disabled. Routing fallbacks are not intended for production as they can allow
  scoped middleware to be bypassed. Instead of using fallbacks, you should
  declare all your routes explicitly.

## Deprecations

### Database

- `Cake\Database\Driver\Mysql::isMariaDb()` is deprecated. You should upgrade to
  the dedicated MariaDb driver instead.

### ORM

- `SelectQuery::projectAs()`, `SelectQuery::getDtoClass()` and
  `SelectQuery::isDtoProjectionEnabled()` are deprecated. Use
  `Table::projectAs()` or `Table::projectOne()` instead.

## New Features

### Database

- MariaDb now has a dedicated driver class. To upgrade your application change
  `mysql://` to `mariadb://` in your database connection configuration.
- MySQL `string`, `char`, `text` and `uuid` columns now support a `charset`
  option. See [MySQL Column Character Sets](../orm/schema-system#mysql-column-character-sets).
- `Cake\Database\Expression\JsonPathExpression` was added. This expression
  object provides a fluent interface for defining JSON path expressions.
- `FunctionsBuilder::jsonValue()` accepts a `returnType` parameter to allow
  setting the return type without `JosnPathExpression`. The return type from
  the path expression is used if not set.
- `FunctionsBuilder::jsonExists()` was added.

### Console

- `ConsoleIo::isInteractive()` was added.
- `--no-interaction` was added to the default command options. It disables
  prompts, which answer with their default value, while keeping the normal
  output level. Unlike `--quiet` it does not hide output. If your application
  already defines a `no-interaction` option, you can remove it, or keep it.
  The option definition in your application replaces the default one.

### ORM

- `Table::list()` was added. It runs the `list` finder and returns the
  executed key/value result set. See
  [Getting The List Directly](../orm/retrieving-data-and-resultsets#getting-the-list-directly).

### Http

- `Cake\Http\Middleware\HostHeaderMiddleware` was added. It validates request
  hosts against `App.trustedHostPatterns` or falls back to the host in
  `App.fullBaseUrl` when no patterns are configured. See
  [Host Header Middleware](../controllers/middleware#host-header-middleware).

### ORM

- `Table::projectAs()` and `Table::projectOne()` were added. They project
  query results into DTOs and are typed as the DTO class. See
  [Projecting Results Into DTOs](../orm/query-builder#dto-projection).

### Lock

- `Cake\Lock\Engine\DatabaseLockEngine` was added. It lets applications
  coordinate work across servers using named locks on a shared database.
  See [DatabaseLockEngine Options](../core-libraries/locking#databaselockengine-options).

### Pagination

- `NumericPaginator` and `SimplePaginator` support an opt-in `stableSort`
  option that appends tiebreaker fields to the order. It accepts field names,
  fields with sort directions, or `true` to use the primary key. It defaults
  to `false`. See [Stable Sorting](../controllers/pagination#stable-sorting)
  for index and grouped query considerations.
- `Cake\Datasource\Paging\CursorPaginator` was added for pagination using
  cursor tokens instead of offsets. It requires a unique order with non-null
  sort fields and does not provide page numbers or total counts. Results
  implement `CursorPaginatedInterface`, exposing `nextCursor()` and
  `prevCursor()`. `PaginatorHelper::next()` and `prev()` generate cursor links
  automatically. See [Cursor Pagination](../controllers/pagination#cursor-pagination).
- Pagination accepts comma-separated sort keys, such as
  `?sort=-created,title`. The `-field` prefix also works for single-key sorts.
  The new `maxSortKeys` option defaults to three valid, unique keys. Results
  expose `sorts` for applied directions and `sortQuery` for the normalized
  multi-key request. Pagination links preserve the sort list, while
  `PaginatorHelper::sort()` replaces it with a single key. See
  [Sorting by Multiple Keys](../controllers/pagination#sorting-by-multiple-keys).

### TestSuite

- `ConsoleIntegrationTestTrait` now provides `mockCreateFile()` and
  `getCreatedFiles()` to test file creation without writing to disk. Use
  `mockConsoleIo()` to supply a custom `ConsoleIo`.
  See [Testing File Creation](../console-commands/commands#testing-file-creation).
- `Cake\TestSuite\Fixture\DeleteStrategy` was added. This fixture strategy
  cleans fixtures with `DELETE` instead of `TRUNCATE` which can be more
  performant on MySQL, with the trade off of auto increment values not being
  reset between tests.

### Utility

- ``Finder::followLinks()`` was added. This allows directory scanning to follow
  and descend into symlinks.
