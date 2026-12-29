# Queries (Python)

Every operation is built with `QueryBuilder` (model objects) or `RawQueryBuilder` (plain dicts),
converted with `.build()`, and executed. Pass builder arguments as keyword arguments.
The examples use `RawQueryBuilder`; `QueryBuilder` is identical except that it takes
`add_data` (a list of `CloneableFile` objects) instead of `raw_add_data` (a list of dicts).

Contents: [Common arguments](#common-arguments) · [add](#add) · [search / search_one / get_all](#search--search_one--get_all) ·
[Paging](#paging) · [update / update_one](#update--update_one) · [delete / delete_one](#delete--delete_one) ·
[count](#count) · [clear / clear_add](#clear--clear_add) · [add_csv / clear_add_csv](#add_csv--clear_add_csv) · [conform_to_template](#conform_to_template) ·
[rename_field](#rename_field) · [get_keys](#get_keys) · [patch / patch_one](#patch--patch_one) · [upsert](#upsert) · [search_text](#search_text) · [get_schema](#get_schema) · [copy_collection](#copy_collection) · [mask](#mask) · [remove_collection](#remove_collection) · [Transactions](#transactions) · [merge](#merge)

## Common arguments

| Argument | Meaning |
|---|---|
| `target` | Collection name. Only `add`, `addCsv`, `clearAdd` and `clearAddCsv` create a missing collection; other queries treat it as empty. |
| `query_node` | Condition (see `conditions_and_sort.md`). |
| `sort_obj` | `SingleSort` or `MultiSort`. |
| `return_data` | Return the added / changed / deleted items in `result`. Default `False`. |
| `must_affect_at_least_one` | Fail when 0 items are affected. Default `True`. |
| `serial_key` | Field that receives an auto-increment integer (0, 1, 2, ... per collection). The field must exist in every added item. |
| `reset_serial` | Reset the serial counter to 0 (clear / clear_add). For an empty collection, also set `must_affect_at_least_one` to `False`; otherwise the query fails and the counter is not reset. |
| `skip_duplicate_keys` | Do not add items that already exist (add / add_csv). See [add](#add). |
| `cause` | Audit metadata (see `metadata_and_server.md`). |

## add

```python
from delta_trace_db import *

db = DeltaTraceDatabase()
r = db.execute_query(RawQueryBuilder.add(
    target="users",
    raw_add_data=[
        {"id": -1, "name": "Alice", "age": 30, "address": {"city": "Tokyo"}},
        {"id": -1, "name": "Bob", "age": 25, "address": {"city": "Osaka"}},
        {"id": -1, "name": "Carol", "age": 35, "address": {"city": "Tokyo"}},
    ],
    serial_key="id",
    return_data=True,
).build())
print([e["id"] for e in r.result])  # [0, 1, 2]
```

`skip_duplicate_keys` (0.9.0 or later; also for `add_csv`) skips duplicates in one query, e.g. when a request is sent again
or a CSV is imported again. An item is skipped if the values of **all** these keys equal those of an existing item
or of an earlier item to add. Values are compared as with `auto_` (`True` and `1` differ, lists and dicts by contents).
- An item in which a key is missing or `None` is always added. Nested fields use `.`, e.g. `address.city`.
- With `add_csv`, an empty cell is `""`, not `None`, so empty cells are equal to each other. If the only key is `email`,
  just the first row without an email is added; add another key (e.g. `name`) to keep the others. CSV values are strings,
  so they never equal existing numbers (`"100"` and `100` differ).
- `update_count`, `result` and serial numbers cover only the items that were added. If all are skipped, the query fails
  unless `must_affect_at_least_one` is `False`.
- An empty list, or a list that contains the `serial_key`, makes the query fail.
- It is **not a unique constraint**: an `add` without it, or an `update`, can still create duplicates.
- It scans the collection once per query, so add many items in one query rather than one by one.
- With permissions, the user also needs `search` or `searchOne` on the collection. A server older than 0.9.0
  ignores the argument and adds the duplicates.

```python
s = db.execute_query(RawQueryBuilder.add(
    target="members",
    raw_add_data=[{"email": "a@example.com"}, {"email": "b@example.com"}, {"email": "a@example.com"}],
    skip_duplicate_keys=["email"],
).build())
print(s.update_count)  # 2
```

## search / search_one / get_all

- `search`: all matching items. Arguments: `query_node` (required), `sort_obj`, `offset`, `start_after`, `end_before`, `limit`.
- `search_one`: the first matching item only (stops early). Arguments: `query_node`.
- `get_all`: every item, no condition. Arguments: `sort_obj`, `offset`, `start_after`, `end_before`, `limit`.

`hit_count` is the number of matches before paging and `limit` are applied.

```python
s = db.execute_query(RawQueryBuilder.search(
    target="users",
    query_node=FieldEquals("address.city", "Tokyo"),
    sort_obj=SingleSort(field="age"),
).build())
print([e["name"] for e in s.result])  # ['Alice', 'Carol']

one = db.execute_query(RawQueryBuilder.search_one(target="users", query_node=FieldEquals("id", 1)).build())
print(one.result[0]["name"])  # Bob

all_items = db.execute_query(RawQueryBuilder.get_all(target="users").build())
print(len(all_items.result))  # 3
```

## Paging

Use one of these together with `limit`:

- `offset`: skip that many items. It has priority over the others.
- `start_after`: pass the last item of the previous page; returns the items after it.
  It compares whole items, so items must be distinguishable. Stable even if items are added meanwhile.
  If the passed item was updated or deleted, the position is determined by its `sort_obj` values (0.10.0 or later), and other
  items with the same values can be skipped. To sort by a field with duplicates, use `MultiSort` with an ID at the
  end. Without `sort_obj`, the query fails (`is_success` is false): read again from the first page.
- `end_before`: returns up to `limit` items before the given item. The same rules apply.

Builders also have `set_offset`, `set_start_after`, `set_end_before` and `set_limit` to change these before `build()`.

```python
page1 = db.execute_query(RawQueryBuilder.get_all(target="users", sort_obj=SingleSort(field="id"), limit=2).build())
page2 = db.execute_query(RawQueryBuilder.get_all(
    target="users", sort_obj=SingleSort(field="id"), start_after=page1.result[-1], limit=2).build())
print([e["id"] for e in page2.result])  # [2]
```

## update / update_one

`override_data` contains only the fields to change; other fields are kept.
`update` changes every match, `update_one` only the first.

```python
u = db.execute_query(RawQueryBuilder.update(
    target="users", query_node=FieldEquals("address.city", "Tokyo"), override_data={"tier": "gold"}).build())
print(u.update_count)  # 2
db.execute_query(RawQueryBuilder.update_one(
    target="users", query_node=FieldEquals("id", 1), override_data={"age": 26}).build())
```

## delete / delete_one

`delete` deletes every match, `delete_one` only the first.

```python
d = db.execute_query(RawQueryBuilder.delete(
    target="users", query_node=FieldLessThan("age", 30), return_data=True).build())
print([e["name"] for e in d.result])  # ['Bob']
```

## count

Returns the number of items in the collection in `hit_count` (and `db_length`).
It takes no condition; to count matching items use the `aggregate` query (`aggregate.md`).

```python
print(db.execute_query(RawQueryBuilder.count(target="users").build()).hit_count)  # 2
```

## clear / clear_add

`clear` empties the collection. `clear_add` empties it and adds new items in one step
(listeners are notified once). Both accept `reset_serial`.

```python
db.execute_query(RawQueryBuilder.clear_add(
    target="tags", raw_add_data=[{"id": -1, "label": "new"}], serial_key="id", reset_serial=True).build())
db.execute_query(RawQueryBuilder.clear(target="tags").build())
```

## add_csv / clear_add_csv

`add_csv` adds the rows of CSV text (like `add`), and `clear_add_csv` empties the collection first (like `clear_add`).
They accept `serial_key`, `return_data` and `must_affect_at_least_one` (and `reset_serial` for `clear_add_csv`, `skip_duplicate_keys` for `add_csv`).
The first record is the header, and each following row becomes an item of `{column name: cell text}`.
**All values are strings** — use `decimal_` (or another `v_type`) to compare, sort or aggregate them as numbers.
Quoted values (`"a, b"`, `""` for a quote, line breaks inside quotes), LF / CRLF / CR line ends, a leading BOM
and trailing empty lines are supported. An invalid CSV fails the query without changing anything
(no collection is created), and `error_message` shows the kind and line, e.g. `CsvFormatError(columnCount, line 3)`.
A column whose name contains a dot (e.g. `No.`) cannot be used in conditions or sorting, because the dot means nesting:
rename it with `rename_field` after the import.
`UtilCsv.to_items(text)` checks and converts a CSV with the same rules and raises `CsvFormatError`
(`kind`: `EnumCsvErrorKind.header` / `columnCount` / `format`, and `line`). Requires DeltaTraceDB 0.4.0 or later.

```python
imported = db.execute_query(QueryBuilder.add_csv(
    target="items",
    csv_text='id,name,price\n,"Pen, blue",1.20\n,Notebook,3.50\n',
    serial_key="id",
    return_data=True,
).build())
print(imported.result[0])  # {'id': 0, 'name': 'Pen, blue', 'price': '1.20'}

bad = db.execute_query(QueryBuilder.add_csv(target="items", csv_text="id,name\n1").build())
print(bad.error_message)  # CsvFormatError(columnCount, line 2)
```

`UtilCsv.from_items(items)` is the reverse: it converts items (e.g. the `result` of a `get_all` query) to CSV text
for SQL databases or spreadsheets. The columns are the top-level keys in the order they first appear;
`None` and missing keys are empty cells, bools are `true` / `false`, floats are written without exponent,
and nested dicts and lists are JSON in one cell. `NaN` and `Infinity` in them are written as
`{"$float":"NaN"}` etc. (0.10.1 or later; previously an error). Records end with CRLF, and no BOM is added.
It raises `ValueError` for a value that cannot be converted (e.g. a `datetime`).
Requires DeltaTraceDB 0.7.0 or later.

```python
csv = UtilCsv.from_items([
    {"id": 1, "user": {"name": "Ann"}, "score": 1e16},
    {"id": 2, "tags": ["a", "b"]},
])
print(csv.replace("\r\n", "|"))  # id,user,score,tags|1,"{""name"":""Ann""}",10000000000000000.0,|2,,,"[""a"",""b""]"|
```

## conform_to_template

Changes the shape of every item: fields missing from `template` are deleted, and fields only in
`template` are added with the template value. Existing values of kept fields are not changed.
`update_count` is the number of all items.
Back up the database first; this cannot be undone.

```python
db.execute_query(RawQueryBuilder.conform_to_template(
    target="users", template={"id": -1, "name": "", "age": 0, "email": ""}).build())
```

## rename_field

Renames a **top-level** field in all items (nested fields cannot be renamed). If any item lacks the field or already has
the new name, the query fails without changing anything.

```python
db.execute_query(RawQueryBuilder.rename_field(target="users", rename_before="email", rename_after="mail").build())
```

## get_keys

Returns the names of all fields used in the collection. Every item is scanned, so fields that only some items
have are found. Nested fields are joined with `.`; the inside of a list is not searched.
Keys that are data themselves (e.g. a map keyed by user name) are returned too.
Requires DeltaTraceDB 0.8.0 or later.

```python
db.execute_query(RawQueryBuilder.add(target="patients", raw_add_data=[
    {"name": "Ann", "disease": "A", "address": {"city": "Tokyo", "zip": "100"}},
    {"name": "Ben", "address": "Osaka 530"},
    {"name": "Cid"},
]).build())
keys = db.execute_query(RawQueryBuilder.get_keys(target="patients").build())
print(keys.result[0]["keys"])  # ['name', 'disease', 'address', 'address.city', 'address.zip']
```

## patch / patch_one

Changes only parts of items. `patch` changes every match, `patch_one` only the first. `updates` is a list of
`FieldUpdate(type, field, ...)`, applied in order; nested fields use `.`. Requires DeltaTraceDB 0.11.0 or later.

| `EnumFieldUpdateType` | Argument | Change |
|---|---|---|
| `set_` | `value` | writes the value |
| `remove_` | none | removes the field |
| `increment_` | `value` (a number) | adds to the number (missing = 0) |
| `append_` / `appendUnique_` | `values` (always a list) | adds to the end of the list / adds only new values |
| `removeValues_` | `values` (always a list) | removes all equal values from the list |

If a change cannot be applied to one of the items (e.g. `append_` to a number), the query fails and nothing is changed.
The `patch` / `patchOne` permission is needed; `update` is not enough, because fields can be removed.

```python
db.execute_query(RawQueryBuilder.add(target="tasks", raw_add_data=[
    {"id": 1, "title": "Undo button", "votes": 2, "tags": ["ui"], "place": {"city": "Tokyo", "floor": 1}},
    {"id": 2, "title": "Login page", "votes": 5},
]).build())
p = db.execute_query(RawQueryBuilder.patch(target="tasks", query_node=FieldEquals("id", 1), updates=[
    FieldUpdate(EnumFieldUpdateType.increment_, "votes", value=1),
    FieldUpdate(EnumFieldUpdateType.append_, "tags", values=["new"]),
    FieldUpdate(EnumFieldUpdateType.set_, "place.city", value="Osaka"),
    FieldUpdate(EnumFieldUpdateType.remove_, "place.floor"),
], return_data=True).build())
print(p.result[0])  # {'id': 1, 'title': 'Undo button', 'votes': 3, 'tags': ['ui', 'new'], 'place': {'city': 'Osaka'}}
```

## upsert

Overwrites the items whose values of all `match_keys` are equal, and adds the others. Fields that the given item does
not have are kept, but a dict in a field is replaced as a whole (use `patch` to change a part of it).
`hit_count` is the number of existing items that matched, `update_count` that of the written items.
Fails without changing anything if a match key is missing, `None` or `NaN`, or if two or more existing items have the same keys.
`serial_key` numbers only the added items. Needs the `upsert` permission. Requires DeltaTraceDB 0.11.0 or later.

```python
up = db.execute_query(RawQueryBuilder.upsert(
    target="tasks", raw_add_data=[{"id": 2, "votes": 6}, {"id": 3, "title": "Dark mode"}], match_keys=["id"]).build())
print(up.update_count, up.hit_count)  # 2 1
```

## search_text

Finds items by words and returns the closest first; `scores` of the result has a value of up to 1.0 for each item.
Case, full / half width and hiragana / katakana are not distinguished, and not all words have to be found.
Join words with the same meaning with `|`. Without `text_fields`, all strings in the items are used.
`query_node` limits the items, `sort_obj` orders items with the same score; `offset` and `limit` work,
`start_after` does not. It compares characters, not meanings. Requires DeltaTraceDB 0.11.0 or later.
From 0.11.3, the query fails if `text` is longer than 1000 characters.

```python
st = db.execute_query(RawQueryBuilder.search_text(
    target="tasks", text="cancel|undo BUTTON", text_fields=["title"], limit=10).build())
print([e["title"] for e in st.result])  # ['Undo button']
print(st.scores)  # [1.0]
```

## get_schema

Returns the structure of a collection (or of all collections if `target` is omitted or `"*"`): names, types, counts and up to 5
example values of the fields. `limit` is the number of items to **examine**, not to return.
With permissions, the examples (which can contain personal information) are left out unless the user also has `search` or
`searchOne`. Requires DeltaTraceDB 0.11.0 or later.

```python
schema = db.execute_query(RawQueryBuilder.get_schema(target="tasks").build()).result
print(schema[0]["length"])  # 3
print(schema[0]["fields"][0])  # {'name': 'id', 'count': 3, 'types': {'int': 3}, 'examples': [1, 2, 3], 'isAllValues': True}
```

## copy_collection

Deep copies a collection under a new name and inherits its serial counter; listeners are not copied.
Fails if the target is missing or `copy_to` already exists. Not allowed in transactions.
Permissions: search or searchOne on the target, and copyCollection on the new collection.
Requires DeltaTraceDB 0.8.0 or later.

```python
copied = db.execute_query(RawQueryBuilder.copy_collection(target="patients", copy_to="maskedPatients").build())
print(copied.update_count)  # 1
```

## mask

Overwrites `mask_fields` with one `mask_value` in **all** items. This cannot be undone, so mask a copy if the
original is still needed. Requires DeltaTraceDB 0.8.0 or later.

- `add_missing_fields=True` (default) also adds the fields to items that lack them and moves the masked fields
  to the end, so the absence of a value is hidden too. `False` leaves items without the field unchanged.
- Nested fields use `.`. If the parent is a string, number or list, it is replaced with a dict that has only the
  masked field, in both modes. For data that is not uniform, mask the whole parent (`"address"`).
- The inside of a list is not searched; specify the list itself.
- A key that itself contains a dot cannot be masked. If all items have the key, rename it with `rename_field` first.
- `return_data=True` returns the changed items with their unmasked fields, even without the search permission.
- If a field exists in no item (e.g. a typo), the query fails without changing anything.

```python
db.execute_query(RawQueryBuilder.mask(
    target="maskedPatients", mask_fields=["disease", "address.city"], mask_value="***").build())
print(db.collection("maskedPatients").raw[0])  # {'name': 'Ann', 'disease': '***', 'address': {'zip': '100', 'city': '***'}}
print(db.collection("maskedPatients").raw[1])  # {'name': 'Ben', 'disease': '***', 'address': {'city': '***'}}
print(db.collection("maskedPatients").raw[2])  # {'name': 'Cid', 'disease': '***', 'address': {'city': '***'}}
```

## remove_collection

Deletes the collection itself. Listeners are not called, and it cannot be used in a transaction.

```python
db.execute_query(RawQueryBuilder.remove_collection(target="tags", must_affect_at_least_one=False).build())
```

## Transactions

`TransactionQuery` runs queries in order and reverts every involved collection if any query fails.
Listeners are notified only on success. `remove_collection`, `merge` and `copy_collection` are not allowed inside.
Execute it with `execute_transaction_query` (or `execute_query_object`); `execute_query` raises for it.

```python
tx = db.execute_transaction_query(TransactionQuery(queries=[
    RawQueryBuilder.add(target="orders", raw_add_data=[{"item": "pen", "qty": 1}]).build(),
    RawQueryBuilder.update_one(target="users", query_node=FieldEquals("id", 0), override_data={"age": 31}).build(),
]))
print(tx.is_success)  # True
print([e.update_count for e in tx.results])  # [1, 1]
```

## merge

Builds a new `output` collection by joining each `base` item with at most one item from each
`source` collection (`relation_key` of base == `source_keys[i]` of source i). Existing collections are
not modified. Intended for maintenance; not allowed in transactions.
`MergeQueryParams` takes keyword arguments only.

`dsl_tmp` defines each output field:

| Expression | Meaning |
|---|---|
| `base.field` | Field of the base item (dot notation allowed). |
| `0.field`, `1.field` | Field of the matched item of `source[0]`, `source[1]` (None if no match). |
| `int(1)`, `float(1.5)`, `bool(true)`, `str(text)` | Literal values (`bool(true)` is lowercase in the DSL). |
| `[0.email]` | Wrap one expression in a one-element list (only a single expression). |
| `popped.base[a,b]`, `popped.0[a]` | Copy of the item with the listed fields removed (None if no match). |

`serial_base` inherits the serial counter of a collection; `serial_key` assigns new serial numbers in the output.
Permissions: search or searchOne on base / source / serial_base, and merge on output.

```python
db.execute_query(RawQueryBuilder.add(target="profiles", raw_add_data=[{"userId": 0, "bio": "hello"}]).build())
m = db.execute_query(RawQueryBuilder.merge(merge_query_params=MergeQueryParams(
    base="users",
    source=["profiles"],
    relation_key="id",
    source_keys=["userId"],
    output="userViews",
    dsl_tmp={"name": "base.name", "bio": "0.bio", "active": "bool(true)"},
)).build())
print(m.is_success)  # True
```
