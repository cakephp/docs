---
title: "Query Builder"
description: "Build database queries in CakePHP: use fluent interface, select data, apply conditions, joins, unions, subqueries, and optimize performance."
---

# Query Builder

`class` Cake\\ORM\\Query\\SelectQuery\\**SelectQuery**

The ORM's query builder provides a simple to use fluent interface for creating
and running queries. By composing queries together, you can create advanced
queries using unions and subqueries with ease.

Underneath the covers, the query builder uses PDO prepared statements which
protect against SQL injection attacks.

For comparisons in condition arrays, you can import the predicate functions from
`Cake\Database\Expression` with `use function`. The array key supplies the field,
and the predicate supplies the operator and values. See
[Predicate Functions](#predicate-functions) for the available functions.

## The SelectQuery Object

The easiest way to create a `SelectQuery` object is to use `find()` from a
`Table` object. This method will return an incomplete query ready to be
modified. You can also use a table's connection object to access the lower level
query builder that does not include ORM features, if necessary. See the
[Database Queries](../orm/database-basics#database-queries) section for more information:

```php
use Cake\ORM\Locator\LocatorAwareTrait;

$articles = $this->fetchTable('Articles');

// Start a new query.
$query = $articles->find();
```

When inside a controller, you can use the automatic table variable that is
created using the conventions system:

```php
// Inside ArticlesController.php

$query = $this->Articles->find();
```

### Selecting Rows From A Table

```php
use Cake\ORM\Locator\LocatorAwareTrait;

$query = $this->fetchTable('Articles')->find();

foreach ($query->all() as $article) {
    debug($article->title);
}
```

For the remaining examples, assume that `$articles` is a
`Cake\ORM\Table`. When inside controllers, you can use
`$this->Articles` instead of `$articles`.

Almost every method in a `SelectQuery` object will return the same query, this means
that `SelectQuery` objects are lazy, and will not be executed unless you tell them
to:

```php
$query->where(['id' => 1]); // Return the same query object
$query->orderBy(['title' => 'DESC']); // Still same object, no SQL executed
```

You can of course chain the methods you call on SelectQuery objects:

```php
use function Cake\Database\Expression\notEquals;

$query = $articles
    ->find()
    ->select(['id', 'name'])
    ->where(['id' => notEquals(1)])
    ->orderBy(['created' => 'DESC']);

foreach ($query->all() as $article) {
    debug($article->created);
}
```

If you try to call `debug()` on a SelectQuery object, you will see its internal
state and the SQL that will be executed in the database:

```php
debug($articles->find()->where(['id' => 1]));

// Outputs
// ...
// 'sql' => 'SELECT * FROM articles where id = ?'
// ...
```

You can execute a query directly without having to use `foreach` on it.
The easiest way is to either call the `all()` or `toList()` methods:

```php
use function Cake\Database\Expression\greaterThan;

$resultsIteratorObject = $articles
    ->find()
    ->where(['id' => greaterThan(1)])
    ->all();

foreach ($resultsIteratorObject as $article) {
    debug($article->id);
}

$resultsArray = $articles
    ->find()
    ->where(['id' => greaterThan(1)])
    ->all()
    ->toList();

foreach ($resultsArray as $article) {
    debug($article->id);
}

debug($resultsArray[0]->title);
```

In the above example, `$resultsIteratorObject` will be an instance of
`Cake\ORM\ResultSet`, an object you can iterate and apply several extracting
and traversing methods on.

Often, there is no need to call `all()`, you can simply iterate the
SelectQuery object to get its results. Query objects can also be used directly as the
result object; trying to iterate the query, calling `toList()` or `toArray()`, will
result in the query being executed and results returned to you.

### Selecting A Single Row From A Table

You can use the `first()` method to get the first result in the query:

```php
$article = $articles
    ->find()
    ->where(['id' => 1])
    ->first();

debug($article->title);
```

### Getting A List Of Values From A Column

```php
// Use the extract() method from the collections library
// This executes the query as well
$allTitles = $articles->find()->all()->extract('title');

foreach ($allTitles as $title) {
    echo $title;
}
```

You can also get a key-value list out of a query result:

```php
$list = $articles->find('list')->all();
foreach ($list as $id => $title) {
    echo "$id : $title";
}
```

For more information on how to customize the fields used for populating the list
refer to [Table Find List](../orm/retrieving-data-and-resultsets#table-find-list) section.

### ResultSet Is A Collection Object

Once you get familiar with the Query object methods, it is strongly encouraged
that you visit the [Collection](../core-libraries/collections) section to
improve your skills in efficiently traversing the results. The ResultSet (returned
by calling the `SelectQuery`'s `all()` method) implements the collection interface:

```php
use function Cake\Database\Expression\greaterThan;

// Use the combine() method from the collections library
// This is equivalent to find('list')
$keyValueList = $articles->find()->all()->combine('id', 'title');

// An advanced example
$results = $articles->find()
    ->where(['id' => greaterThan(1)])
    ->orderBy(['title' => 'DESC'])
    ->all()
    ->map(function ($row) {
        $row->trimmedTitle = trim($row->title);

        return $row;
    })
    ->combine('id', 'trimmedTitle') // combine() is another collection method
    ->toArray(); // Also a collections library method

foreach ($results as $id => $trimmedTitle) {
    echo "$id : $trimmedTitle";
}
```

### Queries Are Lazily Evaluated

Query objects are lazily evaluated. This means a query is not executed until one
of the following things occur:

- The query is iterated with `foreach`.
- The query's `execute()` method is called. This will return the underlying
  statement object, and is to be used with insert/update/delete queries.
- The query's `first()` method is called. This will return the first result in the set
  built by `SELECT` (it adds `LIMIT 1` to the query).
- The query's `all()` method is called. This will return the result set and
  can only be used with `SELECT` statements.
- The query's `toList()` or `toArray()` method is called.

Until one of these conditions are met, the query can be modified without additional
SQL being sent to the database. It also means that if a Query hasn't been
evaluated, no SQL is ever sent to the database. Once executed, modifying and
re-evaluating a query will result in additional SQL being run. Calling the same query without modification multiple times will return same reference.

If you want to take a look at what SQL CakePHP is generating, you can turn
database [query logging](../orm/database-basics#database-query-logging) on.

## Selecting Data

CakePHP makes building `SELECT` queries simple. To limit the fields fetched,
you can use the `select()` method:

```php
$query = $articles->find();
$query->select(['id', 'title', 'body']);
foreach ($query->all() as $row) {
    debug($row->title);
}
```

You can set aliases for fields by providing fields as an associative array:

```php
// Results in SELECT id AS pk, title AS aliased_title, body ...
$query = $articles->find();
$query->select(['pk' => 'id', 'aliased_title' => 'title', 'body']);
```

To select distinct fields, you can use the `distinct()` method:

```php
// Results in SELECT DISTINCT country FROM ...
$query = $articles->find();
$query->select(['country'])
    ->distinct(['country']);
```

To set some basic conditions you can use the `where()` method:

```php
// Conditions are combined with AND
$query = $articles->find();
$query->where(['title' => 'First Post', 'published' => true]);

// You can call where() multiple times
$query = $articles->find();
$query->where(['title' => 'First Post'])
    ->where(['published' => true]);
```

You can also pass an anonymous function to the `where()` method. The passed
anonymous function will receive an instance of
`\Cake\Database\Expression\QueryExpression` as its first argument, and
`\Cake\ORM\Query\SelectQuery` as its second:

```php
$query = $articles->find();
$query->where(function (QueryExpression $exp, SelectQuery $q) {
    return $exp->equals('published', true);
});
```

See the [Advanced Query Conditions](#advanced-query-conditions) section to find out how to construct
more complex `WHERE` conditions.

### Selecting Specific Fields

By default, a query will select all fields from a table, the exception is when you
call the `select()` function yourself and pass certain fields:

```php
// Only select id and title from the articles table
$articles->find()->select(['id', 'title']);
```

If you wish to still select all fields from a table after having called
`select($fields)`, you can pass the table instance to `select()` for this
purpose:

```php
// Only all fields from the articles table including
// a calculated slug field.
$query = $articlesTable->find();
$query
    ->select(['slug' => $query->func()->concat(['title' => 'identifier', '-', 'id' => 'identifier'])])
    ->select($articlesTable); // Select all fields from articles
```

You can use `selectAlso()` to select all fields on a table and
*also* select some additional fields:

```php
$query = $articlesTable->find();
$query->selectAlso(['count' => $query->func()->count('*')]);
```

If you want to select all but a few fields on a table, you can use
`selectAllExcept()`:

```php
$query = $articlesTable->find();

// Get all fields except the published field.
$query->selectAllExcept($articlesTable, ['published']);
```

You can also pass an `Association` object when working with contained
associations.

### Using SQL Functions

CakePHP's ORM offers abstraction for some commonly used SQL functions. Using the
abstraction allows the ORM to select the platform specific implementation of the
function you want. For example, `concat` is implemented differently in MySQL,
PostgreSQL and SQL Server. Using the abstraction allows your code to be
portable:

```php
// Results in SELECT COUNT(*) count FROM ...
$query = $articles->find();
$query->select(['count' => $query->func()->count('*')]);
```

Note that most of the functions accept an additional argument to specify the types
to bind to the arguments and/or the return type, for example:

```php
$query->select(['minDate' => $query->func()->min('date', ['date'])]);
```

For details, see the documentation for `Cake\Database\FunctionsBuilder`.

You can access existing wrappers for several SQL functions through `SelectQuery::func()`:

`rand()`
Generate a random value between 0 and 1 via SQL.

`sum()`
Calculate a sum. *Assumes arguments are literal values.*

`avg()`
Calculate an average. *Assumes arguments are literal values.*

`min()`
Calculate the min of a column. *Assumes arguments are literal values.*

`max()`
Calculate the max of a column. *Assumes arguments are literal values.*

`count()`
Calculate the count. *Assumes arguments are literal values.*

`stringAgg()`
Aggregate string values using a separator. Translates to `STRING_AGG()`,
`GROUP_CONCAT()`, or `LISTAGG()` depending on the database driver.
*Assumes the first argument is a literal value.*

`cast()`
Convert a field or expression from one data type to another.

`concat()`
Concatenate two values together. *Assumes arguments are bound parameters.*

`coalesce()`
Coalesce values. *Assumes arguments are bound parameters.*

`dateDiff()`
Get the difference between two dates/times. *Assumes arguments are bound parameters.*

`now()`
Defaults to returning date and time, but accepts 'time' or 'date' to return only
those values.

`extract()`
Returns the specified data part from the SQL expression.

`dateAdd()`
Add the time unit to the date expression.

`dayOfWeek()`
Returns a FunctionExpression representing a call to SQL WEEKDAY function.

#### JSON Path Expressions

::: info Added in version 5.5.0
`JsonPathExpression` was added.
:::

`JsonPathExpression` describes a path into a JSON document. `$` refers to the
root, `.price` selects a property, and `[0]` selects the first array element:

```php
use Cake\Database\Expression\JsonPathExpression;

$pricePath = new JsonPathExpression('$.price');
$firstPricePath = new JsonPathExpression('$.prices[0]');
```

The expression can also define SQL/JSON clauses. `returning()` sets the SQL
return type, `passing()` supplies named path variables, and `onEmpty()` and
`onError()` choose how missing values and errors are handled. Support depends
on the database function using the path:

| Database | Optional clauses supported by `JSON_VALUE()` |
|---|---|
| [PostgreSQL 17+](https://www.postgresql.org/docs/17/functions-json.html#SQLJSON-QUERY-FUNCTIONS) | `PASSING`, `RETURNING`, `ON EMPTY`, `ON ERROR` |
| [MySQL 8.0.21+](https://dev.mysql.com/doc/refman/8.0/en/json-search-functions.html#function_json-value) | `RETURNING`, `ON EMPTY`, `ON ERROR` |
| [SQL Server 2025+](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-value-transact-sql) | `RETURNING`, when the input uses the native `json` type |
| MariaDB, SQL Server 2022 and earlier, SQLite | None of these optional clauses |

For example, PostgreSQL 17+ supports a variable selecting an array element,
with a numeric return type and fallback behavior:

```php
$path = (new JsonPathExpression('$.prices[$idx]'))
    ->passing(['idx' => 0])
    ->returning('numeric')
    ->onEmpty(JsonPathExpression::BEHAVIOR_DEFAULT, 0)
    ->onError(JsonPathExpression::BEHAVIOR_NULL);
```

`passing()` accepts a map of variable names to values and an optional map of
binding types. JSON paths and passing values are bound as parameters; SQL
returning types and variable names are not sanitized, so define those in
application code rather than taking them from request data.

Clause support varies by database and version. PostgreSQL 17+ uses native
`JSON_VALUE()`. Earlier PostgreSQL versions retain the `JSONB_PATH_QUERY()`
translation, which is not equivalent to native scalar `JSON_VALUE()` and does
not support these optional clauses. SQLite translates it to `JSON_EXTRACT()`.

#### JSON Functions

`jsonValue()`
Extract a scalar value from a JSON column. Accepts a JSON path string or a
`JsonPathExpression`. For example, using the PostgreSQL path configured above:

```php
$query = $articles->find();
$query->select([
    'category' => $query->func()->jsonValue('Articles.metadata', '$.category'),
    'price' => $query->func()->jsonValue('Articles.metadata', $path),
]);
```

`jsonExists()`
Check if a JSON path expression exists in a column/json value.

```php
$query = $articles->find();
$query->select([
    'has_category' => $query->func()->jsonExists('Articles.metadata', '$.category'),
]);
```

#### Window-Only Functions

These window-only functions contain a window expression by default:

`rowNumber()`
Returns an Aggregate expression for the `ROW_NUMBER()` SQL function.

`lag()`
Returns an Aggregate expression for the `LAG()` SQL function.

`lead()`
Returns an Aggregate expression for the `LEAD()` SQL function.

When providing arguments for SQL functions, there are two kinds of parameters
you can use, literal arguments and bound parameters. Identifier/Literal parameters allow
you to reference columns or other SQL literals. Bound parameters can be used to
safely add user data to SQL functions. For example:

```php
$query = $articles->find()->innerJoinWith('Categories');
$concat = $query->func()->concat([
    'Articles.title' => 'identifier',
    ' - CAT: ',
    'Categories.name' => 'identifier',
    ' - Age: ',
    $query->func()->dateDiff([
        'NOW()' => 'literal',
        'Articles.created' => 'identifier',
    ]),
]);
$query->select(['link_title' => $concat]);
```

Both `literal` and `identifier` arguments allow you to reference other columns
and SQL literals while `identifier` will be appropriately quoted if auto-quoting
is enabled. If not marked as literal or identifier, arguments will be bound
parameters allowing you to safely pass user data to the function.

The above example generates something like this in MYSQL.

```sql
SELECT CONCAT(
    Articles.title,
    :c0,
    Categories.name,
    :c1,
    (DATEDIFF(NOW(), Articles.created))
) FROM articles;
```

The `:c0` argument will have `' - CAT:'` text bound when the query is
executed. The `dateDiff` expression was translated to the appropriate SQL.

#### Custom Functions

If `func()` does not already wrap the SQL function you need, you can call
it directly through `func()` and still safely pass arguments and user data
as described. Make sure you pass the appropriate argument type for custom
functions or they will be treated as bound parameters:

```php
$query = $articles->find();
$year = $query->func()->year([
    'created' => 'identifier',
]);
$time = $query->func()->date_format([
    'created' => 'identifier',
    "'%H:%i'" => 'literal',
]);
$query->select([
    'yearCreated' => $year,
    'timeCreated' => $time,
]);
```

These custom function would generate something like this in MYSQL:

```sql
SELECT YEAR(created) as yearCreated,
       DATE_FORMAT(created, '%H:%i') as timeCreated
FROM articles;
```

> [!NOTE]
> Use `func()` to pass untrusted user data to any SQL function.

#### String Aggregation

The `stringAgg()` method provides a portable way to aggregate string values
using a separator. It translates to the appropriate native SQL function for
each driver (`STRING_AGG()` on PostgreSQL and SQL Server, `GROUP_CONCAT()` on
MySQL, and `STRING_AGG()` or `GROUP_CONCAT()` on MariaDB/SQLite depending on
version):

```php
$query = $articles->find();
$query->select([
    'category_id',
    'titles' => $query->func()->stringAgg('title', ', '),
])
->groupBy('category_id');
```

You can optionally specify an ordering for the aggregated values via the
third argument:

```php
$query->func()->stringAgg('title', ', ', ['title' => 'ASC']);
```

`STRING_AGG` with aggregate-local ordering is supported on PostgreSQL,
SQL Server, MariaDB 10.5+ and SQLite 3.44+. MySQL translates the call to
`GROUP_CONCAT` in all cases.

::: info Added in version 5.4.0
`FunctionsBuilder::stringAgg()` was added.
:::

### Ordering Results

To apply ordering, you can use the `orderBy()` method:

```php
$query = $articles->find()
    ->orderBy(['title' => 'ASC', 'id' => 'ASC']);
```

When calling `orderBy()` multiple times on a query, multiple clauses will be
appended. However, when using finders you may sometimes need to overwrite the
`ORDER BY`. Set the second parameter of `orderBy()` (as well as
`orderByAsc()` or `orderByDesc()`) to `SelectQuery::OVERWRITE` or to `true`:

```php
$query = $articles->find()
    ->orderBy(['title' => 'ASC']);
// Later, overwrite the ORDER BY clause instead of appending to it.
$query = $articles->find()
    ->orderBy(['created' => 'DESC'], SelectQuery::OVERWRITE);
```

The `orderByAsc` and `orderByDesc` methods can be used when you need to sort on
complex expressions:

```php
$query = $articles->find();
$concat = $query->func()->concat([
    'title' => 'identifier',
    'synopsis' => 'identifier',
]);
$query->orderByAsc($concat);
```

To build complex order clauses, use a Closure to build order expressions:

```php
$query->orderByAsc(function (QueryExpression $exp, SelectQuery $query) {
    return $exp->case()->when(/* ... */)->then(/* ... */);
});
```

### Limiting Results

To limit the number of rows or set the row offset you can use the `limit()`
and `page()` methods:

```php
// Fetch rows 50 to 100
$query = $articles->find()
    ->limit(50)
    ->page(2);
```

As you can see from the examples above, all the methods that modify the query
provide a fluent interface, allowing you to build a query through chained method
calls.

### Aggregates - Group and Having

When using aggregate functions like `count` and `sum` you may want to use
`group by` and `having` clauses:

```php
use function Cake\Database\Expression\greaterThan;

$query = $articles->find();
$query->select([
    'count' => $query->func()->count('view_count'),
    'published_date' => 'DATE(created)',
])
->groupBy('published_date')
->having(['count' => greaterThan(3)]);
```

### Case Statements

The ORM also offers the SQL `case` expression. The `case` expression allows
for implementing `if ... then ... else` logic inside your SQL. This can be useful
for reporting on data where you need to conditionally sum or count data, or where you
need to specific data based on a condition.

If we wished to know how many published articles are in our database, we could use the following SQL:

```sql
SELECT
COUNT(CASE WHEN published = 'Y' THEN 1 END) AS number_published,
COUNT(CASE WHEN published = 'N' THEN 1 END) AS number_unpublished
FROM articles
```

To do this with the query builder, we'd use the following code:

```php
$query = $articles->find();
$publishedCase = $query->expr()
    ->case()
    ->when(['published' => 'Y'])
    ->then(1);
$unpublishedCase = $query->expr()
    ->case()
    ->when(['published' => 'N'])
    ->then(1);

$query->select([
    'number_published' => $query->func()->count($publishedCase),
    'number_unpublished' => $query->func()->count($unpublishedCase),
]);
```

The `when()` method accepts SQL snippets, array conditions, and `Closure`
for when you need additional logic to build the cases. If we wanted to classify
cities into SMALL, MEDIUM, or LARGE based on population size, we could do the
following:

```php
use function Cake\Database\Expression\{greaterThanOrEquals, lessThan};

$query = $cities->find();
$sizing = $query->expr()->case()
    ->when(['population' => lessThan(100000)])
    ->then('SMALL')
    ->when($query->expr()->between('population', 100000, 999000))
    ->then('MEDIUM')
    ->when(['population' => greaterThanOrEquals(999001)])
    ->then('LARGE');
$query = $query->select(['size' => $sizing]);
# SELECT CASE
#   WHEN population < 100000 THEN 'SMALL'
#   WHEN population BETWEEN 100000 AND 999000 THEN 'MEDIUM'
#   WHEN population >= 999001 THEN 'LARGE'
#   END AS size
```

You need to be careful when including user provided data into case expressions
as it can create SQL injection vulnerabilities:

```php
// Unsafe do *not* use
$case->when($requestData['published']);

// Instead pass user data as values to array conditions
$case->when(['published' => $requestData['published']]);
```

For more complex scenarios you can use `QueryExpression` objects and bound
values:

```php
$userValue = $query->expr()
    ->case()
    ->when($query->expr('population >= :userData'))
    ->then(123, 'integer');

$query->select(['val' => $userValue])
    ->bind(':userData', $requestData['value'], 'integer');
```

By using bindings you can safely embed user data into complex raw SQL snippets.

`then()`, `when()` and `else()` will try to infer the
value type based on the parameter type. If you need to bind a value as
a different type you can declare the desired type:

```php
$case->when(['published' => true])->then('1', 'integer');
```

You can create `if ... then ... else` conditions by using `else()`:

```php
$published = $query->expr()
    ->case()
    ->when(['published' => true])
    ->then('Y')
    ->else('N');

# CASE WHEN published = true THEN 'Y' ELSE 'N' END;
```

Also, it's possible to create the simple variant by passing a value to `case()`:

```php
$published = $query->expr()
    ->case($query->identifier('published'))
    ->when(true)
    ->then('Y')
    ->else('N');

# CASE published WHEN true THEN 'Y' ELSE 'N' END;
```

`when()` and `then()` can also be chained to create
`if .. then .. [elseif .. then .. ] [ .. else ]` logic inside your SQL.

If we wanted to classify cities into SMALL, MEDIUM, or LARGE based on population
size, we could do the following:

```php
$query = $cities->find()
    ->where(function (QueryExpression $exp, SelectQuery $q) {
        return $exp->case()
            ->when($q->expr()->lt('population', 100000))
            ->then('SMALL')
            ->when($q->expr()->between('population', 100000, 999000))
            ->then('MEDIUM')
            ->when($q->expr()->gte('population', 999001))
            ->then('LARGE');
    });
# WHERE CASE
#   WHEN population < 100000 THEN 'SMALL'
#   WHEN population BETWEEN 100000 AND 999000 THEN 'MEDIUM'
#   WHEN population >= 999001 THEN 'LARGE'
#   END
```

Use `else()` to produce an `if .. then .. else` statement:

```php
$query = $cities->find()
    ->where(function (QueryExpression $exp, SelectQuery $q) {
        return $exp->case()
            ->when($q->expr()->eq('population', 0))
            ->then('DESERTED')
            ->else('INHABITED');
    });
# WHERE CASE
#   WHEN population = 0 THEN 'DESERTED' ELSE 'INHABITED' END
```

### Fetching Arrays Instead of Entities

While ORMs and object result sets are powerful, creating entities is sometimes
unnecessary. For example, when accessing aggregated data, building an Entity may
not make sense. The process of converting the database results to entities is
called hydration. If you wish to disable this process you can do this:

```php
$query = $articles->find();
$query->enableHydration(false); // Results as arrays instead of entities
$result = $query->toList(); // Execute the query and return the array
```

After executing those lines, your result should look similar to this:

```php
[
    ['id' => 1, 'title' => 'First Article', 'body' => 'Article 1 body' ...],
    ['id' => 2, 'title' => 'Second Article', 'body' => 'Article 2 body' ...],
    ...
]
```

<a id="dto-projection"></a>

### Projecting Results Into DTOs

In addition to fetching results as Entity objects or arrays, you can project
query results directly into Data Transfer Objects (DTOs). DTOs offer several
advantages:

- **Memory efficiency** - DTOs consume approximately 3x less memory than Entity
  objects, making them ideal for large result sets.
- **Type safety** - DTOs provide strong typing and IDE autocompletion support,
  unlike plain arrays.
- **Decoupled serialization** - DTOs let you separate your API response
  structure from your database schema, making it easier to version APIs or
  expose only specific fields.
- **Read-only data** - Using `readonly` classes ensures data integrity and
  makes your intent clear.

`Table::projectAs()` takes a DTO class and returns a result set of DTO
instances. `Table::projectOne()` returns a single DTO or `null`:

```php
// Define a DTO class
readonly class ArticleDto
{
    public function __construct(
        public int $id,
        public string $title,
        public ?string $body = null,
    ) {
    }
}

// ResultSetInterface<array-key, ArticleDto>
$articles = $articlesTable->projectAs(ArticleDto::class);

// ArticleDto|null
$article = $articlesTable->projectOne(
    ArticleDto::class,
    $articlesTable->find()->where(['Articles.id' => $id]),
);
```

Both methods take an optional query as the second argument, so you can select
fields, add conditions, contain associations or stack finders before
projecting. Without a query they start from `find()`. The query you pass is
not modified, and `projectOne()` limits it to one row, like `first()`.

```php
$articles = $articlesTable->projectAs(
    ArticleDto::class,
    $articlesTable->find()->select(['id', 'title', 'body']),
);
```

The query fetches array rows and the table maps them, so both methods are
typed as the DTO class. If a row does not end up as an instance of the
requested class, for example because a `createFromArray()` factory returns
another type, both methods throw a `CakeException`.

> [!NOTE]
> Collection methods that take a property path, such as `extract()` or
> `indexBy()`, read rows through array access. Pass a callback instead unless
> your DTO class implements `ArrayAccess`.

#### DTO Creation Methods

CakePHP supports two approaches for creating DTOs:

**Reflection-based constructor mapping** - CakePHP will use reflection to map
database columns to constructor parameters:

```php
readonly class ArticleDto
{
    public function __construct(
        public int $id,
        public string $title,
        public ?AuthorDto $author = null,
    ) {
    }
}
```

**Factory method pattern** - If your DTO class has a `createFromArray()`
static method, CakePHP will use that instead:

```php
class ArticleDto
{
    public int $id;
    public string $title;

    public static function createFromArray(
        array $data,
        bool $ignoreMissing = false,
    ): self {
        $dto = new self();
        $dto->id = $data['id'];
        $dto->title = $data['title'];

        return $dto;
    }
}
```

The factory method approach is approximately 2.5x faster than reflection-based
hydration.

#### Nested Association DTOs

You can project associated data into nested DTOs. Use the `#[CollectionOf]`
attribute to specify the type of elements in array properties:

```php
use Cake\ORM\Attribute\CollectionOf;

readonly class ArticleDto
{
    public function __construct(
        public int $id,
        public string $title,
        public ?AuthorDto $author = null,
        #[CollectionOf(CommentDto::class)]
        public array $comments = [],
    ) {
    }
}

readonly class AuthorDto
{
    public function __construct(
        public int $id,
        public string $name,
    ) {
    }
}

readonly class CommentDto
{
    public function __construct(
        public int $id,
        public string $body,
    ) {
    }
}

// Fetch articles with associations projected into DTOs
$articles = $articlesTable->projectAs(
    ArticleDto::class,
    $articlesTable->find()->contain(['Authors', 'Comments']),
);
```

#### Using DTOs for API Responses

DTOs are particularly useful for building API responses where you want to
control the output structure independently from your database schema. You can
define a DTO that represents your API contract and include custom serialization
logic:

```php
readonly class ArticleApiResponse
{
    public function __construct(
        public int $id,
        public string $title,
        public string $slug,
        public string $authorName,
        public string $publishedAt,
    ) {
    }

    public static function createFromArray(
        array $data,
        bool $ignoreMissing = false,
    ): self {
        return new self(
            id: $data['id'],
            title: $data['title'],
            slug: Inflector::slug($data['title']),
            authorName: $data['author']['name'] ?? 'Unknown',
            publishedAt: $data['created']->format('c'),
        );
    }
}

// In your controller
$articles = $this->Articles->projectAs(
    ArticleApiResponse::class,
    $this->Articles->find()->contain(['Authors']),
)->toList();

return $this->response->withType('application/json')
    ->withStringBody(json_encode(['articles' => $articles]));
```

This approach keeps your API response format decoupled from your database
schema, making it easier to evolve your API without changing your data model.

> [!NOTE]
> DTO projection is applied as the final step, after all result formatters
> and behaviors have processed the rows, so existing behavior formatters keep
> working.

::: info Added in version 5.3.0
The `#[CollectionOf]` attribute and `SelectQuery::projectAs()` were added.
:::

::: info Added in version 5.5.0
`Table::projectAs()` and `Table::projectOne()` were added.
:::

::: info Deprecated in version 5.5.0
`SelectQuery::projectAs()`, `SelectQuery::getDtoClass()` and
`SelectQuery::isDtoProjectionEnabled()` are deprecated. The query method
returns DTOs while the query stays typed as entities. Use
`Table::projectAs()` or `Table::projectOne()` instead.
:::

<a id="format-results"></a>

### Adding Calculated Fields

After your queries, you may need to do some post-processing. If you need to add
a few calculated fields or derived data, you can use the `formatResults()`
method. This is a lightweight way to map over the result sets. If you need more
control over the process, or want to reduce results you should use
the [Map/Reduce](../orm/retrieving-data-and-resultsets#map-reduce) feature instead. If you were querying a list
of people, you could calculate their age with a result formatter:

```php
// Assuming we have built the fields, conditions and containments.
$query->formatResults(function (\Cake\Collection\CollectionInterface $results) {
    return $results->map(function ($row) {
        $row['age'] = $row['birth_date']->diff(new \DateTime)->y;

        return $row;
    });
});
```

As you can see in the example above, formatting callbacks will get a
`ResultSetDecorator` as their first argument. The second argument will be
the Query instance the formatter was attached to. The `$results` argument can
be traversed and modified as necessary.

Result formatters are required to return an iterator object, which will be used
as the return value for the query. Formatter functions are applied after all the
Map/Reduce routines have been executed. Result formatters can be applied from
within contained associations as well. CakePHP will ensure that your formatters
are properly scoped. For example, doing the following would work as you may
expect:

```php
// In a method in the Articles table
$query->contain(['Authors' => function ($q) {
    return $q->formatResults(function (\Cake\Collection\CollectionInterface $authors) {
        return $authors->map(function ($author) {
            $author['age'] = $author['birth_date']->diff(new \DateTime)->y;

            return $author;
        });
    });
}]);

// Get results
$results = $query->all();

// Outputs 29
echo $results->first()->author->age;
```

As seen above, the formatters attached to associated query builders are scoped
to operate only on the data in the association. CakePHP will ensure that
computed values are inserted into the correct entity.

If you want to replace the results of an association finder with
`formatResults` and your replacement data is an associative array, use
`preserveKeys` to retain keys when results are mapped to the parent query. For
example:

```php
public function findSlugged(SelectQuery $query): SelectQuery
{
    return $query->applyOptions(['preserveKeys' => true])
        ->formatResults(function ($results) {
            return $results->indexBy(function ($record) {
                return Text::slug($record->name);
            });
        });
}
```

The `preserveKeys` option can be set as a contain option as well.

::: info Added in version 5.1.0
The `preserveKeys` option was added.
:::

<a id="advanced-query-conditions"></a>

## Advanced Conditions

The query builder makes it simple to build complex `where` clauses.
Grouped conditions can be expressed by providing combining `where()` and
expression objects. For simple queries, you can build conditions using
an array of conditions:

```php
$query = $articles->find()
    ->where([
        'author_id' => 3,
        'OR' => [['view_count' => 2], ['view_count' => 3]],
    ]);
```

The above would generate SQL like

```sql
SELECT * FROM articles WHERE author_id = 3 AND (view_count = 2 OR view_count = 3)
```

### Predicate Functions

Use the functions in `Cake\Database\Expression` to build comparisons in condition
arrays. Plain values still create equality conditions:

```php
use function Cake\Database\Expression\{between, greaterThan, lessThan, like};

$query = $articles->find()->where([
    'published' => true,
    'id' => between(1, 100),
    'view_count' => greaterThan(1000),
    'price' => lessThan(50),
    'title' => like('%cake%'),
]);
```

This generates conditions equivalent to:

```sql
WHERE published = true
    AND id BETWEEN 1 AND 100
    AND view_count > 1000
    AND price < 50
    AND title LIKE '%cake%'
```

The values are bound as parameters. Operators in condition-array keys, such as
`'view_count >'` or `'title LIKE'`, remain supported. You can mix both styles:

```php
use function Cake\Database\Expression\greaterThan;

$query = $articles->find()->where([
    'view_count' => greaterThan(1000),
    'title LIKE' => '%cake%',
]);
```

When the value is a predicate, the key must contain only the field or a trusted
SQL expression. Combining an operator in the key with a predicate, such as
`['view_count >' => greaterThan(1000)]`, raises an `InvalidArgumentException`.

The following predicate functions are available:

| Function | Comparison |
| --- | --- |
| `equals($value)` | `=`, or `IS NULL` when the value is `null` |
| `notEquals($value)` | `!=`, or `IS NOT NULL` when the value is `null` |
| `greaterThan($value)` | `>` |
| `greaterThanOrEquals($value)` | `>=` |
| `lessThan($value)` | `<` |
| `lessThanOrEquals($value)` | `<=` |
| `like($value)` | `LIKE` |
| `notLike($value)` | `NOT LIKE` |
| `in($values)` | `IN`, accepting a list of values or a subquery |
| `notIn($values)` | `NOT IN`, accepting a list of values or a subquery |
| `inOrNull($values)` | `IN (...) OR field IS NULL` |
| `notInOrNull($values)` | `NOT IN (...) OR field IS NULL` |
| `between($from, $to)` | Inclusive `BETWEEN` |
| `notBetween($from, $to)` | `NOT BETWEEN` |
| `isNull()` | `IS NULL` |
| `isNotNull()` | `IS NOT NULL` |
| `isDistinctFrom($value)` | Null-safe inequality |
| `isNotDistinctFrom($value)` | Null-safe equality |
| `comparison($operator, $value)` | A custom, trusted SQL operator |

Predicates work wherever the query builder accepts condition arrays, including
`where()`, `having()`, join conditions, and `case()->when()`. They must be assigned
to field keys, rather than passed as numeric array entries or directly as the
value of `AND`, `OR`, or `NOT`.

Use nested arrays to combine predicates with boolean operators. If you need more
than one condition on the same field, put each condition in its own array to
avoid PHP overwriting duplicate keys:

```php
use function Cake\Database\Expression\{greaterThan, isNull, lessThan, like};

$query = $articles->find()->where([
    'OR' => [
        ['title' => like('%cake%')],
        ['published_at' => isNull()],
    ],
    'AND' => [
        ['view_count' => greaterThan(100)],
        ['view_count' => lessThan(1000)],
    ],
    'NOT' => ['archived' => true],
]);
```

Predicates infer binding types from the surrounding query's type map, including
column types from the ORM schema. Every function except `isNull()` and
`isNotNull()` accepts an optional `type` argument to override the inferred type:

```php
use function Cake\Database\Expression\{between, equals, in, notEquals};

$query = $articles->find()->where([
    'created' => between($start, $end, type: 'datetime'),
    'author_id' => in([1, 2, 3], type: 'integer'),
    'id' => equals($ids, type: 'integer[]'),
    'category_id' => notEquals($excludedIds, type: 'integer[]'),
]);
```

With array types such as `integer[]`, `equals()` produces `IN` and
`notEquals()` produces `NOT IN`. For `in()` and `notIn()`, specify the element
type, such as `integer`.

Each function returns an immutable `Cake\Database\Expression\Predicate`. Its
field and binding type are resolved independently each time it is used, so you
can reuse a predicate across fields and queries:

```php
use function Cake\Database\Expression\greaterThan;

$recent = greaterThan($cutoff, type: 'datetime');
$articlesQuery = $articles->find()->where(['created' => $recent]);
$commentsQuery = $comments->find()->where(['created' => $recent]);
```

For a database-specific operator without a dedicated function, use
`comparison()`:

```php
use function Cake\Database\Expression\comparison;

// PostgreSQL case-insensitive pattern matching.
$query = $articles->find()->where(['title' => comparison('ILIKE', '%cake%')]);
```

Only values are parameterized. Field expressions and the operator passed to
`comparison()` are SQL structure and must never come from untrusted input.

### Building Conditions with Expressions

If you'd prefer to avoid deeply nested arrays, you can use the callback form of
`where()` to build your queries. The callback accepts a QueryExpression which allows
you to use the expression builder interface to build more complex conditions without arrays.
For example:

```php
$query = $articles->find()->where(function (QueryExpression $exp, SelectQuery $query) {
    // Use add() to add multiple conditions for the same field.
    $author = $query->expr()->or(['author_id' => 3])->add(['author_id' => 2]);
    $published = $query->expr()->and(['published' => true, 'view_count' => 10]);

    return $exp->or([
        'promoted' => true,
        $query->expr()->and([$author, $published]),
    ]);
});
```

The above generates SQL similar to:

```sql
SELECT *
FROM articles
WHERE (
    (
        (author_id = 2 OR author_id = 3)
        AND
        (published = 1 AND view_count = 10)
    )
    OR promoted = 1
)
```

The `QueryExpression` passed to the callback allows you to use both
**combinators** and **conditions** to build the full expression.

Combinators
These create new `QueryExpression` objects and set how the conditions added
to that expression are joined together.

- `and()` creates new expression objects that joins all conditions with `AND`.
- `or()` creates new expression objects that joins all conditions with `OR`.

Conditions
These are added to the expression and automatically joined together
depending on which combinator was used.

The `QueryExpression` passed to the callback function defaults to `and()`:

```php
$query = $articles->find()
    ->where(function (QueryExpression $exp) {
        return $exp
            ->equals('author_id', 2)
            ->equals('published', true)
            ->notEquals('spam', true)
            ->greaterThan('view_count', 10);
    });
```

Since we started off using `where()`, we don't need to call `and()`, as
that happens implicitly. The above shows a few new condition
methods being combined with `AND`. The resulting SQL would look like:

```sql
SELECT *
FROM articles
WHERE (
author_id = 2
AND published = 1
AND spam != 1
AND view_count > 10)
```

However, if we wanted to use both `AND` & `OR` conditions we could do the
following:

```php
$query = $articles->find()
    ->where(function (QueryExpression $exp) {
        $orConditions = $exp->or(['author_id' => 2])
            ->equals('author_id', 5);

        return $exp
            ->add($orConditions)
            ->equals('published', true)
            ->greaterThanOrEquals('view_count', 10);
    });
```

Which would generate the SQL similar to:

```sql
SELECT *
FROM articles
WHERE (
    (author_id = 2 OR author_id = 5)
    AND published = 1
    AND view_count >= 10
)
```

The **combinators** also allow you pass in a callback which takes
the new expression object as a parameter if you want to separate
the method chaining:

```php
$query = $articles->find()
    ->where(function (QueryExpression $exp) {
        $orConditions = $exp->or(function (QueryExpression $or) {
            return $or->equals('author_id', 2)
                ->equals('author_id', 5);
        });

        return $exp
            ->not($orConditions)
            ->lessThanOrEquals('view_count', 10);
    });
```

You can negate sub-expressions using `not()`:

```php
$query = $articles->find()
    ->where(function (QueryExpression $exp) {
        $orConditions = $exp->or(['author_id' => 2])
            ->equals('author_id', 5);

        return $exp
            ->not($orConditions)
            ->lessThanOrEquals('view_count', 10);
    });
```

Which will generate the following SQL looking like:

```sql
SELECT *
FROM articles
WHERE (
    NOT (author_id = 2 OR author_id = 5)
    AND view_count <= 10
)
```

It is also possible to build expressions using SQL functions:

```php
$query = $articles->find()
    ->where(function (QueryExpression $exp, SelectQuery $q) {
        $year = $q->func()->year([
            'created' => 'identifier',
        ]);

        return $exp
            ->greaterThanOrEquals($year, 2014)
            ->equals('published', true);
    });
```

Which will generate the following SQL looking like:

```sql
SELECT *
FROM articles
WHERE (
    YEAR(created) >= 2014
    AND published = 1
)
```

The comparison methods on `QueryExpression` use the same names as the
[predicate functions](#predicate-functions). Pass the field as the first
argument, followed by the value and an optional binding type.

When using the expression objects you can use the following methods to create
conditions:

- `equals()` Creates an equality condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->equals('population', '10000');
      });
  # WHERE population = 10000
  ```

- `notEquals()` Creates an inequality condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->notEquals('population', '10000');
      });
  # WHERE population != 10000
  ```

- `like()` Creates a condition using the `LIKE` operator:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->like('name', '%A%');
      });
  # WHERE name LIKE "%A%"
  ```

- `notLike()` Creates a negated `LIKE` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->notLike('name', '%A%');
      });
  # WHERE name NOT LIKE "%A%"
  ```

- `in()` Create a condition using `IN`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->in('country_id', ['AFG', 'USA', 'EST']);
      });
  # WHERE country_id IN ('AFG', 'USA', 'EST')
  ```

- `notIn()` Create a negated condition using `IN`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->notIn('country_id', ['AFG', 'USA', 'EST']);
      });
  # WHERE country_id NOT IN ('AFG', 'USA', 'EST')
  ```

- `inOrNull()` Create a condition for `IN` combined with `IS NULL`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->inOrNull('country_id', ['AFG', 'USA', 'EST']);
      });
  # WHERE (country_id IN ('AFG', 'USA', 'EST') OR country_id IS NULL)
  ```

  ::: info Added in version 5.4.0
  :::

- `notInOrNull()` Create a condition for `NOT IN` combined with `IS NULL`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->notInOrNull('country_id', ['AFG', 'USA', 'EST']);
      });
  # WHERE (country_id NOT IN ('AFG', 'USA', 'EST') OR country_id IS NULL)
  ```

- `greaterThan()` Create a `>` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->greaterThan('population', '10000');
      });
  # WHERE population > 10000
  ```

- `greaterThanOrEquals()` Create a `>=` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->greaterThanOrEquals('population', '10000');
      });
  # WHERE population >= 10000
  ```

