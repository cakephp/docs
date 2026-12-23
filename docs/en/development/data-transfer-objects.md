---
title: "Data Transfer Objects (DTOs)"
description: "Use DTOs in CakePHP to map request data, pass typed input to a service, and return selected fields from ORM queries as JSON."
---

# Data Transfer Objects (DTOs)

A **Data Transfer Object** (DTO) is a PHP object that carries a specific set of
values from one part of your application to another. You choose the fields and
their types based on what the recipient needs.

**DTOs are independent of the model layer.** For example, a controller can
pass an `ArticlePreviewDto` containing Markdown text and a theme name to a
service that renders an HTML preview. This works without an entity, a table
or a database.

Now imagine an API for creating and listing articles. A writer submits a title and
body. A reader browsing the list only needs an ID and title. Although both
operations involve articles, they need different data.

| Task | Data | Object |
| --- | --- | --- |
| Accept a submission | Title and body | `CreateArticleDto` |
| Validate and save the record | Article fields and any errors | `Article` entity |
| Display a summary | ID and title | `ArticleDto` |

You can use either DTO independently. If you already have a working form and
only want to change the article list, start with
[projecting query results](#projecting-query-results). For a controller that
receives form or JSON data, see [mapping request data](#mapping-request-data).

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

Start with the summary a reader sees in the article list. Create the following
class in **src/Dto/ArticleDto.php**. We use **src/Dto/** to keep these classes
together. CakePHP requires no special directory, base class or interface.

```php
namespace App\Dto;

readonly class ArticleDto
{
    public function __construct(
        public int $id,
        public string $title,
    ) {
    }
}
```

You can create and read this object like any other PHP object.

```php
use App\Dto\ArticleDto;

$summary = new ArticleDto(id: 1, title: 'Baking bread');
echo $summary->title; // Baking bread
```

Using `readonly` is optional. Here it prevents callers from changing the ID or
title after construction.

## Projecting Query Results

Since CakePHP 5.3, `projectAs()` can build an `ArticleDto` for each row in a
query. In your `ArticlesController`, select the fields the constructor needs.

```php
use App\Dto\ArticleDto;

$articles = $this->Articles->find()
    ->select(['id', 'title'])
    ->projectAs(ArticleDto::class)
    ->all();

foreach ($articles as $summary) {
    echo $summary->title;
}
```

`select()` chooses the columns to fetch. `projectAs()` chooses the PHP class
for each result. CakePHP matches the selected field names to the constructor
parameters. If you leave out `title`, CakePHP cannot supply the required
`$title` argument.

For more ways to map rows and associated data, see
[Projecting Results Into DTOs](../orm/query-builder#dto-projection)
in the Query Builder chapter.

## How CakePHP Creates DTOs

In the article list above, each row already has the `id` and `title` that
`ArticleDto` expects, so CakePHP can call the constructor directly. When a
writer submits an article, you may want to trim the title and ignore extra
form fields before creating the DTO.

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

When a writer submits an article, we need the full body and the database
has yet to assign an ID. Give this input its own class with a public static
factory method in **src/Dto/CreateArticleDto.php**.

```php
namespace App\Dto;

use Cake\Http\Exception\BadRequestException;

readonly class CreateArticleDto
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
        if (!is_string($title) || !is_string($body)) {
            throw new BadRequestException('Title and body must be strings.');
        }

        return new self(trim($title), trim($body));
    }
}
```

You can try the mapping before connecting it to a controller.

```php
use App\Dto\CreateArticleDto;

$input = CreateArticleDto::createFromArray([
    'title' => '  Baking bread  ',
    'body' => 'Mix the flour and water.',
    'published' => true,
]);

echo $input->title; // Baking bread
```

The factory trims whitespace and only copies the two fields a writer can
submit. The extra `published` key is ignored.

Since CakePHP 5.4, adding `#[RequestToDto]` to a controller action parameter
tells CakePHP to call this factory **before the action runs**. For this
endpoint, choose `Body` explicitly so that query string parameters cannot
supply article fields.

```php
use App\Dto\CreateArticleDto;
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;

public function add(
    #[RequestToDto(source: RequestToDtoSource::Body)] CreateArticleDto $input,
): void {
    // $input->title and $input->body are available here.
}
```

You don't need to register the DTO as a service. See
[Request to DTO Mapping](dependency-injection#request-to-dto-mapping)
for details on the attribute and
[Configuring the Data Source](dependency-injection#configuring-the-data-source)
for query parameters and the default behavior.

## Validating and Saving the Article

Mapping data into a DTO doesn't run your table's validation rules. In this
example, the factory rejects an array supplied as a title with HTTP 400. A
missing or blank title becomes an empty string so that the form can receive
a field-specific error.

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
in **src/Service/ArticleCreator.php**. The service accepts the input DTO,
builds an entity and returns the same kind of summary we used for the list.

```php
namespace App\Service;

use App\Dto\ArticleDto;
use App\Dto\CreateArticleDto;
use App\Model\Table\ArticlesTable;

class ArticleCreator
{
    public function __construct(private ArticlesTable $articles)
    {
    }

    public function create(CreateArticleDto $input): ArticleDto
    {
        $article = $this->articles->newEntity([
            'title' => $input->title,
            'body' => $input->body,
        ]);
        $this->articles->saveOrFail($article);

        return new ArticleDto($article->id, $article->title);
    }
}
```

`newEntity()` runs the [table validator](../orm/validation#validating-request-data)
and records errors on the entity.
Make sure `title` and `body` allow [mass assignment](../orm/entities#mass-assignment).
If the [save](../orm/saving-data#saving-entities) fails, `saveOrFail()` throws
a `PersistenceFailedException` that gives you access to the entity.

## Putting It Together in a JSON API

Here is the complete action in **src/Controller/ArticlesController.php**.
It uses [JsonView](../views/json-and-xml-views#using-data-views-with-the-serialize-key)
to return the summary or the field errors.

```php
namespace App\Controller;

use App\Dto\CreateArticleDto;
use App\Service\ArticleCreator;
use Cake\Controller\Attribute\Enum\RequestToDtoSource;
use Cake\Controller\Attribute\RequestToDto;
use Cake\ORM\Exception\PersistenceFailedException;
use Cake\View\JsonView;

class ArticlesController extends AppController
{
    public function add(
        #[RequestToDto(source: RequestToDtoSource::Body)] CreateArticleDto $input,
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

If the article is saved with ID `1`, the response has status `201` and contains
only the public properties of `ArticleDto`.

```json
{
    "article": {
        "id": 1,
        "title": "Baking bread"
    }
}
```

Try submitting a title containing only spaces. The factory trims it, the
table validator rejects the empty title, and the action returns status `422`
with the message `Enter a title.` under `errors.title`.

To build a response directly from a query and include computed fields such
as a URL slug, see
[Using DTOs for API Responses](../orm/query-builder#using-dtos-for-api-responses).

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

Add an optional parameter to the end of the `ArticleDto` constructor.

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
$articles = $this->Articles->find()
    ->select([
        'Articles.id',
        'Articles.title',
        'Articles.author_id',
        'Authors.name',
    ])
    ->contain(['Authors'])
    ->projectAs(ArticleDto::class)
    ->all();

foreach ($articles as $summary) {
    echo $summary->author?->name ?? 'Unknown author';
}
```

Adding a public property also changes the JSON response above. If you need
to keep that response unchanged, put the extended constructor in a separate
`ArticleWithAuthorDto` and project the list into that class instead.

For collections such as an article's comments, see
[Nested Association DTOs](../orm/query-builder#nested-association-dtos)
for an example using `#[CollectionOf]`.
