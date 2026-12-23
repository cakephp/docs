---
title: "Data Transfer Objects (DTOs)"
description: "Use DTOs in CakePHP to map request data, pass typed input to a service, and return selected fields from ORM queries as JSON."
---

# Data Transfer Objects (DTOs)

A **Data Transfer Object** (DTO) is a PHP object that carries a specific set of
values from one part of your application to another. You choose the fields and
their types based on what the recipient needs.

Imagine a writer previewing an article. The preview template needs the title
and body. The writer might be opening a saved draft or submitting new text
from a form. Either way, the template can use the same `ArticleDto`.

**DTOs are independent of the model layer.** You can render a preview from
the submitted text without using an entity, a table or a database.

We'll build one `ArticleDto` and use it for both
[query results](#projecting-query-results) and
[request data](#mapping-request-data). Later, we'll see
[when to use multiple DTOs](#when-to-use-multiple-dtos).

## When to Use a DTO

| Choose | When you need to |
| --- | --- |
| An array | Work with a few values locally or handle varying keys |
| A DTO | Pass a known set of typed values to another class or a view |
| An [entity](../orm/entities) | Track changes, inspect errors or save a record |

If your action already passes form data straight to `newEntity()` and saves
the result, you can keep doing that. A DTO becomes useful when, for example,
a controller and a console command both need to tell a service what to create.
A type declaration on the service method shows both callers what to supply.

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
method, and the method returns a new DTO. The ORM supports both approaches.
Request mapping always uses the factory method.

| Source | Feature | `createFromArray()` |
| --- | --- | --- |
| Query result | `projectAs()` (5.3+) | Optional, used if defined |
| Request data | `#[RequestToDto]` (5.4+) | Required |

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
The earlier `projectAs()` query now calls this factory too, so both the
saved draft and the form submission get the same whitespace treatment.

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

### Passing a DTO to a Service

If you want to reuse article creation in a console command, put the save logic
in **src/Service/ArticleCreator.php**. The service accepts an `ArticleDto`,
builds an entity and returns a fresh `ArticleDto` with the saved values.

```php
namespace App\Service;

use App\Dto\ArticleDto;
use App\Model\Table\ArticlesTable;

class ArticleCreator
{
    public function __construct(private ArticlesTable $articles)
    {
    }

    public function create(ArticleDto $input): ArticleDto
    {
        $article = $this->articles->newEntity([
            'title' => $input->title,
            'body' => $input->body,
        ]);
        $this->articles->saveOrFail($article);

        return new ArticleDto($article->title, $article->body);
    }
}
```

`newEntity()` runs the [table validator](../orm/validation#validating-request-data)
and records errors on the entity.
Make sure `title` and `body` allow [mass assignment](../orm/entities#mass-assignment).
If the [save](../orm/saving-data#saving-entities) fails, `saveOrFail()` throws
a `PersistenceFailedException` that gives you access to the entity.

## Putting It Together in a JSON API

Here is the complete `add()` action in **src/Controller/ArticlesController.php**.
It uses [JsonView](../views/json-and-xml-views#using-data-views-with-the-serialize-key)
to return the saved title and body or the field errors.

```php
namespace App\Controller;

use App\Dto\ArticleDto;
use App\Service\ArticleCreator;
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;
use Cake\ORM\Exception\PersistenceFailedException;
use Cake\View\JsonView;

class ArticlesController extends AppController
{
    public function add(
        #[RequestToDto(source: RequestToDtoSource::Body)] ArticleDto $input,
    ): void {
        $this->request->allowMethod('post');
        $this->viewBuilder()->setClassName(JsonView::class);
        $creator = new ArticleCreator($this->Articles);

        try {
            $article = $creator->create($input);
        } catch (PersistenceFailedException $exception) {
            $errors = $exception->getEntity()->getErrors();
            if (!$errors) {
                throw $exception;
            }

            $this->setResponse($this->getResponse()->withStatus(422));
            $this->set('errors', $errors);
            $this->viewBuilder()->setOption('serialize', ['errors']);

            return;
        }

        $this->setResponse($this->getResponse()->withStatus(201));
        $this->set('article', $article);
        $this->viewBuilder()->setOption('serialize', ['article']);
    }
}
```

With [Body Parser Middleware](../controllers/middleware#body-parser-middleware)
enabled, send a POST request to the `add` action with
`Content-Type: application/json` and the following body.

```json
{
    "title": "Baking bread",
    "body": "Mix the flour and water."
}
```

On success, the response has status `201` and contains the public properties
of `ArticleDto`. The ID assigned by the database stays on the entity.

```json
{
    "article": {
        "title": "Baking bread",
        "body": "Mix the flour and water."
    }
}
```

Try submitting a title containing only spaces. The factory trims it, the
table validator rejects the empty title, and the action returns status `422`
with the message `Enter a title.` under `errors.title`.

To build a response directly from a query and include computed fields such
as a URL slug, see
[Using DTOs for API Responses](../orm/query-builder#using-dtos-for-api-responses).

## When to Use Multiple DTOs

One `ArticleDto` works for the saved draft and the form because both use
the same fields and mapping rules. CakePHP lets you choose how many DTOs
you need for a given entity.

Suppose you add a list of articles. Each link needs an ID and a title.
The list can skip fetching the body, and adding an ID to `ArticleDto`
would change the JSON response above. Give the list its own class in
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

In the list query, select only the fields the summary needs.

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

Suppose the article list should also display each author's name. You can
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