- `lessThan()` Create a `<` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->lessThan('population', '10000');
      });
  # WHERE population < 10000
  ```

- `lessThanOrEquals()` Create a `<=` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->lessThanOrEquals('population', '10000');
      });
  # WHERE population <= 10000
  ```

- `isNull()` Create an `IS NULL` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->isNull('population');
      });
  # WHERE (population) IS NULL
  ```

- `isNotNull()` Create a negated `IS NULL` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->isNotNull('population');
      });
  # WHERE (population) IS NOT NULL
  ```

- `between()` Create a `BETWEEN` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->between('population', 999, 5000000);
      });
  # WHERE population BETWEEN 999 AND 5000000,
  ```

- `notBetween()` Create a `NOT BETWEEN` condition:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->notBetween('population', 999, 5000000);
      });
  # WHERE population NOT BETWEEN 999 AND 5000000
  ```

  ::: info Added in version 5.4.0
  :::

- `exists()` Create a condition using `EXISTS`:

  ```php
  use function Cake\Database\Expression\greaterThan;

  $subquery = $cities->find()
      ->select(['id'])
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->equalFields('countries.id', 'cities.country_id');
      })
      ->andWhere(['population' => greaterThan(5000000)]);

  $query = $countries->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) use ($subquery) {
          return $exp->exists($subquery);
      });
  # WHERE EXISTS (SELECT id FROM cities WHERE countries.id = cities.country_id AND population > 5000000)
  ```

