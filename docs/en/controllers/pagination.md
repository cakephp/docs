---
title: "Pagination"
description: "Paginate data in CakePHP: configure pagination, customize queries, sort results, display page numbers, and create user-friendly interfaces."
---

# Pagination

One of the main obstacles of creating flexible and user-friendly web
applications is designing an intuitive user interface. Many applications tend to
grow in size and complexity quickly, and designers and programmers alike find
they are unable to cope with displaying hundreds or thousands of records.
Refactoring takes time, and performance and user satisfaction can suffer.

Displaying a reasonable number of records per page has always been a critical
part of every application and used to cause many headaches for developers.
CakePHP eases the burden on the developer by providing a terse way to
paginate data.

Pagination in CakePHP controllers is done through the `paginate()` method. You
then use `Cake\View\Helper\PaginatorHelper` in your view templates
to generate pagination controls.

## Basic Usage

You can call `paginate()` using an ORM table instance or `Query` object:

```php
public function index()
{
    // Paginate the ORM table.
    $this->set('articles', $this->paginate($this->Articles));

    // Paginate a select query
    $query = $this->Articles->find('published')->contain('Comments');
    $this->set('articles', $this->paginate($query));
}
```

## Advanced Usage

More complex use cases are supported by configuring the `$paginate`
controller property or as the `$settings` argument to `paginate()`. These
conditions serve as the basis for you pagination queries. They are augmented
by the `sort`, `direction`, `limit`, and `page` parameters passed in
from the URL:

```php
class ArticlesController extends AppController
{
    protected array $paginate = [
        'limit' => 25,
        'order' => [
            'Articles.title' => 'asc',
        ],
    ];
}
```

> [!TIP]
> Default `order` options must be defined as an array.

