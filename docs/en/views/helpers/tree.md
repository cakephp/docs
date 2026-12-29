---
title: "Tree"
description: "Render hierarchical data as nested HTML lists and markup in CakePHP views with TreeHelper, using TreeBehavior MPTT rows, threaded results, or flat results with level fields."
---

# Tree

`class` Cake\\View\\Helper\\**TreeHelper**(View $view, array $config = [])

TreeHelper generates a nested HTML representation of hierarchical data. It can
consume:

- Flat [MPTT](../../orm/behaviors/tree) rows with `lft` and `rght` fields.
- Threaded query results from `find('threaded')`, or arrays containing
  `children` keys.
- Flat rows that carry a `level` field describing their depth.

::: info Added in version 6.0.0
:::

## Generating a Tree

Pass the data to `generate()`. The helper deduces the structure from the rows
and returns an HTML string:

```php
// In a controller action
$categories = $this->fetchTable('Categories')->find('threaded')->toArray();
$this->set(compact('categories'));
```

In the template:

```php
<?= $this->Tree->generate($categories) ?>
```

The resulting markup is like:

```html
<ul>
    <li>One
    <ul>
        <li>One-SubA</li>
    </ul>
    </li>
    <li>Two</li>
</ul>
```

By default, the helper renders nested `<ul>` and `<li>` tags. It also outputs
indentation and line breaks when debug mode is enabled. Disable indentation for
compact output in production:

```php
<?= $this->Tree->generate($categories, ['indent' => false]) ?>
```

### Flat MPTT Rows

Results from the `TreeBehavior` can be rendered directly from a flat result set
ordered by the left field:

```php
$categories = $this->fetchTable('Categories')
    ->find('all', order: ['lft' => 'ASC'])
    ->toArray();

echo $this->Tree->generate($categories);
```

The helper reads the `lft` and `rght` fields by default. Use the `left` and
`right` options if your columns are named differently.

### Flat Rows with a Level Field

If your flat data has a field describing the depth of each row (for example,
the `level` field maintained by `TreeBehavior`), configure it with `level`:

```php
echo $this->Tree->generate($rows, ['level' => 'level']);
```

The depth is calculated relative to the first row. This makes it possible to
render a partial result set, such as the descendants of a single node, without
losing the nesting.

## Node Content

By default, the field named by the `alias` option (defaults to `name`) is used
as the content of each item. Other values are supported as well:

- `BackedEnum` values use their `value`.
- `UnitEnum` values use their `name`.
- Enums implementing `EnumLabelInterface` use their `label()` method.
- `Closure` values are invoked and their return value is used.
- Other values are cast to a string.

Plain node content is HTML escaped with `h()`. Callback and element output is
used as-is, so escape any user data yourself.

### Callbacks

Use the `callback` option to build custom item content. It receives an array of
node data:

```php
echo $this->Tree->generate($categories, [
    'callback' => function (array $node) {
        return $this->Html->link(
            $node['data']->name,
            ['action' => 'view', $node['data']->id],
        );
    },
]);
```

The array passed to the callback contains:

- `data` — the current row or entity.
- `parent` — the parent row, or `null` for top-level nodes.
- `depth` — the depth of the node, starting at `0`.
- `hasChildren` — whether the node has children within the configured depth.
- `numberOfDirectChildren` — the number of direct children for threaded data.
- `numberOfTotalChildren` — the total number of descendants for MPTT data.
- `firstChild` — whether the node is the first of its siblings.
- `lastChild` — whether the node is the last of its siblings.
- `hasVisibleChildren` — whether the node has nested rows that will be rendered.
- `activePathElement` — whether the node is on the `autoPath`, or the class to use.
- `isSibling` — whether the node is a top-level sibling not on the active path.

Returning `null`, `false`, or an empty string from the callback skips the node
and its descendants while keeping the markup balanced.

### Elements

Set `element` to the name of a view element to render node content. The element
receives the same data as the callback, available as individual view variables
(`$data`, `$parent`, `$depth`, `$hasChildren`, and so on):

```php
echo $this->Tree->generate($categories, [
    'element' => 'category_node',
]);
```

## Configuration

`generate($data, $config)` accepts the following options. Options are merged
with the helper configuration, so defaults can also be configured when the
helper is loaded.