- `notExists()` Create a negated condition using `EXISTS`:

  ```php
  use function Cake\Database\Expression\greaterThan;

  $subquery = $cities->find()
      ->select(['id'])
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->equalFields('countries.id', 'cities.country_id');
      })
      ->andWhere(['population' => greaterThan(5000000)]);

  $query = $countries->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) use ($subquery) {
          return $exp->notExists($subquery);
      });
  # WHERE NOT EXISTS (SELECT id FROM cities WHERE countries.id = cities.country_id AND population > 5000000)
  ```

- `isDistinctFrom()` Create a null-safe inequality comparison using `IS DISTINCT FROM`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->isDistinctFrom('status', 'active');
      });
  # WHERE status IS DISTINCT FROM 'active'
  # MySQL uses: NOT (status <=> 'active')
  ```

  This is useful when you need to compare values where `NULL` should be treated
  as a distinct value. Unlike regular `!=` comparisons, `IS DISTINCT FROM`
  returns `TRUE` when comparing `NULL` to a non-NULL value, and `FALSE` when
  comparing `NULL` to `NULL`.

  ::: info Added in version 5.4.0
  :::

- `isNotDistinctFrom()` Create a null-safe equality comparison using `IS NOT DISTINCT FROM`:

  ```php
  $query = $cities->find()
      ->where(function (QueryExpression $exp, SelectQuery $q) {
          return $exp->isNotDistinctFrom('category_id', null);
      });
  # WHERE category_id IS NOT DISTINCT FROM NULL
  # MySQL uses: category_id <=> NULL
  ```

  This is the null-safe equivalent of `=`. It returns `TRUE` when both values
  are `NULL` (unlike regular `=` which returns `NULL`), making it useful for
  comparing nullable columns.

  ::: info Added in version 5.4.0
  :::

Expression objects should cover many commonly used functions and expressions. If
you find yourself unable to create the required conditions with expressions you
can may be able to use `bind()` to manually bind parameters into conditions:

```php
$query = $cities->find()
    ->where([
        'start_date BETWEEN :start AND :end',
    ])
    ->bind(':start', '2014-01-01', 'date')
    ->bind(':end',   '2014-12-31', 'date');
