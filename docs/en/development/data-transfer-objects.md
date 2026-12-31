---
title: "Data Transfer Objects (DTOs)"
description: "Learn when to use a DTO or an entity in CakePHP. Build an article preview that works with saved drafts and unsaved form data."
---

# Data Transfer Objects (DTOs)

The **Data Transfer Object** (DTO) pattern is common in software development.
It groups related values into a single object that you can pass between
parts of an application.

In PHP, a DTO can be a plain class with a few typed properties. CakePHP
builds on this pattern by letting you populate DTOs directly from request
data and database query results.

Consider an article editor. A writer changes the title of a draft from
*Baking bread* to *Baking sourdough* and clicks **Preview**. The preview
should show the new title. Opening the saved draft in another tab should
still show the old one.

Both pages can use the same template, **templates/Articles/preview.php**.

```php
<h1><?= h($article->title) ?></h1>
<p><?= h($article->body) ?></p>
```

The template needs two strings, `title` and `body`. We'll use the same
`ArticleDto` to supply both, whether the text comes from
[a saved draft](#projecting-query-results) or [a form](#mapping-request-data).

## When to Use a DTO

If you already have an [Article entity](../orm/entities) for the edit form,
you can pass it straight to the template. An entity can hold unsaved changes
as well as the values you read from the database. If you only need a few
form values inside one action, an array is often enough.

A DTO helps when several parts of your application need to agree on which
fields to supply. A query might return an article without its body. A form might
send extra fields such as `published`. By giving `ArticleDto` a constructor
that takes exactly two strings, we make the preview's requirements explicit
in one place.

DTOs are independent of the model layer. A writer can preview a few lines
of text without the controller loading a table. When the writer clicks
**Save**, we can [use an entity](#validating-and-saving-the-article) to
track changes and show validation errors.

## Creating Your First DTO

Start with the fields the template reads. Create **src/Dto/ArticleDto.php**.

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

We keep our DTOs in **src/Dto/** and use `readonly` because the preview
only reads the text. Both choices are optional.

### Required and Optional Fields

This preview always expects a string for each field. If your template needs
to distinguish a missing body from an empty one, you could declare
`public ?string $body = null` instead.

## Projecting Query Results

For the saved draft, you could fetch an entity with `$this->Articles->get($id)`.
Here we only need the two fields in `ArticleDto`. Since CakePHP 5.3, you can
ask the ORM to build that object directly with `projectAs()`.

```php
// src/Controller/ArticlesController.php
use App\Dto\ArticleDto;
use Cake\Http\Response;

public function draft(int $id): Response
{
    $article = $this->Articles->find()
        ->select(['title', 'body'])
        ->where(['id' => $id])
        ->projectAs(ArticleDto::class)
        ->firstOrFail();

    $this->set('article', $article);

    return $this->render('preview');
}
```

The query uses `id` to find the article. Only `title` and `body` go into the
DTO. For our saved draft, you could build the same object by hand.

```php
$article = new ArticleDto(
    title: 'Baking bread',
    body: 'Mix the flour and water.',
);
```

Try removing `body` from `select()`. The same query could still return
an `Article` entity with just a title. With `ArticleDto`, PHP reports a
missing constructor argument before the template runs.

CakePHP matches columns to constructor parameters by name. For a missing
column it uses the parameter's default value, or `null` if the parameter
allows it. See [Projecting Results Into DTOs](../orm/query-builder#dto-projection)
for more on how the ORM builds each result.

## Mapping Request Data

The writer has changed the title to *Baking sourdough*. Reading the article
from the database again would give us the old title. Instead, the editor
posts these fields to the `preview` action.

```text
title = Baking sourdough
body  = Mix the flour and water.
```

Since CakePHP 5.4, you can use `#[RequestToDto]` to receive the submitted
values as an `ArticleDto`. Add this action to `ArticlesController`, keeping
the `ArticleDto` import from above.

```php
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;

public function preview(
    #[RequestToDto(source: RequestToDtoSource::Body)] ArticleDto $article,
): void {
    $this->request->allowMethod('post');
    $this->set('article', $article);
}
```

The attribute needs one more piece. Before calling `preview()`, CakePHP
passes the request body to a public static **factory method** on
`ArticleDto`. Add this method to choose which fields to keep and how to
handle incomplete drafts.

```php
// In src/Dto/ArticleDto.php
public static function createFromArray(array $data): self
{
    $title = $data['title'] ?? '';
    $body = $data['body'] ?? '';

    return new self(
        title: is_string($title) ? trim($title) : '',
        body: is_string($body) ? trim($body) : '',
    );
}
```

Submit the form and the heading reads *Baking sourdough*. Open the saved
draft and it still reads *Baking bread*. Both actions render the same
template, and previewing an edit leaves the database untouched.

We chose `Body` so that query parameters can't supply the article fields.
For the default behavior and other sources, see
[Request to DTO Mapping](dependency-injection#request-to-dto-mapping).

### How CakePHP Creates DTOs

Adding `createFromArray()` also changes the original query. The ORM now
calls the same factory as the controller, so both previews trim whitespace
and use an empty string for missing or non-string values.

| Source | How CakePHP creates the DTO |
| --- | --- |
| `projectAs()` (5.3+) | Uses the factory if present, otherwise the constructor |
| `#[RequestToDto]` (5.4+) | Requires the factory |

> [!NOTE]
> CakePHP finds `createFromArray()` by name. No CakePHP interface or base
> class is required. This also works with third-party DTOs that follow the
> same convention.

If you want a missing `body` to be an error in a query but allow it in a
form, you can [use separate DTOs](#when-to-use-multiple-dtos).
For more examples, see
[DTO Creation Methods](../orm/query-builder#dto-creation-methods).

## Validating and Saving the Article

A blank title is fine for a preview. For a new article, we want to show
the writer an error if either field is blank. Mapping the request to an
`ArticleDto` doesn't run the table's validation rules. That happens when
we pass the values to `patchEntity()`.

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

The `add()` action can take the same input as `preview()`. It uses the
imports already in `ArticlesController`.

```php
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

Make sure `title` and `body` allow [mass assignment](../orm/entities#mass-assignment).
Try submitting a title containing only spaces. The factory trims it to an
empty string. The table validator records the
[validation error](../orm/validation#validating-request-data) on `$article`,
so the form can display `Enter a title.` Fill in both fields and a successful
[save](../orm/saving-data#saving-entities) redirects you to the article list.

## Using DTOs in JSON Responses

The editor also offers a JSON feed. It should include just the title and
body of each article, even if you later add an internal `editor_notes` field
to the table. Reuse `ArticleDto` to choose the fields in each item and let
`JsonView` serialize the list.

```php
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

The preview and the feed both use the same two fields. A sidebar linking
to articles needs the ID for each link and the title for its label. Adding
a public `id` property to `ArticleDto` would also put it in the JSON feed.

This is a good reason to introduce a second DTO. Give the sidebar its own
class in **src/Dto/ArticleSummaryDto.php**.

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

To show the author's name beside each link, extend the summary. Start
with **src/Dto/AuthorDto.php**.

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
    echo h($summary->author?->name ?? 'Unknown author');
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

You can try the exporter without setting up a request or a database.

```php
use App\Dto\ArticleDto;
use App\Service\ArticleExporter;

$article = new ArticleDto('Baking sourdough', 'Mix the flour and water.');
$exporter = new ArticleExporter();
echo $exporter->asText($article);
```
