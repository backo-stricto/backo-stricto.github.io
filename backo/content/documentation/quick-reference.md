+++
title = "Quick references"
description = "Developer cheat sheet."
weight = 2


+++

## Main objects


{% <devlab.diagram id="main" label="Main objects" description="The global structure."> %}
classDiagram
    direction LR
    Backoffice "0" --> "1+" Collection
    Collection "1" -- "1" Item
    Collection "1" -- "1" DBHandler
    Collection "0" --> "0+" Selection
    Collection "0" --> "0+" Action
    class DBHandler{
        get_by_id()
        select()
        save()
        create()
    }
    class Item{
        +String/Int/Dict/List...
        create()
        delete()
        load()
        save()
    }
    class Collection{
        name
        Item
        DBHandler
        register_selection()
        register_action()
        select()
        select_one()
    }
    class Action{
        name
        +String/Int/Dict/List...
        go()
    }
    class Backoffice{
        name
        register_collection()
        build_route()
    }
    class Selection{
        name
        +fields
        +filter
    }
    class current_user{
        _id
        login
        ...
        has_role()
    }
{% </devlab.diagram> %}

## Items and field options

`Item` is Backo's persistent Stricto-based record schema. A collection supplies its storage context. `_id` is added automatically.

```python
from backo import Item, String, Int, Float, Bool, List, Dict

product = Item({
    'name': String(require=True, transform=lambda value: value.strip()),
    'price': Float(min=0),
    'stock': Int(default=0, min=0),
    'available': Bool(set=lambda o: o.stock > 0),
    'tags': List(String(), default=[], uniq=True),
    'details': Dict({'sku': String(pattern=r'^[A-Z0-9]+$')}),
})
```

### Types

| Type | Definition |
|---|---|
| `Bool()` | Boolean |
| `Int()` | Integer |
| `Float()` | Floating-point number |
| `String()` | Text |
| `Bytes()` | Binary data |
| `Datetime()` | Date and time |
| `Dict({...})` | Structured mapping |
| `List(String())` | Homogeneous sequence |
| `Tuple((Int(), String()))` | Fixed tuple schema |
| `In([Int(), String()])` | Alternative types (Stricto) |
| `Extend(type_for_extend)` | Custom type base |
| `Ipaddress()` | Stricto extension type |
| `Ref`, `RefsList` | Backo relationships |
| `File`, `BlobFile` | Backo file fields |

### Common field options

| Keyword | Default | Meaning |
|---|---|---|
| `required` / `require` | False | Non-null requirement |
| `description` | None | Schema annotation |
| `default` | None | Literal or factory |
| `enum` / `union` / `in` | None | Allowed values or predicate |
| `transform` | None | Normalize incoming data |
| `constraint` | None | One validation rule |
| `constraints` | None | Multiple validation rules |
| `set` | None | Computed read-only value |
| `exists` | True | Conditional field presence |
| `can_read` | True | Read permission |
| `can_modify` | True | Write permission |
| `on` | None | Event subscriptions |
| `onchange` / `onChange` | None | Change callback |
| `views` / `view` | [] | Projection membership |
| `meta_data_handler` | `StandardMetaDataHandler()` (as documented) | Item metadata policy, not an ordinary scalar option |

Documentation uses conflicting spelling for some options; examples predominantly use `require` and `views`. `in` is a Python reserved word: use `enum` or `union` rather than `in=`.

### Type-specific options

| Type | Options | Default | Effect |
|---|---|---|---|
| Int | `min`, `minimum`, `max`, `maximum` | None | Numeric bounds |
| Float | `min`, `max` | None | Numeric bounds |
| String | `pattern`, `regexp` | None | Regex rule |
| String | `patterns` | None | Multiple regex rules |
| List | `min`, `minimum`, `max`, `maximum` | None | Element count bounds |
| List | `uniq` | None | Disallow duplicates when true |
| Ref / RefsList | `coll`, `field` | None | Relationship target and inverse |
| RefsList | `ods`, `ofs` | See chapter 5 | Deletion/filling policies |
| File / BlobFile | `mime_types`, `max_size` | None | MIME and size limits |
| File | `work_connector`, `storage_connector` | None | Storage configuration |