```

In situations when you can't get, or don't want to use the builder methods to
create the conditions you want you can also use snippets of SQL in where
clauses:

```php
// Compare two fields to each other
$query->where(['Categories.parent_id != Parents.id']);
```

> [!WARNING]
> The field names used in expressions, and SQL snippets should **never**
> contain untrusted content as you will create SQL Injection vectors. See the
> [Using Sql Functions](#using-sql-functions) section for how to safely include unsafe data
> into function calls.

### Using Identifiers in Expressions

When you need to reference a column or SQL identifier in your queries you can
use the `identifier()` method:

```php
$query = $countries->find();
$query->select([
        'year' => $query->func()->year([$query->identifier('created')]),
    ])
    ->where(function ($exp, $query) {
        return $exp->greaterThan('population', 100000);
    });
```

You can use `identifier()` in comparisons to aggregations too:

```php
use function Cake\Database\Expression\greaterThanOrEquals;

$query = $this->Orders->find();
$query->select(['Customers.customer_name', 'total_orders' => $query->func()->count('Orders.order_id')])
    ->contain('Customers')
    ->groupBy(['Customers.customer_name'])
    ->having(['total_orders' => greaterThanOrEquals($query->identifier('Customers.minimum_order_count'))]);
```

> [!WARNING]
> To prevent SQL injections, Identifier expressions should never have
> untrusted data passed into them.

### Collation

In situations that you need to deal with accented characters, multilingual data
or case-sensitive comparisons, you can use the `$collation` parameter of `IdentifierExpression`
or `StringExpression` to apply a character expression to a certain collation:

```php
use Cake\Database\Expression\IdentifierExpression;

