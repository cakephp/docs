---
title: "Data Transfer Objects (DTOs)"
description: "Learn when to use a DTO or an entity in CakePHP. Build an article preview that works with saved drafts and unsaved form data."
---

# Data Transfer Objects (DTOs)

When you edit an article in CakePHP, an [entity](../orm/entities) already
does a lot for you. It tracks changes, holds validation errors and gives
your template access to the article's fields. Why add another class?

Imagine adding a **Preview** button to your editor. To preview a saved
draft, you load it from the database. To preview a writer's latest edits,
you read the text from the form. Either way, the preview template needs
just two strings, `title` and `body`.

A **Data Transfer Object** (DTO) is a PHP object that carries the values
another part of your application needs. For the preview, we'll define an
`ArticleDto` whose constructor requires those two strings. Whether you
start with a [query result](#projecting-query-results) or
[form data](#mapping-request-data), the template can always read
`$article->title` and `$article->body`.

**DTOs are independent of the model layer.** You can build the preview
directly from the submitted text without creating an entity or loading a
table.

## When to Use a DTO

An entity can represent an unsaved article too. The advantage of a DTO is
that **it makes the preview's requirements explicit**.

Suppose someone reuses a query from the article list for the preview. It
selects only `id` and `title`. The result is still an `Article` entity, so
you might only discover the missing `body` when you render the preview.
With the constructor shown below, PHP reports the missing argument as
soon as CakePHP tries to create the `ArticleDto`.

If the form already works well with an entity, adding a DTO just to copy
the same fields gives you an extra class to maintain.

| What do you need to do? | What to use |
| --- | --- |
| Edit an article, show validation errors or save changes | An entity |
| Give the preview a title and body from either a query or a form | A DTO |
| Read a few values once in the current method | An array |

You can use both objects in the same controller. In this guide, `preview()`
passes the DTO to the template. The `add()` action uses its values to
[validate and save an entity](#validating-and-saving-the-article).
If another view needs different fields, you can
[give it its own DTO](#when-to-use-multiple-dtos).

## Creating Your First DTO

Create **src/Dto/ArticleDto.php** with the two fields needed for the preview.
We use **src/Dto/** to keep DTOs together. CakePHP requires no special
directory, base class or interface.

```php
namespace App\Dto;

readonly class ArticleDto
{
    public function __construct(
        public string $title,
        public string $body,
    ) {
    }
}
```

You can create and read this object like any other PHP object.

```php
use App\Dto\ArticleDto;

$article = new ArticleDto(
    title: 'Baking bread',
    body: 'Mix the flour and water.',
);
echo $article->title; // Baking bread
```

Using `readonly` is optional. Here it prevents callers from changing the title
or body after construction.

### Required and Optional Fields

What if the writer has only entered a title? With the constructor above,
`new ArticleDto(title: 'Baking bread')` throws an `ArgumentCountError`
because the constructor requires both arguments.

If you want to allow a title-only draft, give `$body` a default value.

```php
public function __construct(
    public string $title,
    public ?string $body = null,
) {
}
```

The `?` lets you pass `null`. The `= null` lets you omit the argument when
calling the constructor.

```php
$article = new ArticleDto(title: 'Baking bread');
// $article->body is null.
```

For the rest of this guide, we'll keep the original constructor because
the preview expects both fields to be strings.

## Projecting Query Results

To preview a saved draft, you can have CakePHP build the same `ArticleDto`
from a query result. Since CakePHP 5.3, `projectAs()` lets you choose the
class for each row. In `ArticlesController`, fetch the draft with ID `1`.

```php
use App\Dto\ArticleDto;

$article = $this->Articles->find()
    ->select(['title', 'body'])
    ->where(['id' => 1])
    ->projectAs(ArticleDto::class)
    ->firstOrFail();

echo $article->title; // Baking bread
```

CakePHP matches the selected fields, `title` and `body`, to the constructor
parameters. The query uses `id` to find the draft, so you can leave it out
of both `select()` and the DTO.

When a column is missing, CakePHP's constructor mapping uses the parameter's
default value. If there is no default but the parameter allows `null`,
CakePHP supplies `null`. Otherwise, PHP reports a missing argument.

For more ways to map rows and associated data, see
[Projecting Results Into DTOs](../orm/query-builder#dto-projection)
in the Query Builder chapter.

## How CakePHP Creates DTOs

The query above returns the `title` and `body` that `ArticleDto` expects,
so CakePHP can call the constructor directly. When a writer submits an
article, you may want to trim the title and ignore extra form fields
before creating the DTO.

You can put that logic in a **factory method** on your DTO called
`createFromArray()`. CakePHP passes an array of values to this public static
method, and the method returns a new DTO.

| Source | Feature | `createFromArray()` |
| --- | --- | --- |
| Query result | `projectAs()` (5.3+) | Optional, used if defined |
| Request data | `#[RequestToDto]` (5.4+) | Required |

> [!NOTE]
> CakePHP looks for `createFromArray()` by name. Your DTO can be a plain PHP
> class or a class from a third-party library that follows this convention.
> No CakePHP interface or base class is required.
>
> If you add `createFromArray()` for request mapping, `projectAs()` will also
> use it for every row, even if the constructor already matches the columns.

For a query, a factory method is useful when you want to combine several
columns into one property. See
[DTO Creation Methods](../orm/query-builder#dto-creation-methods).

## Mapping Request Data

Now the writer wants to preview unsaved changes. The form submits the same
two fields as the query. Add `createFromArray()` to **src/Dto/ArticleDto.php**
so CakePHP can build an `ArticleDto` from those fields.

```php
namespace App\Dto;

readonly class ArticleDto
{
    public function __construct(
        public string $title,
        public string $body,
    ) {
    }

    public static function createFromArray(array $data): self
    {
        $title = $data['title'] ?? '';
        $body = $data['body'] ?? '';

        return new self(
            title: is_string($title) ? trim($title) : '',
            body: is_string($body) ? trim($body) : '',
        );
    }
}
```

You can try the mapping before connecting it to a controller.

```php
use App\Dto\ArticleDto;

$input = ArticleDto::createFromArray([
    'title' => '  Baking bread  ',
    'body' => 'Mix the flour and water.',
    'published' => true,
]);

echo $input->title; // Baking bread
```

The factory trims whitespace and ignores the extra `published` key.
The earlier `projectAs()` query now calls this factory too. Remember the
query that left out `body`? The factory now supplies an empty string, so
the constructor receives both arguments. If a missing field should be an
error for saved drafts, you can
[use separate DTOs](#when-to-use-multiple-dtos) for queries and forms.

Since CakePHP 5.4, adding `#[RequestToDto]` to a controller action parameter
tells CakePHP to call this factory **before the action runs**. For this
endpoint, choose `Body` explicitly so that query string parameters cannot
supply article fields.

```php
use App\Dto\ArticleDto;
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;

public function preview(
    #[RequestToDto(source: RequestToDtoSource::Body)] ArticleDto $input,
): void {
    $this->set('article', $input);
}
```

The preview template can now read `$article->title` and `$article->body`
just as it would for the saved draft.

You don't need to register the DTO as a service. See
[Request to DTO Mapping](dependency-injection#request-to-dto-mapping)
for details on the attribute and
[Configuring the Data Source](dependency-injection#configuring-the-data-source)
for query parameters and the default behavior.

## Validating and Saving the Article

When the writer decides to save the article, the title and body must both
have content. Mapping data into a DTO doesn't run your table's validation
rules. Our factory turns missing, blank or non-string values into empty
strings so the table validator can report an error for each affected field.

In **src/Model/Table/ArticlesTable.php**, add these rules to your
[default validator](../orm/validation#creating-a-default-validation-set).

```php
use Cake\Validation\Validator;

public function validationDefault(Validator $validator): Validator
{
    return $validator
        ->notEmptyString('title', 'Enter a title.')
        ->notEmptyString('body', 'Enter the article body.');
}
```

In `ArticlesController::add()`, use the same `ArticleDto` as in the preview.
Pass the two fields to `patchEntity()` so the table can validate them before
saving the article.

```php
use App\Dto\ArticleDto;
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;
use Cake\Http\Response;

public function add(
    #[RequestToDto(source: RequestToDtoSource::Body)] ArticleDto $input,
): ?Response {
    $article = $this->Articles->newEmptyEntity();
    if ($this->request->is('post')) {
        $article = $this->Articles->patchEntity($article, [
            'title' => $input->title,
            'body' => $input->body,
        ]);

        if ($this->Articles->save($article)) {
            return $this->redirect(['action' => 'index']);
        }
    }

    $this->set('article', $article);

    return null;
}
```

On the first visit, the form receives an empty entity. On submission,
`$input` carries the submitted values and `$article` holds the fields and
any [validation errors](../orm/validation#validating-request-data).
Make sure `title` and `body` allow [mass assignment](../orm/entities#mass-assignment).

Try submitting a title containing only spaces. The factory trims it, the
table validator rejects the empty title, and the form can display
`Enter a title.` When the [save](../orm/saving-data#saving-entities)
succeeds, the browser redirects to the article list.

## Using DTOs in JSON Responses

Suppose you want the article list to return just the title and body of each
article. You already have a class with those two fields. Use `projectAs()`
to create an `ArticleDto` for each row and let `JsonView` serialize the list.

```php
use App\Dto\ArticleDto;
use Cake\View\JsonView;

public function viewClasses(): array
{
    return [JsonView::class];
}

public function index(): void
{
    $articles = $this->Articles->find()
        ->select(['title', 'body'])
        ->projectAs(ArticleDto::class)
        ->all();

    $this->set(compact('articles'));
    $this->viewBuilder()->setOption('serialize', ['articles']);
}
```

Request the `index` action with `Accept: application/json` to
[select JsonView](../views/json-and-xml-views#defining-view-classes-to-negotiate-with).
With one article in the database, the response looks like this.

```json
{
    "articles": [
        {
            "title": "Baking bread",
            "body": "Mix the flour and water."
        }
    ]
}
```

The [`serialize` option](../views/json-and-xml-views#using-data-views-with-the-serialize-key)
chooses the view variables to include. Passing `['articles']` keeps the
`articles` key in the response. The public properties of `ArticleDto`
determine which fields appear inside each item.

For an example that adds computed fields such as a URL slug, see
[Using DTOs for API Responses](../orm/query-builder#using-dtos-for-api-responses).

## When to Use Multiple DTOs

One `ArticleDto` works for the saved draft and the form because both use
the same fields and mapping rules. CakePHP lets you choose how many DTOs
you need for a given entity.

Now suppose you need a sidebar with links to recent articles. Each link
needs an ID and a title. You can skip fetching the body and keep the JSON
response above unchanged by giving the sidebar its own class in
**src/Dto/ArticleSummaryDto.php**.

```php
namespace App\Dto;

readonly class ArticleSummaryDto
{
    public function __construct(
        public int $id,
        public string $title,
    ) {
    }
}
```

In the sidebar query, select only the fields the summary needs.

```php
use App\Dto\ArticleSummaryDto;

$summaries = $this->Articles->find()
    ->select(['id', 'title'])
    ->projectAs(ArticleSummaryDto::class)
    ->all();
```

The summary only receives query results, so its constructor is enough.
You can also split DTOs when the fields match but the rules differ. For
example, if only new submissions should be trimmed, move the factory to
a separate `CreateArticleDto` and let the ORM construct `ArticleDto` from
the stored values directly.

## Including Associated Data

Suppose the sidebar should also display each author's name. You can
extend the summary without changing what writers submit. Create
**src/Dto/AuthorDto.php**.

```php
namespace App\Dto;

readonly class AuthorDto
{
    public function __construct(public string $name)
    {
    }
}
```

Add an optional parameter to the end of the `ArticleSummaryDto` constructor.

```php
public function __construct(
    public int $id,
    public string $title,
    public ?AuthorDto $author = null,
) {
}
```

If `Articles` belongs to `Authors`, load the association with `contain()`.
Include the foreign key and the author's name in `select()`. The mapper uses
the type of `$author` to build an `AuthorDto` from the associated row.

```php
use App\Dto\ArticleSummaryDto;

$summaries = $this->Articles->find()
    ->select([
        'Articles.id',
        'Articles.title',
        'Articles.author_id',
        'Authors.name',
    ])
    ->contain(['Authors'])
    ->projectAs(ArticleSummaryDto::class)
    ->all();

foreach ($summaries as $summary) {
    echo $summary->author?->name ?? 'Unknown author';
}
```

For collections such as an article's comments, see
[Nested Association DTOs](../orm/query-builder#nested-association-dtos)
for an example using `#[CollectionOf]`.

## Passing a DTO to a Service

If a controller and a console command both export articles as plain text,
you can share that logic in a service. The service only needs the title
and body, so it can accept the same `ArticleDto` from either caller.

```php
namespace App\Service;

use App\Dto\ArticleDto;

class ArticleExporter
{
    public function asText(ArticleDto $article): string
    {
        return $article->title . "\n\n" . $article->body;
    }
}
```

You can call `$exporter->asText($article)` with a saved draft or an unsaved
preview. The service needs no access to the request or the database.