No additional field options are explicitly listed in the consulted guides for Bool, Bytes, Datetime, Dict, Tuple or In. This is coverage of documented options, not an audit of every accepted runtime keyword.

### Transformation, normalisation, conditionnal and computed fields

```python
def normalize(o, value, old_value):
    return value.strip().upper()

def valid_quantity(o, value, old_value):
    return value >= 0

model = Item({
    'code': String(transform=normalize),
    'quantity': Int(default=0, constraint=valid_quantity),
    'double': Int(set=(lambda o: o.quantity * 2, '$.quantity')),
    'comment': String(exists=lambda o: o.quantity > 0),
})
```

Callback arguments may be selected by name; the guides show root-object, value and previous-value parameters. Computation can watch a path or a list of paths. Avoid database queries from computed callbacks to prevent recursion. Backo normally recomputes calculated fields on load; `views=['save']` is documented for persistence (the guide also uses singular `view`).

### Events

```python
def audit(event_name, root, me, **kwargs):
    print(event_name)

model = Item({'name': String()}, on=[('saved', audit)])
```

| Operation | Event(s) |
|---|---|
| `load()` | `loaded` |
| `save()` | `before_save`, `saved` |
| `delete()` | `before_delete` |
| `create()` | `created` |
| Field change | `change` |

Stricto also supports custom `trigg('event')` and subscriptions such as `('change', audit, '$.name')`.

### Views, metadata and object methods

`views=['summary']` explicitly includes a field; `views=['!summary']` excludes it. `get_view('summary')` includes unmarked fields; `get_view('+summary')` selects explicitly included ones.

Metadata alternatives described by Backo: empty metadata; `TimeMetaDataHandler` (`_meta.ctime`, `_meta.mtime`); `TimeUserMetaDataHandler` (also `_meta.created_by` and `_meta.modified_by`, containing `_id` and `login`). Metadata is server-managed.

Useful Stricto methods: `set(data)`, `get_value()`, `get_encoded()`, `select(path)`, `multi_select(paths)`, `patch('replace', path, value)`, `get_view(name)`, `copy()`, `check(value)`. Backo lifecycle methods include `load()`, `create()`, `save()`, `delete()`.