$collation = 'Latin1_general_CI_AI'; //sql server example
$query = $cities->find()
    ->where(function (QueryExpression $exp, Query $q) use ($collation) {
        return $exp->like(new IdentifierExpression('name', $collation), '%São José%');
    });
# WHERE name COLLATE LIKE Latin1_general_CI_AI "%São José%"
```

Collation names must be simple ASCII names; whitespace and hyphens are
rejected with `InvalidArgumentException`. Choose collations from a fixed list
in application code instead of accepting arbitrary user input.

### Automatically Creating IN Clauses

When building queries using the ORM, you will generally not have to indicate the
data types of the columns you are interacting with, as CakePHP can infer the
types based on the schema data. If in your queries you'd like CakePHP to
automatically convert equality to `IN` comparisons, you'll need to indicate
the column data type:

```php
$query = $articles->find()
    ->where(['id' => $ids], ['id' => 'integer[]']);
```

The above will automatically create `id IN (...)` instead of `id = ?`. This
can be useful when you do not know whether you will get a scalar or array of
parameters. The `[]` suffix on any data type name indicates to the query
builder that you want the data handled as an array. If the data is not an array,
it will first be cast to an array. After that, each value in the array will
be cast using the [type system](../orm/database-basics#data-types). This works with
complex types as well. For example, you could take a list of DateTime objects
using:

```php
$query = $articles->find()
    ->where(['post_date' => $dates], ['post_date' => 'date[]']);