You can also use [Custom Find Methods](../orm/retrieving-data-and-resultsets#custom-find-methods) in pagination by using the `finder` option:

```php
class ArticlesController extends AppController
{
    protected array $paginate = [
        'finder' => 'published',
    ];
}
```

Note: This only works with Table as string input in `$this->paginate('MyTable')`. Once you use `$this->MyTable->find()` as input for `paginate()`, you must directly use that Query object instead.

If your finder method requires additional options you can pass those
as values for the finder:

```php
class ArticlesController extends AppController
{
    // find articles by tag
    public function tags()
    {
        $tags = $this->request->getParam('pass');

        $customFinderOptions = [
            'tags' => $tags,
        ];
        // We're using the $settings argument to paginate() here.
        // But the same structure could be used in $this->paginate
        //
        // Our custom finder is called findTagged inside ArticlesTable.php
        // which is why we're using `tagged` as the key.
        // Our finder should look like:
        // public function findTagged(Query $query, array $tagged = [])
        $settings = [
            'finder' => [
                'tagged' => $customFinderOptions,
            ]
        ];
        $articles = $this->paginate($this->Articles, $settings);
        $this->set(compact('articles', 'tags'));
    }
}
```

In addition to defining general pagination values, you can define more than one
set of pagination defaults in the controller. The name of each model can be used
as a key in the `$paginate` property:

```php
class ArticlesController extends AppController
{
    protected array $paginate = [
        'Articles' => [],
        'Authors' => [],
    ];
}
```

The values of the `Articles` and `Authors` keys could contain all the keys
that a basic `$paginate` array would.

`Controller::paginate()` returns an instance of `Cake\Datasource\Paging\PaginatedResultSet`
which implements the `Cake\Datasource\Paging\PaginatedInterface`.

This object contains the paginated records and the paging params.

## Simple Pagination

By default, `Controller::paginate()` uses the `Cake\Datasource\Paging\NumericPaginator`
class which does a `COUNT()` query to calculate the size of the result set so
that page number links can be rendered. On very large datasets this count query
can be very expensive. In situations where you only want to show 'Next' and 'Previous'
links you can use the 'simple' paginator which does not do a count query:

```php
class ArticlesController extends AppController
{
    protected array $paginate = [
        'className' => 'Simple', // Or use Cake\Datasource\Paging\SimplePaginator::class FQCN
    ];
}
```

When using the `SimplePaginator` you will not be able to generate page
numbers, counter data, links to the last page, or total record count controls.

## Cursor Pagination

`Cake\Datasource\Paging\CursorPaginator` uses the sort values of a row to
find the next or previous page instead of using an offset. This avoids scanning
past earlier pages on deep result sets. Inserts or deletions before the cursor
do not shift the page boundary as they can with offset pagination.

```php
class ArticlesController extends AppController
{
    protected array $paginate = [
        'className' => 'Cursor',
        'order' => ['Articles.created' => 'desc'],
        'limit' => 25,
    ];
}
```

The first request does not need a cursor. Subsequent requests pass the opaque
token in the `cursor` query parameter. In templates, use
[`PaginatorHelper::next()` and `prev()`](../views/helpers/paginator#cursor-pagination)
to generate these links automatically. Changing the sort starts from the first
page.

The returned `Cake\Datasource\Paging\CursorPaginatedResultSet` implements
`Cake\Datasource\Paging\CursorPaginatedInterface`. For API responses or custom
navigation, use its `nextCursor()` and `prevCursor()` methods. Each returns a
token, or `null` when there is no page in that direction:

```php
$articles = $this->paginate($this->Articles, ['className' => 'Cursor']);
$nextCursor = $articles->nextCursor();
$prevCursor = $articles->prevCursor();
```

Cursor pagination does not run a `COUNT()` query and does not provide page
numbers or total counts. The `page` parameter is ignored and any offset on the
query is removed.

The following requirements apply:

- The order must map plain field names to `asc` or `desc` directions. SQL
  expressions are not supported.
- All sort fields, including tiebreakers, must be selected in the results and
  must not contain `NULL` values. Fields must belong to the paginated table or
  be available through a matched association's `_matchingData`.
- The combined sort fields must uniquely identify each row. By default,
  `stableSort` is `true`, appending the primary key in ascending order. You can
  configure [explicit tiebreakers](#stable-sorting), but cannot disable stable
  sorting for cursor pagination.

Cursors are signed using `Security::getSalt()`. Treat them as opaque tokens;
do not build or modify them. Changing the salt invalidates existing cursors.
Invalid cursors, including those generated for a different order, are ignored
and pagination starts from the first page.

::: info Added in version 5.5.0
`CursorPaginator` and `CursorPaginatedInterface` were added.
:::

## Paginating Multiple Queries

You can paginate multiple models in a single controller action, using the
`scope` option both in the controller's `$paginate` property and in the
call to the `paginate()` method:

```php
// Paginate property
protected array $paginate = [
    'Articles' => ['scope' => 'article'],
    'Tags' => ['scope' => 'tag'],
];

// In a controller action
$articles = $this->paginate($this->Articles, ['scope' => 'article']);
$tags = $this->paginate($this->Tags, ['scope' => 'tag']);
$this->set(compact('articles', 'tags'));
```

The `scope` option will result in the paginator looking in
scoped query string parameters. For example, the following URL could be used to
paginate both tags and articles at the same time:

    /dashboard?article[page]=1&tag[page]=3

See the [Paginator Helper Multiple](../views/helpers/paginator#paginator-helper-multiple) section for how to generate scoped HTML
elements and URLs for pagination.

### Paginating the Same Model multiple Times

To paginate the same model multiple times within a single controller action you
need to define an alias for the model.

```php
// In a controller action
$this->paginate = [
    'Articles' => [
        'scope' => 'published_articles',
        'limit' => 10,
        'order' => [
            'id' => 'desc',
        ],
    ],
    'UnpublishedArticles' => [
        'scope' => 'unpublished_articles',
        'limit' => 10,
        'order' => [
            'id' => 'desc',
        ],
    ],
];

$publishedArticles = $this->paginate(
    $this->Articles->find('all', scope: 'published_articles')
        ->where(['published' => true]),
);

// Load an additional table object to allow differentiating in the paginator
$unpublishedArticlesTable = $this->fetchTable('UnpublishedArticles', [
    'className' => 'App\Model\Table\ArticlesTable',
    'table' => 'articles',
    'entityClass' => 'App\Model\Entity\Article',
]);

$unpublishedArticles = $this->paginate(
    $unpublishedArticlesTable->find('all', scope: 'unpublished_articles')
        ->where(['published' => false]),
);
```

## Control which Fields Used for Ordering

By default, sorting can be done on any non-virtual column a table has. This is
sometimes undesirable as it allows users to sort on un-indexed columns that can
be expensive to order by. You can set the allowed list of fields that can be sorted
using the `sortableFields` option. This option is required when you want to
sort on any associated data, or computed fields that may be part of your
pagination query:

```php
protected array $paginate = [
    'sortableFields' => [
        'id', 'title', 'Users.username', 'created',
    ],
];
```

Any requests that attempt to sort on fields not in the allowed list will be
ignored.

## Advanced Sorting with SortableFieldsBuilder

The `SortableFieldsBuilder` provides a powerful way to create user-friendly
sort URLs while maintaining control over database ordering. Instead of exposing
raw field names in URLs, you can map friendly keys to complex sorting logic with
multi-column support and direction control.

### Using the Builder

You can configure sortable fields using a callable that receives a
`SortableFieldsBuilder` instance:

```php
use Cake\Datasource\Paging\SortField;
use Cake\Datasource\Paging\SortableFieldsBuilder;

protected array $paginate = [
    'sortableFields' => function (SortableFieldsBuilder $builder) {
        return $builder
            ->add('id', 'Articles.id')
            ->add('title', 'Articles.title')
            ->add('username', 'Users.username');
    },
];
```

This configuration allows users to sort using friendly keys like `?sort=username`
instead of exposing the full field name `?sort=Users.username`.

### Multi-Column Sorting

The builder supports mapping a single sort key to multiple database fields with
independent direction control. Use the `SortField` class to define complex
sorting:

```php
use Cake\Datasource\Paging\SortField;

protected array $paginate = [
    'sortableFields' => function ($builder) {
        return $builder
            ->add('best-deal', [
                SortField::desc('in_stock'),
                SortField::asc('price'),
            ])
            ->add('popularity', [
                SortField::desc('view_count'),
                SortField::asc('title'),
            ]);
    },
];
```

Now `?sort=best-deal` will order by in-stock items first (descending), then by
price (ascending). When users toggle the direction (e.g., `?sort=best-deal&direction=asc`),
all fields in the array will toggle their directions: in_stock becomes ASC and
price becomes DESC.

### Locked Sort Directions

You can lock a sort direction to prevent users from toggling it. This is useful
when a field should always be sorted in a specific direction:

```php
protected array $paginate = [
    'sortableFields' => function ($builder) {
        return $builder
            ->add('latest', SortField::desc('created', locked: true))
            ->add('id', SortField::asc('id', locked: true));
    },
];
```

With locked directions, the sort key will always use the specified direction
regardless of the `direction` parameter in the URL.

### Combined Sorting Keys

In addition to the traditional `?sort=field&direction=asc` format, you can use
combined sorting keys in URLs:

```text
// These are equivalent
?sort=title&direction=asc
?sort=title-asc

// These are equivalent
?sort=price&direction=desc
?sort=price-desc
?sort=-price
```

This provides a cleaner URL format for applications that prefer it.
The `-field` prefix sorts descending and takes precedence over a separate
`direction` parameter, including for a single sort key.

### Sorting by Multiple Keys

Pass a comma-separated list of sort keys to order by more than one key:

```text
?sort=-created,title
?sort=created-desc,title-asc
```

Both requests sort by `created` descending, then `title` ascending. Keys are
applied from left to right. When more than one key is supplied, the separate
`direction` parameter is ignored. Each key supports the `-field` prefix and
the combined `field-asc` or `field-desc` format. A key without an explicit
direction uses its configured default direction, or ascending otherwise.
Locked directions configured with `SortField` still apply.

Each key is validated against `sortableFields` when configured, including
aliases and keys that map to multiple fields. Without `sortableFields`, only
schema fields of the paginated table are accepted. Invalid and duplicate keys
are skipped. If none are valid, the default `order` is used. Default order
fields are appended after the requested fields without adding duplicates.
Array parameters such as `?sort[]=title` are ignored; use a string instead.

By default, requests can sort by at most three valid, unique keys. Set
`maxSortKeys` to change this limit:

```php
protected array $paginate = [
    'sortableFields' => ['created', 'title', 'id'],
    'maxSortKeys' => 2,
];
```

With this configuration, `?sort=unknown,-created,created,title,id` sorts by
`created` descending and `title` ascending. Invalid and duplicate keys do not
use up the limit, and further valid keys are ignored once the limit is reached.
A key mapped to several database fields counts as one key.

Paginated results expose the following sorting parameters through
`pagingParam()`:

- `sort` and `direction` describe the first accepted key and its requested
  direction. They remain strings for compatibility with single-key sorting.
- `sorts` maps accepted keys to their applied directions. This can differ from
  the requested direction when a key has a default or locked direction. It is
  available for single-key sorts too, and is `null` when the default order is
  used.
- `sortQuery` contains the normalized request string for a multi-key sort,
  such as `-created,title`. It is `null` for a single-key sort.
- `completeSort` contains the database fields and directions applied to the
  query, including the appended default order fields.

Pagination links preserve the multi-key sort. Links created with
`PaginatorHelper::sort()` replace it with a single key. See
[Sorting with Multiple Keys](../views/helpers/paginator#sorting-with-multiple-keys).

::: info Added in version 5.5.0
Comma-separated sort keys, the `-field` prefix, `maxSortKeys`, and the `sorts`
and `sortQuery` paging parameters were added.
:::

### Simple Array Configuration

For basic use cases where you just need to allow sorting on specific fields
without mapping or multi-column support, you can still use the simple array
format:

```php
protected array $paginate = [
    'sortableFields' => [
        'id', 'title', 'Users.username', 'created',
    ],
];
```

## Stable Sorting

When multiple rows have the same sort values, their order can vary between
requests. With offset pagination, this can cause a row to appear on more than
one page or be skipped. Use `stableSort` to append tiebreaker fields after the
requested sort and the default `order`:

```php
$articles = $this->paginate($this->Articles, [
    'order' => ['Articles.created' => 'desc'],
    'stableSort' => true,
]);
// Orders by Articles.created DESC, Articles.id ASC.
```

`true` uses all fields of the table's primary key. You can also provide a
single field name, a list of fields, or a map of fields to directions:

```php
// A single tiebreaker field, ascending.
$settings = ['stableSort' => 'uuid'];

// Multiple tiebreakers, ascending.
$settings = ['stableSort' => ['created', 'id']];

// Explicit directions, for example to match a composite index.
$settings = ['stableSort' => ['created' => 'desc', 'id' => 'asc']];
$articles = $this->paginate($this->Articles, $settings);
```

Fields without a direction use `asc`. Explicit directions accept `asc` or
`desc`, case-insensitively. A field already present in the order is not added
again, whether it is qualified with the table alias or not. Choose tiebreakers
that make the combined order unique.

`stableSort` defaults to `false` for `NumericPaginator` and `SimplePaginator`,
so existing queries keep their ordering unless you enable it. Deterministic
ordering resolves ties, but offset pagination can still shift when records are
inserted, deleted, or their sort values change between requests.

::: warning Indexes and grouped queries
Appending tiebreakers changes the generated `ORDER BY`. An index covering only
the original sort field may no longer avoid a database sort. Consider a
composite index covering the sort fields and tiebreakers, with matching
directions.

Queries using `GROUP BY` or aggregates can fail under `ONLY_FULL_GROUP_BY` if
the tiebreaker is not part of the grouping. Configure appropriate fields
explicitly, or leave `stableSort` disabled for those queries when using numeric
or simple pagination.
:::

::: info Added in version 5.5.0
The `stableSort` option was added.
:::

## Limit the Maximum Number of Rows per Page

The number of results that are fetched per page is exposed to the user as the
`limit` parameter. It is generally undesirable to allow users to fetch all
rows in a paginated set. The `maxLimit` option asserts that no one can set
this limit too high from the outside. By default, CakePHP limits the maximum
number of rows that can be fetched to 100. If this default is not appropriate
for your application, you can adjust it as part of the pagination options, for
example reducing it to `10`:

```php
protected array $paginate = [
    // Other keys here.
    'maxLimit' => 10,
];
```

If the request's limit param is greater than this value, it will be reduced to
the `maxLimit` value.

## Out of Range Page Requests

`Controller::paginate()` will throw a `NotFoundException` when trying to
access a non-existent page, i.e. page number requested is greater than total
page count.

So you could either let the normal error page be rendered or use a try catch
block and take appropriate action when a `NotFoundException` is caught:

```php
use Cake\Http\Exception\NotFoundException;

public function index()
{
    try {
        $this->paginate();
    } catch (NotFoundException $e) {
        // Do something here like redirecting to first or last page.
        // $e->getPrevious()->getAttributes('pagingParams') will give you required info.
    }
}
```

## Using a paginator class directly

You can also use a paginator directly.

```php
// Create a paginator
$paginator = new \Cake\Datasource\Paginator\NumericPaginator();

// Paginate the model
$results = $paginator->paginate(
    // Query or table instance which you need to paginate
    $this->fetchTable('Articles'),
    // Request params
    $this->request->getQueryParams(),
    // Config array having the same structure as options as Controller::$paginate
    [
        'finder' => 'latest',
    ]
);
```

## Pagination in the View

Check the `Cake\View\Helper\PaginatorHelper` documentation for
how to create links for pagination navigation.