Sources: [Backo Item](https://backo.readthedocs.io/en/latest/Item.html), [Stricto types and functions](https://stricto.readthedocs.io/en/latest/readme.html#types), [Stricto API](https://stricto.readthedocs.io/en/latest/api_reference.html).



## Ref and RefsList

```python
from backo import Item, String, Ref, RefsList

book_model = Item({
    'title': String(),
    'author': Ref(coll='authors', field='$.books'),
})
author_model = Item({
    'name': String(),
    'books': RefsList(coll='books', field='$.author'),
})
```

| Pair | Cardinality |
|---|---|
| `Ref` / `Ref` | One-to-one, optionally absent |
| `Ref` / `RefsList` | One-to-many |
| `RefsList` / `RefsList` | Many-to-many |

| Option | Applies to | Default / purpose |
|---|---|---|
| `coll` | Both | Target collection name |
| `field` | Both | Reverse relationship selector; `None` by default |
| `require=True` | Both | Required relationship, subject to field validation |
| `ofs` | RefsList | `FillStrategy.FILL` |
| `ods` | RefsList | `DeleteStrategy.MUST_BE_EMPTY` |

`Ref` stores a target identifier as a string. `RefsList` exposes a list of identifiers when filled. The guide also documents String field options for references.

| Strategy | Effect |
|---|---|
| `FillStrategy.FILL` | Populate reference IDs |
| `FillStrategy.NOT_FILL` | Retain reference without filling IDs |
| `DeleteStrategy.MUST_BE_EMPTY` | Refuse deletion while linked records remain |
| `DeleteStrategy.DELETE_REFERENCED_ITEMS` | Cascade deletion |
| `DeleteStrategy.UNLINK_REFERENCED_ITEMS` | Preserve related records, remove links |

Always review cascade behavior before enabling it.

Source: [References and cardinalities](https://backo.readthedocs.io/en/latest/Cardinalities.html).

## SFilter

```python
from stricto import SFilter, Operator

f = SFilter('$.price', Operator.LTE, 50)
f.check(item)
books.select(f)
books.select_one(f)
```

| Operator | Example arguments to `SFilter` |
|---|---|
| `EQ` | `'$.status', Operator.EQ, 'active'` |
| `NE` | `'$.status', Operator.NE, 'closed'` |
| `LT` | `'$.price', Operator.LT, 50` |
| `LTE` | `'$.price', Operator.LTE, 50` |
| `GT` | `'$.price', Operator.GT, 10` |
| `GTE` | `'$.price', Operator.GTE, 10` |
| `REG` | `'$.name', Operator.REG, r'^A'` |
| `AND` | `None, Operator.AND, [f1, f2]` |
| `OR` | `None, Operator.OR, [f1, f2]` |
| `NOT` | `None, Operator.NOT, f1` |
| `CONTAINS` | `'$.tags', Operator.CONTAINS, SFilter('@', Operator.EQ, 'new')` |

```python
available = SFilter(None, Operator.AND, [
    SFilter('$.stock', Operator.GT, 0),
    SFilter('$.authors', Operator.CONTAINS,
            SFilter('@.country', Operator.EQ, 'FR')),
])
combined = f.merge_and(available)
either = f.merge_or(available)
```

Selectors: `$` = root; `@` = current element inside a nested filter; `$.address.city` = nested field; `$.tags[0]` = index; `$.tags[0:2]` = slice. Stricto also exposes `select()` and `multi_select()` on structured objects. `reduce()` is listed in the API, but its documented signature and parameter description disagree.

Source: [Stricto matching](https://stricto.readthedocs.io/en/latest/readme.html#matching), [filter API](https://stricto.readthedocs.io/en/latest/api_reference.html#filtering).



## Files

| Type | Storage |
|---|---|
| `BlobFile` | Inline bytes, suitable for small payloads |
| `File` | External storage through FileConnector |

```python
from backo import BlobFile, Item, String, RefsList


an_author = Item({
    'name' : String( require=True ),
    'surname' : String(),
    'pict' : BlobFile( require=True , mime_types=[ 'image/jpeg', 'image/png' ])
    'books' : RefsList( coll='books', field="$.author" )
})
an_author.pict.set_content(b'....')
an_author.pict.filename = 'example.png'
content = attachment.get_content()
```

Properties: `filename`, `content_type`, `size`, `file_id`. Content methods: `set`, `set_content`, `get_content`.

| Option | Purpose |
|---|---|
| `mime_types` | Accepted MIME types |
| `max_size` | Maximum file size |
| `work_connector` | Working storage |
| `storage_connector` | Optional permanent storage |

The guide's File example uses the alternative spelling `work=FileSystemConnector(path='/data/files')`; confirm constructor/import details for your installed release.

```bash
# creating an author with a pict
curl -X POST 'http://localhost/myApp/authors/' -d '{"surname":"John","name":"Rambo", "pict" : "base64:Sm9obiBwaWN0"}'


# creating an author with a pict in multipart
curl -X POST -F _json='{"surname":"John","name":"Rambo"}' -F pict=@rambo.png http://localhost/myApp/authors/

# Modifying the author picture
curl -X PUT -F pict=@rambo1.png http://localhost/myApp/authors/id_of_rambo

# Modifying the author picture and name
curl -X PUT  -F _json='{ "name":"Rimbaud" }' -F pict=@rimbaud.png http://localhost/myApp/authors/id_of_rambo
```

JSON requests also accept text or `base64:`-prefixed binary data. The documented retrieval pattern is `GET /<app>/<collection>/<id>/<path>`. Verify actual prefixes against generated routes.

Source: [Files](https://backo.readthedocs.io/en/latest/File.html).



## current_user

Backo delegates authentication to the application. Populate the current_user context only after verifying credentials or a token and loading trustworthy roles.

```python
from backo import current_user

current_user.set({
    '_id': 'user-42',
    'login': 'alice',
    'roles': ['STAFF'],
})
assert current_user.has_role('STAFF')

def staff_only(right_name, o):
    return current_user.has_role('STAFF')
```

| Scope | Permission options |
|---|---|
| Collection | `can_create`, `can_read`, `can_modify`, `can_delete` |
| Item/field | `can_read`, `can_modify` |
| Action | `can_execute` |
| Selection | `can_read` |

Register authentication middleware when building routes: `app.build_routes(flask, '', auth_decorator)`. Ensure each request has its own authenticated context, and do not accept client-supplied roles.

The documented extension mechanism uses `CurrentUser`, `CurrentUserWrapper`, `add_model()` and `current_user.reset(custom_user)`. `reset()` is described as replacing the user object type, not simply logging out. The extension example in the guide contains indentation and constructor inconsistencies; verify the subclass signature in the installed version.

Source: [Authentication and rights](https://backo.readthedocs.io/en/latest/Authentication.html).

## Selection

A reusable, server-defined query registered against a collection.

```python
from backo import Selection, current_user
from stricto import SFilter, Operator

selection = Selection(
    ['$.title', '$.price'],
    filter=SFilter('$.stock', Operator.GT, 0),
    sort=['-$.price', '$.title'],
    can_read=lambda right_name, o: current_user.has_role('STAFF'),
)
books.register_selection('available', selection)
```

| Argument | Purpose |
|---|---|
| First positional argument | Projection paths; `None` for complete items |
| `filter` | Fixed `SFilter` or callable returning one |
| `sort` | Ordered paths; prefix `-` for descending |
| `can_read` | Authorization callback |

```python
def affordable():
    return SFilter('$.price', Operator.LTE, 100)
books.register_selection('affordable', Selection(['$.title'], filter=affordable))
```

Projected rows automatically start with `_id`. Example HTTP request: `GET /<app>/coll/books/_selections/available?title.$reg=Python`. The documented response envelope includes `result`, `_skip`, `_page`.

Source: [Selection](https://backo.readthedocs.io/en/latest/Selection.html).

## Action

Use actions for domain operations instead of exposing a sequence of CRUD requests.

```python
from backo import Action, Int, current_user

def restock(action, book, **kwargs):
    book.stock += action.quantity
    book.save(**kwargs)

books.register_action('restock', Action(
    {'quantity': Int(require=True, min=1)},
    restock,
    can_execute=lambda right_name, o: current_user.has_role('STAFF'),
    exists=lambda right_name, o: o.stock is not None,
))
```

| Argument | Purpose |
|---|---|
| Parameter schema | Validated inputs, expressed with Stricto fields |
| Handler | Receives action values, target item and keyword context |
| `can_execute` | Authorization |
| `exists` | Applicability to the target item |

An action may update multiple collections. Do not assume automatic atomicity across external systems; handle side effects and failures deliberately. The guide also uses `can_see` in its rights table, while its constructor example uses `exists`.

Source: [Action](https://backo.readthedocs.io/en/latest/Action.html).

## Migrations

Validate existing documents against a changed model, optionally transforming raw dictionaries before validation.

```python
from backo import MigrationStrategy

def add_stock(data: dict) -> dict:
    data.setdefault('stock', 0)
    return data

app.migrate('books')  # validation only
app.migrate('books', add_stock, _id='book-1')
app.migrate('books', add_stock, _ids=['book-1', 'book-2'])
report = app.migrate('books', add_stock)
# After reviewing the report and backing up:
app.migrate('books', add_stock, strategy=MigrationStrategy.EXECUTE)
```

| Strategy | Behavior |
|---|---|
| `DRY_RUN` (default) | Inspect differences without writing |
| `EXECUTE` | Persist modified records |
| `FORCE` | Rewrite even without detected changes |

`dry_run=False` is also documented. Report paths: `report.nochanges._ids`, `report.changes._ids`, `report.changes.total`, `report.changes.diff` (DeepDiff format), `report.total` (described as unchanged count in the guide; verify before relying on it).

Prefer repeatable migration functions, test on a subset and keep a backup.

Source: [Migration](https://backo.readthedocs.io/en/latest/Migration.html).

## DBHandlers

Each collection has a storage adapter.

```python
from backo import Collection, Item, String
from backo.db import DBMongoConnector

books = Collection('books', Item({'title': String()}),
                   DBMongoConnector('mongodb://localhost:27017/library', 'books'))
```

| Connector | Constructor example / purpose | Filtering |
|---|---|---|
| `DBYmlConnector` | `DBYmlConnector('/tmp/books.yml')` | Backo |
| `DBYmlDirConnector` | `DBYmlDirConnector('/tmp/books')` | Backo |
| `DBMongoConnector` | `DBMongoConnector(uri, 'books')` | Database |
| `DBSqlite3Connector` | `DBSqlite3Connector('/tmp/books.db')` | Database |
| `DBPostgresConnector` | `DBPostgresConnector(postgres_uri)` | SQL connector; guide contains a SQLite wording error |
| `DBRestFullConnector` | Adapt subclass to remote API | Implementation-specific |
| `DBValkeyConnector` | `DBValkeyConnector('books', 'redis://localhost:6379/0')` | Backo |
| `DBExtenderConnector` | `DBExtenderConnector(origin, local, ['$.notes'])` | Combined sources |

YAML options: `db_path=['library', 'books']` for nested storage; `by_id=False` for array storage. Directory adapter supports overriding `generate_id`.

SQL schema check (after attaching connector to collection):

```python
valid, message = connector.check_structure()
# Review SQL and back up first:
# connector.check_structure(True)
```

For custom handlers implement `create`, `save`, `delete`, `get_by_id`, `select` and other required base methods. IDs are strings, payloads are dictionaries. Creation takes an object without `_id` and returns the generated identifier. Missing records in get/save/delete raise `NotFoundError`; other database failures use `DBError`. `key_path` identifies model paths, `db_path` storage paths (both lists of strings).

Source: [Database handler](https://backo.readthedocs.io/en/latest/Database.html).

### Transformers

Database transformers adapt storage structure rather than individual assignment values.

```python
from backo.db import DBSqlite3Connector, RenameTransformer, IgnoreTransformer

connector = DBSqlite3Connector('/tmp/legacy.db')
connector.register_transformer(RenameTransformer(['age'], ['years']))
connector.register_transformer(IgnoreTransformer(['salary', 'bonus']))
```

| Class | Purpose |
|---|---|
| `RenameTransformer` | Map model path to database path and back |
| `IgnoreTransformer` | Omit a storage field from the model representation |
| `Transformer` | Base for custom mappings |

The rename mapping also affects filter paths where supported: model `$.age` becomes database `years`. Test round trips, filtering and preservation of ignored fields against the connector. Custom transformer method signatures are not supplied in the guide reviewed here.

Do not confuse database transformers with field-level `transform=` or a migration function.

Source: [Database transformers](https://backo.readthedocs.io/en/latest/Database.html).



## Logging

```python
from backo import log_system, LogLevel

log_system.setLevel(LogLevel.INFO)
log_system.add_handler(log_system.set_streamhandler())
log = log_system.get_or_create_logger('inventory')
log.setLevel(LogLevel.DEBUG)
log.debug('Stock updated')
# Optional persistent output:
# log.add_handler(log_system.set_filehandler('/var/log/inventory.log'))
log_system.infos()
```

Built-in categories: `backoffice`, `Item`, `ref`, `transaction`, `yml`, `mongo`, `select`, `migration`. `stack()` can be interpolated into a debugging message to show call context; the guide does not establish its import path in the displayed snippet.

Avoid logging passwords, tokens or confidential file content.

Source: [Logs and debug](https://backo.readthedocs.io/en/latest/Log.html).