```

When you already have a list of values or a subquery, use the `in()` or
`notIn()` predicates directly:

```php
use function Cake\Database\Expression\in;

$query = $articles->find()
    ->where(['id' => in($ids)]);
```

### Automatic IS NULL Creation

When a condition value can be `null` or a non-null value, use `equals()` to
automatically create the correct expression:

```php
use function Cake\Database\Expression\equals;

$query = $categories->find()
    ->where(['parent_id' => equals($parentId)]);
```

The above will generate `parent_id = :c1` or `parent_id IS NULL` depending on
whether `$parentId` is `null`. Use `isNull()` for an unconditional null check.
A plain condition such as `['parent_id' => null]` raises an
`InvalidArgumentException`. Use a null-aware predicate or an explicit `IS`
operator, such as `['parent_id IS' => $parentId]`.

### Automatic IS NOT NULL Creation

Use `notEquals()` to compare against a value that can be `null`:

```php
use function Cake\Database\Expression\notEquals;

$query = $categories->find()
    ->where(['parent_id' => notEquals($parentId)]);
```

The above will generate `parent_id != :c1` or `parent_id IS NOT NULL`
depending on whether `$parentId` is `null`. Use `isNotNull()` for an
unconditional non-null check. You can also use an explicit `IS NOT` operator,
such as `['parent_id IS NOT' => $parentId]`. Ordering and pattern predicates such as
`greaterThan()` and `like()` reject `null` values.

### Raw Expressions

When you cannot construct the SQL you need using the query builder, you can use
expression objects to add snippets of SQL to your queries:

```php
$query = $articles->find();
$expr = $query->expr()->add('1 + 1');
$query->select(['two' => $expr]);
```

`Expression` objects can be used with any query builder methods like
`where()`, `limit()`, `groupBy()`, `select()` and many other methods.

> [!WARNING]
> Using expression objects leaves you vulnerable to SQL injection. You should
> never use untrusted data into expressions.

### Using Connection Roles

If you have configured [Read And Write Connections](../orm/database-basics#read-and-write-connections) in your application,
you can have a query run on the `read` connection using one of the role
methods:

```php
// Run a query on the read connection
$query->useReadRole();

// Run a query on the write connection (default)
$query->useWriteRole();
```

::: info Added in version 4.5.0
Query role methods were added in 4.5.0
:::

### Expression Conjuction

It is possible to change the conjunction used to join conditions in a query
expression using the method `setConjunction`:

```php
$query = $articles->find();
$expr = $query->expr(['1','1'])->setConjunction('+');
$query->select(['two' => $expr]);
```

And can be used combined with aggregations too:

```php
$query = $products->find();
$query->select(function ($query) {
        $stockQuantity = $query->func()->sum('Stocks.quantity');
        $totalStockValue = $query->func()->sum(
                $query->expr(['Stocks.quantity', 'Products.unit_price'])
                    ->setConjunction('*'),
        );

        return [
            'Products.name',
            'stock_quantity' => $stockQuantity,
            'Products.unit_price',
            'total_stock_value' => $totalStockValue,
        ];
    })
    ->innerJoinWith('Stocks')
    ->groupBy(['Products.id', 'Products.name', 'Products.unit_price']);
```

### Tuple Comparison

Tuple comparison involves comparing two rows of data (tuples) element by element,
typically using comparison operators like `<, >, =`:

```php
use function Cake\Database\Expression\{lessThan, lessThanOrEquals};

$products->find()
    ->where([
        'OR' => [
            ['unit_price' => lessThan(20)],
            ['unit_price' => 20, 'tax_percentage' => lessThanOrEquals(5)],
        ]
    ]);

# WHERE (unit_price < 20 OR (unit_price = 20 AND tax_percentage <= 5))
```

The same result can be achieved using `TupleComparison`:

```php
use Cake\Database\Expression\TupleComparison;

$products->find()
    ->where(
        new TupleComparison(
            ['unit_price', 'tax_percentage'],
            [20, 5],
            ['integer', 'integer'], # type of each value
            '<=',
        )
    );

# WHERE (unit_price, tax_percentage) <= (20, 5))
```

Tuple Comparison can also be used with `IN` and the result can be transformed
even on DBMS that does not natively support it:

```php
$articles->find()
        ->where(
            new TupleComparison(
                ['articles.id', 'articles.author_id'],
                [[10, 10], [30, 10]],
                ['integer', 'integer'],
                'IN',
            ),
        );

# WHERE (1) = ( SELECT (1) WHERE ( ( articles.id = : 10 AND articles.author_id = : 10 ) OR ( articles.id = : 30 AND articles.author_id = : 30 ) ) )
```

> [!NOTE]
> Tuple comparison transform only supports the `IN` and `=` operators

### Optimizer Hints

Optimizer hints allow you to control execution plans at the individual query
level:

```php
$query->optimizerHint(['NO_BKA(articles)']);
```

Optimizer hints are currently only supported by MySQL and Postgres (via an
extension).

::: info Added in version 5.3.0
`Query::optimizerHint()` was added.
:::

### Getting the Driver

`method` Cake\\Database\\Query::**getDriver**(): Driver

You can get the `Driver` instance for the current connection role from a query:

```php
$driver = $query->getDriver();
```

::: info Added in version 5.3.0
`Query::getDriver()` was added.
:::

## Getting Results

Once you've made your query, you'll want to retrieve rows from it. There are
a few ways of doing this:

```php
// Iterate the query
foreach ($query as $row) {
    // Do stuff.
}

// Get the results
$results = $query->all();
```

You can use [any of the collection](../core-libraries/collections) methods
on your query objects to pre-process or transform the results:

```php
// Use one of the collection methods.
$ids = $query->map(function ($row) {
    return $row->id;
});

$maxAge = $query->max(function ($max) {
    return $max->age;
});
```

You can use `first` or `firstOrFail` to retrieve a single record. These
methods will alter the query adding a `LIMIT 1` clause:

```php
// Get just the first row
$row = $query->first();