| Option | Default | Description |
|--------|---------|-------------|
| `alias` | `'name'` | Field used as item content when no `callback` or `element` is set. |
| `type` | `'ul'` | Tag used for each list. Set to `false` to omit list tags. |
| `itemType` | `'li'` | Tag used for each item. Set to `false` to omit item tags. |
| `id` | `false` | `id` attribute for the outermost list. |
| `class` | `false` | `class` attribute for the outermost list. |
| `element` | `false` | View element used to render each item. |
| `callback` | `false` | Callback used to render each item. |
| `left` | `'lft'` | Name of the left field for MPTT data. |
| `right` | `'rght'` | Name of the right field for MPTT data. |
| `level` | `null` | Field holding the depth of flat rows. |
| `maxDepth` | `999` | Maximum depth to render. |
| `indent` | `null` | Whether to indent output. Defaults to `Configure::read('debug')`. |
| `indentWith` | `'    '` | String used for one level of indentation. |
| `autoPath` | `false` | Mark the path to a node as active. See [Active Path](#active-path). |
| `autoPathClass` | `'active'` | Class added to active path items. |
| `hideUnrelated` | `false` | Hide branches unrelated to `treePath`. See [Hiding Unrelated Branches](#hiding-unrelated-branches). |
| `treePath` | `[]` | Node keys from the root to the current node. |
| `nodeKey` | `'id'` | Field used to match nodes against `treePath`. |
| `splitCount` | `null` | Split sibling lists into this many parallel lists. |
| `splitDepth` | `false` | Restrict splitting to a specific depth. |

Options such as `depth`, `firstChild`, `totalNodes`, and `fullSettings` are used
internally during rendering.

### Limiting Depth

Use `maxDepth` to limit how many levels are rendered. Nodes at the limit are
rendered without their children:

```php
echo $this->Tree->generate($categories, ['maxDepth' => 1]);
```

## Active Path

Use `autoPath` to mark the ancestors of the current node. Pass the left and
right values of the current node, or the entity itself:

```php
// Using the lft and rght values.
echo $this->Tree->generate($categories, [
    'autoPath' => [$category->lft, $category->rght],
]);

// Or pass the entity directly.
echo $this->Tree->generate($categories, [
    'autoPath' => $category,
]);
```

Items on the path receive the `active` class by default. Customize it with
`autoPathClass`:

```php
echo $this->Tree->generate($categories, [
    'autoPath' => $category,
    'autoPathClass' => 'current',
]);
```

`autoPath` requires rows with the configured `left` and `right` fields.

## Hiding Unrelated Branches

Set `hideUnrelated` together with `treePath` to hide branches that are not
related to the current path. `treePath` is a list of node keys from the root to
the current node:

```php
// Path to the current category, e.g. [2, 6]
$path = Hash::extract(
    $this->fetchTable('Categories')->find('path', for: $category->id)->toArray(),
    '{n}.id',
);

echo $this->Tree->generate($categories, [
    'hideUnrelated' => true,
    'treePath' => $path,
]);
```

The path's ancestors and siblings stay visible, while unrelated branches are
skipped. Pass a number to always show that many levels:

```php
echo $this->Tree->generate($categories, [
    'hideUnrelated' => 1,
    'treePath' => $path,
]);
```

By default, nodes are matched on `id`. Use `nodeKey` when the tree uses another
identifier:

```php
echo $this->Tree->generate($categories, [
    'hideUnrelated' => true,
    'treePath' => [20],
    'nodeKey' => 'category_id',
]);
```

## Splitting Lists

For long sibling lists, `splitCount` splits each list of siblings into parallel
lists. Set `splitDepth` to only split at a specific depth:

```php
echo $this->Tree->generate($categories, [
    'splitCount' => 2,
    'splitDepth' => 1,
]);
```

The example above renders each list at depth `1` as two `<ul>` elements.

## Item and List Attributes

Call `addItemAttribute()` inside a callback to add attributes to the item
currently being rendered:

```php
echo $this->Tree->generate($categories, [
    'callback' => function (array $node) {
        if ($node['data']->featured) {
            $this->Tree->addItemAttribute('class', 'featured');
        }

        return h($node['data']->name);
    },
]);
```

Use `addTypeAttribute()` to add attributes to the next list. Pass `'previous'`
as the fourth argument to apply attributes to the enclosing list instead:

```php
echo $this->Tree->generate($categories, [
    'callback' => function (array $node) {
        if ($node['hasChildren']) {
            $this->Tree->addTypeAttribute('class', 'has-children', null, 'previous');
        }

        return h($node['data']->name);
    },
]);
```

Attribute values are HTML escaped. Pending attributes are discarded when a node
is skipped.