// Get the first row or an exception.
$row = $query->firstOrFail();
```

<a id="query-count"></a>

### Returning the Total Count of Records

Using a single query object, it is possible to obtain the total number of rows
found for a set of conditions:

```php
$total = $articles->find()->where(['is_active' => true])->count();
```

The `count()` method will ignore the `limit`, `offset` and `page`
clauses, thus the following will return the same result:

```php
$total = $articles->find()->where(['is_active' => true])->limit(10)->count();
```

This is useful when you need to know the total result set size in advance,
without having to construct another `SelectQuery` object. Likewise, all result
formatting and map-reduce routines are ignored when using the `count()`
method.

Moreover, it is possible to return the total count for a query containing group
by clauses without having to rewrite the query in any way. For example, consider
this query for retrieving article ids and their comments count:

```php
$query = $articles->find();
$query->select(['Articles.id', $query->func()->count('Comments.id')])
    ->matching('Comments')
    ->groupBy(['Articles.id']);
$total = $query->count();
```

After counting, the query can still be used for fetching the associated
records:

```php
$list = $query->all();
```

Sometimes, you may want to provide an alternate method for counting the total
records of a query. One common use case for this is providing
a cached value or an estimate of the total rows, or to alter the query to remove
expensive unneeded parts such as left joins. This becomes particularly handy
when using the CakePHP built-in pagination system which calls the `count()`
method:

```php
$query = $query->where(['is_active' => true])->counter(function ($query) {
    return 100000;
});
$query->count(); // Returns 100000
```

In the example above, when the pagination component calls the count method, it
will receive the estimated hard-coded number of rows.

<a id="caching-query-results"></a>

### Caching Loaded Results

When fetching entities that don't change often you may want to cache the
results. The `SelectQuery` class makes this simple:

```php
$query->cache('recent_articles');
```

Will enable caching on the query's result set. If only one argument is provided
to `cache()` then the 'default' cache configuration will be used. You can
control which caching configuration is used with the second parameter:

```php
// String config name.
$query->cache('recent_articles', 'dbResults');

// Instance of CacheEngine
$query->cache('recent_articles', $memcache);
```

In addition to supporting static keys, the `cache()` method accepts a function
to generate the key. The function you give it will receive the query as an
argument. You can then read aspects of the query to dynamically generate the
cache key:

```php
// Generate a key based on a simple checksum
// of the query's where clause
$query->cache(function ($q) {
    return 'articles-' . md5(serialize($q->clause('where')));
});
```

The cache method makes it simple to add cached results to your custom finders or
through event listeners.

When the results for a cached query are fetched the following happens:

1. If the query has results set, those will be returned.
2. The cache key will be resolved and cache data will be read. If the cache data
    is not empty, those results will be returned.
3. If the cache misses, the query will be executed, the `Model.beforeFind` event
    will be triggered, and a new `ResultSet` will be created. This
    `ResultSet` will be written to the cache and returned.

> [!NOTE]
> You cannot cache a streaming query result.

## Loading Associations

The builder can help you retrieve data from multiple tables at the same time
with the minimum amount of queries possible. To be able to fetch associated
data, you first need to setup associations between the tables as described in
the [Associations - Linking Tables Together](../orm/associations) section. This technique of combining queries
to fetch associated data from other tables is called **eager loading**.

<!--@include: ./retrieving-data-and-resultsets.md#contain-->

### Filtering by Associated Data

<!--@include: ./retrieving-data-and-resultsets.md#filtering-->

### Adding Joins

In addition to loading related data with `contain()`, you can also add
additional joins with the query builder:

```php
$query = $articles->find()
    ->join([
        'table' => 'comments',
        'alias' => 'c',
        'type' => 'LEFT',
        'conditions' => 'c.article_id = articles.id',
    ]);
```

You can append multiple joins at the same time by passing an associative array
with multiple joins:

```php
$query = $articles->find()
    ->join([
        'c' => [
            'table' => 'comments',
            'type' => 'LEFT',
            'conditions' => 'c.article_id = articles.id',
        ],
        'u' => [
            'table' => 'users',
            'type' => 'INNER',
            'conditions' => 'u.id = articles.user_id',
        ]
    ]);
```

As seen above, when adding joins the alias can be the outer array key. Join
conditions can also be expressed as an array of conditions:

```php
use function Cake\Database\Expression\greaterThan;

$query = $articles->find()
    ->join([
        'c' => [
            'table' => 'comments',
            'type' => 'LEFT',
            'conditions' => [
                'c.created' => greaterThan(new DateTime('-5 days')),
                'c.moderated' => true,
                'c.article_id = articles.id',
            ]
        ],
    ], ['c.created' => 'datetime', 'c.moderated' => 'boolean']);
```

When creating joins by hand and using array based conditions, you need to
provide the datatypes for each column in the join conditions. By providing
datatypes for the join conditions, the ORM can correctly convert data types into
SQL. In addition to `join()` you can use `rightJoin()`, `leftJoin()` and
`innerJoin()` to create joins:

```php
// Join with an alias and string conditions
$query = $articles->find();
$query->leftJoin(
    ['Authors' => 'authors'],
    ['Authors.id = Articles.author_id']);

// Join with an alias, array conditions, and types
$query = $articles->find();
$query->innerJoin(
    ['Authors' => 'authors'],
    [
        'Authors.promoted' => true,
        'Authors.created' => new DateTime('-5 days'),
        'Authors.id = Articles.author_id',
    ],
    [
        'Authors.promoted' => 'boolean',
        'Authors.created' => 'datetime',
    ]
);
```

It should be noted that if you set the `quoteIdentifiers` option to `true` when
defining your `Connection`, join conditions between table fields should be set as follow:

```php
$query = $articles->find()
    ->join([
        'c' => [
            'table' => 'comments',
            'type' => 'LEFT',
            'conditions' => [
                'c.article_id' => new \Cake\Database\Expression\IdentifierExpression('articles.id'),
            ],
        ],
    ]);
```

This ensures that all of your identifiers will be quoted across the Query, avoiding errors with
some database Drivers (PostgreSQL notably)

## Inserting Data

Unlike earlier examples, you should can't use `find()` to create insert queries.
Instead, create a new `InsertQuery` object using `insertQuery()`:

```php
$query = $articles->insertQuery();
$query->insert(['title', 'body'])
    ->values([
        'title' => 'First post',
        'body' => 'Some body text',
    ])
    ->execute();
```

To insert multiple rows with only one query, you can chain the `values()`
method as many times as you need:

```php
$query = $articles->insertQuery();
$query->insert(['title', 'body'])
    ->values([
        'title' => 'First post',
        'body' => 'Some body text',
    ])
    ->values([
        'title' => 'Second post',
        'body' => 'Another body text',
    ])
    ->execute();
```

Generally, it is easier to insert data using entities and
`Cake\ORM\Table::save()`. By composing a `SELECT` and
`INSERT` query together, you can create `INSERT INTO ... SELECT` style
queries:

```php
$select = $articles->find()
    ->select(['title', 'body', 'published'])
    ->where(['id' => 3]);

$query = $articles->insertQuery()
    ->insert(['title', 'body', 'published'])
    ->values($select)
    ->execute();
```

> [!NOTE]
> Inserting records with the query builder will not trigger events such as
> `Model.afterSave`. Instead you should use the [ORM to save
> data](../orm/saving-data).

<a id="query-builder-updating-data"></a>

## Updating Data

As with insert queries, you should not use `find()` to create update queries.
Instead, create new a `Query` object using `updateQuery()`:

```php
$query = $articles->updateQuery();
$query->set(['published' => true])
    ->where(['id' => $id])
    ->execute();
```

Generally, it is easier to update data using entities and
`Cake\ORM\Table::patchEntity()`.

> [!NOTE]
> Updating records with the query builder will not trigger events such as
> `Model.afterSave`. Instead you should use the [ORM to save
> data](../orm/saving-data).

## Deleting Data

As with insert queries, you can't use `find()` to create delete queries.
Instead, create new a query object using `deleteQuery()`:

```php
$query = $articles->deleteQuery();
$query->where(['id' => $id])
    ->execute();
```

Generally, it is easier to delete data using entities and
`Cake\ORM\Table::delete()`.

## SQL Injection Prevention

While the ORM and database abstraction layers prevent most SQL injections
issues, it is still possible to leave yourself vulnerable through improper use.

When using condition arrays, the key/left-hand side as well as single value
entries must not contain user data:

```php
$query->where([
    // Data on the key/left-hand side is unsafe, as it will be
    // inserted into the generated query as-is
    $userData => $value,

    // The same applies to single value entries, they are not
    // safe to use with user data in any form
    $userData,
    "MATCH (comment) AGAINST ($userData)",
    'created < NOW() - ' . $userData,
]);
```

When using the expression builder, column names must not contain user data:

```php
$query->where(function (QueryExpression $exp) use ($userData, $values) {
    // Column names in all expressions are not safe.
    return $exp->in($userData, $values);
});
```

When building function expressions, function names should never contain user
data:

```php
// Not safe.
$query->func()->{$userData}($arg1);

// Also not safe to use an array of
// user data in a function expression
$query->func()->coalesce($userData);
```

Raw expressions are never safe:

```php
$expr = $query->expr()->add($userData);
$query->select(['two' => $expr]);
```

### Binding values

It is possible to protect against many unsafe situations by using bindings.
Values can be bound to queries using the `Cake\Database\Query::bind()`
method.

The following example would be a safe variant of the unsafe, SQL injection prone
example given above:

```php
$query
    ->where([
        'MATCH (comment) AGAINST (:userData)',
        'created < NOW() - :moreUserData',
    ])
    ->bind(':userData', $userData, 'string')
    ->bind(':moreUserData', $moreUserData, 'datetime');
```

> [!NOTE]
> Unlike `Cake\Database\StatementInterface::bindValue()`,
> `Query::bind()` requires to pass the named placeholders including the
> colon!

## More Complex Queries

If your application requires using more complex queries, you can express many
complex queries using the ORM query builder.

### Unions

Unions are created by composing one or more select queries together:

```php
$inReview = $articles->find()
    ->where(['need_review' => true]);

$unpublished = $articles->find()
    ->where(['published' => false]);

$unpublished->union($inReview);
```

You can create `UNION ALL` queries using the `unionAll()` method:

```php
$inReview = $articles->find()
    ->where(['need_review' => true]);

$unpublished = $articles->find()
    ->where(['published' => false]);

$unpublished->unionAll($inReview);
```

### Intersections

Intersections allow you to combine the result sets of two queries together and
finding results with overlapping results. Intersections are created by composing
one or more select queries together:

```php
$inReview = $articles->find()
    ->where(['need_review' => true]);

$unpublished = $articles->find()
    ->where(['published' => false]);

$unpublished->intersect($inReview);
```

You can create `INTERSECT ALL` queries using the `intersectAll()` method:

```php
$inReview = $articles->find()
    ->where(['need_review' => true]);

$unpublished = $articles->find()
    ->where(['published' => false]);

$unpublished->intersectAll($inReview);
```

::: info Added in version 5.1.0
`intersect()` and `intersectAll()` were added.
:::

### Except

Except operations allow you to return rows from one query that do not appear
in another query. Except queries are created by composing one or more select
queries together:

```php
$allArticles = $articles->find();

$published = $articles->find()
    ->where(['published' => true]);

$allArticles->except($published);
```

You can create `EXCEPT ALL` queries using the `exceptAll()` method:

```php
$allArticles = $articles->find();

$published = $articles->find()
    ->where(['published' => true]);

$allArticles->exceptAll($published);
```

`EXCEPT ALL` is supported on PostgreSQL and recent MySQL/MariaDB versions.
It is not supported on SQLite or SQL Server.

::: info Added in version 5.4.0
`except()` and `exceptAll()` were added.
:::

### Subqueries

Subqueries enable you to compose queries together and build conditions and
results based on the results of other queries:

```php
use function Cake\Database\Expression\{in, like};

$matchingComment = $articles->getAssociation('Comments')->find()
    ->select(['article_id'])
    ->distinct()
    ->where(['comment' => like('%CakePHP%')]);

// Use a subquery to create conditions
$query = $articles->find()
    ->where(['id' => in($matchingComment)]);

// Join the results of a subquery into another query.
// Giving the subquery an alias provides a way to reference
// results in subquery.
$query = $articles->find();
$query->from(['matches' => $matchingComment])
    ->innerJoin(
        ['Articles' =>  'articles'],
        ['Articles.id' => $query->identifier('matches.id') ],
    );
```

Subqueries are accepted anywhere a query expression can be used. For example, in
the `select()`, `from()` and `join()` methods. The above example uses a standard
`ORM\Query\SelectQuery` object that will generate aliases, these aliases can make
referencing results in the outer query more complex. As of 4.2.0 you can use
`Table::subquery()` to create a specialized query instance that will not
generate aliases:

```php
use function Cake\Database\Expression\{in, like};

$comments = $articles->getAssociation('Comments')->getTarget();

$matchingComment = $comments->subquery()
    ->select(['article_id'])
    ->distinct()
    ->where(['comment' => like('%CakePHP%')]);

$query = $articles->find()
    ->where(['id' => in($matchingComment)]);
```

### Adding Locking Statements

Most relational database vendors support taking out locks when doing select
operations. You can use the `epilog()` method for this:

```php
// In MySQL
$query->epilog('FOR UPDATE');
```

The `epilog()` method allows you to append raw SQL to the end of queries. You
should never put raw user data into `epilog()`.

### Window Functions

Window functions allow you to perform calculations using rows related to the
current row. They are commonly used to calculate totals or offsets on partial sets of rows
in the query. For example if we wanted to find the date of the earliest and latest comment on
each article we could use window functions:

```php
$query = $articles->find();
$query->select([
    'Articles.id',
    'Articles.title',
    'Articles.user_id',
    'oldest_comment' => $query->func()
        ->min('Comments.created')
        ->partition('Comments.article_id'),
    'latest_comment' => $query->func()
        ->max('Comments.created')
        ->partition('Comments.article_id'),
])
->innerJoinWith('Comments');
```

The above would generate SQL similar to:

```sql
SELECT
    Articles.id,
    Articles.title,
    Articles.user_id
    MIN(Comments.created) OVER (PARTITION BY Comments.article_id) AS oldest_comment,
    MAX(Comments.created) OVER (PARTITION BY Comments.article_id) AS latest_comment,
FROM articles AS Articles
INNER JOIN comments AS Comments
```

Window expressions can be applied to most aggregate functions. Any aggregate function
that cake abstracts with a wrapper in `FunctionsBuilder` will return an `AggregateExpression`
which lets you attach window expressions. You can create custom aggregate functions
through `FunctionsBuilder::aggregate()`.

These are the most commonly supported window features. Most features are provided
by `AggregateExpresion`, but make sure you follow your database documentation on use and restrictions.

- `orderBy($fields)` Order the aggregate group the same as a query ORDER BY.
- `partition($expressions)` Add one or more partitions to the window based on column
  names.
- `rows($start, $end)` Define a offset of rows that precede and/or follow the
  current row that should be included in the aggregate function.
- `range($start, $end)` Define a range of row values that precede and/or follow
  the current row that should be included in the aggregate function. This
  evaluates values based on the `orderBy()` field.

String arguments for window partitioning, ordering and frame boundaries must
be simple names or values. SQL fragments containing spaces or operators are
rejected with `InvalidArgumentException`. Use an expression object for a
trusted SQL fragment, for example an interval boundary:

```php
use Cake\Database\Expression\QueryExpression;
use Cake\Database\Expression\WindowExpression;

$window = (new WindowExpression())->range(
    new QueryExpression("'1 day'"),
    new QueryExpression("'10 days'"),
);
```

Expression objects contain raw SQL. Construct these fragments from trusted
application code, never directly from request data. The same restriction on
simple names applies to function names passed to `FunctionExpression` and
`AggregateExpression`.

If you need to re-use the same window expression multiple times you can create
named windows using the `window()` method:

```php
$query = $articles->find();

// Define a named window
$query->window('related_article', function ($window, $query) {
    $window->partition('Comments.article_id');

    return $window;
});

$query->select([
    'Articles.id',
    'Articles.title',
    'Articles.user_id',
    'oldest_comment' => $query->func()
        ->min('Comments.created')
        ->over('related_article'),
    'latest_comment' => $query->func()
        ->max('Comments.created')
        ->over('related_article'),
]);
```

### Common Table Expressions

[Common Table Expressions or CTE](https://en.wikipedia.org/wiki/Hierarchical_and_recursive_queries_in_SQL#Common_table_expression)
are useful when building reporting queries where you need to compose the results
of several smaller query results together. They can serve a similar purpose
to database views or subquery results. Common Table Expressions differ from
derived tables and views in a couple ways:

1. Unlike views, you don't have to maintain schema for common table expressions.
    The schema is implicitly based on the result set of the table expression.
2. You can reference the results of a common table expression multiple times
    without incurring performance penalties unlike subquery joins.

As an example lets fetch a list of customers and the number of orders each of
them has made. In SQL we would use:

```sql
WITH orders_per_customer AS (
    SELECT COUNT(*) AS order_count, customer_id FROM orders GROUP BY customer_id
)
SELECT name, orders_per_customer.order_count
FROM customers
INNER JOIN orders_per_customer ON orders_per_customer.customer_id = customers.id
```

To build that query with the ORM query builder we would use:

```php
// Start the final query
$query = $this->Customers->find();

// Attach a common table expression
$query->with(function ($cte) {
    // Create a subquery to use in our table expression
    $q = $this->Orders->subquery();
    $q->select([
        'order_count' => $q->func()->count('*'),
        'customer_id',
    ])
    ->groupBy('customer_id');

    // Attach the new query to the table expression
    return $cte
        ->name('orders_per_customer')
        ->query($q);
});

// Finish building the final query
$query->select([
    'name',
    'order_count' => 'orders_per_customer.order_count',
])
->join([
    // Define the join with our table expression
    'orders_per_customer' => [
        'table' => 'orders_per_customer',
        'conditions' => 'orders_per_customer.customer_id = Customers.id',
    ],
]);
```

If you need to build a recursive query (`WITH RECURSIVE …`), chain `->recursive()` onto `return $cte`.

### Executing Complex Queries

While the query builder makes most queries possible through builder methods,
very complex queries can be tedious and complicated to build. You may want to
[execute the desired SQL directly](../orm/database-basics#running-select-statements).

Executing SQL directly allows you to fine tune the query that will be run.
However, doing so doesn't let you use `contain` or other higher level ORM
features.
