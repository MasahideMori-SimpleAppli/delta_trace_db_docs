# Queries (Dart)

Every operation is built with `QueryBuilder` (model objects) or `RawQueryBuilder` (plain maps),
converted with `.build()`, and executed. All builder arguments are named arguments.
The examples use `RawQueryBuilder`; `QueryBuilder` is identical except that it takes
`addData` (a `List<CloneableFile>`) instead of `rawAddData` (a `List<Map<String, dynamic>>`).

Contents: [Common arguments](#common-arguments) · [add](#add) · [search / searchOne / getAll](#search--searchone--getall) ·
[Paging](#paging) · [update / updateOne](#update--updateone) · [delete / deleteOne](#delete--deleteone) ·
[count](#count) · [clear / clearAdd](#clear--clearadd) · [addCsv / clearAddCsv](#addcsv--clearaddcsv) · [conformToTemplate](#conformtotemplate) ·
[renameField](#renamefield) · [getKeys](#getkeys) · [patch / patchOne](#patch--patchone) · [upsert](#upsert) · [searchText](#searchtext) · [getSchema](#getschema) · [copyCollection](#copycollection) · [mask](#mask) · [removeCollection](#removecollection) · [Transactions](#transactions) · [merge](#merge)

## Common arguments

| Argument | Meaning |
|---|---|
| `target` | Collection name. Only `add`, `addCsv`, `clearAdd` and `clearAddCsv` create a missing collection; other queries treat it as empty. |
| `queryNode` | Condition (see `conditions_and_sort.md`). |
| `sortObj` | `SingleSort` or `MultiSort`. |
| `returnData` | Return the added / changed / deleted items in `result`. Default `false`. |
| `mustAffectAtLeastOne` | Fail when 0 items are affected. Default `true`. |
| `serialKey` | Field that receives an auto-increment integer (0, 1, 2, ... per collection). The field must exist in every added item. |
| `resetSerial` | Reset the serial counter to 0 (clear / clearAdd). For an empty collection, also set `mustAffectAtLeastOne` to `false`; otherwise the query fails and the counter is not reset. |
| `skipDuplicateKeys` | Do not add items that already exist (add / addCsv). See [add](#add). |
| `cause` | Audit metadata (see `metadata_and_server.md`). |

## add

```dart
import 'package:delta_trace_db/delta_trace_db.dart';

final db = DeltaTraceDatabase();
final r = db.executeQuery(
  RawQueryBuilder.add(
    target: "users",
    rawAddData: [
      {"id": -1, "name": "Alice", "age": 30, "address": {"city": "Tokyo"}},
      {"id": -1, "name": "Bob", "age": 25, "address": {"city": "Osaka"}},
      {"id": -1, "name": "Carol", "age": 35, "address": {"city": "Tokyo"}},
    ],
    serialKey: "id",
    returnData: true,
  ).build(),
);
print(r.result.map((e) => e["id"]).toList()); // [0, 1, 2]
```

`skipDuplicateKeys` (0.9.0 or later; also for `addCsv`) skips duplicates in one query, e.g. when a request is sent again
or a CSV is imported again. An item is skipped if the values of **all** these keys equal those of an existing item
or of an earlier item to add. Values are compared as with `auto_` (`true` and `1` differ, lists and maps by contents).
- An item in which a key is missing or null is always added. Nested fields use `.`, e.g. `address.city`.
- With `addCsv`, an empty cell is `""`, not null, so empty cells are equal to each other. If the only key is `email`,
  just the first row without an email is added; add another key (e.g. `name`) to keep the others. CSV values are strings,
  so they never equal existing numbers (`"100"` and `100` differ).
- `updateCount`, `result` and serial numbers cover only the items that were added. If all are skipped, the query fails
  unless `mustAffectAtLeastOne` is `false`.
- An empty list, or a list that contains the `serialKey`, makes the query fail.
- It is **not a unique constraint**: an `add` without it, or an `update`, can still create duplicates.
- It scans the collection once per query, so add many items in one query rather than one by one.
- With permissions, the user also needs `search` or `searchOne` on the collection. A server older than 0.9.0
  ignores the argument and adds the duplicates.

```dart
final members = db.executeQuery(
  RawQueryBuilder.add(
    target: "members",
    rawAddData: [
      {"email": "a@example.com"},
      {"email": "b@example.com"},
      {"email": "a@example.com"},
    ],
    skipDuplicateKeys: ["email"],
  ).build(),
);
print(members.updateCount); // 2
```

## search / searchOne / getAll

- `search`: all matching items. Arguments: `queryNode` (required), `sortObj`, `offset`, `startAfter`, `endBefore`, `limit`.
- `searchOne`: the first matching item only (stops early). Arguments: `queryNode`.
- `getAll`: every item, no condition. Arguments: `sortObj`, `offset`, `startAfter`, `endBefore`, `limit`.

`hitCount` is the number of matches before paging and `limit` are applied.

```dart
final s = db.executeQuery(
  RawQueryBuilder.search(
    target: "users",
    queryNode: FieldEquals("address.city", "Tokyo"),
    sortObj: SingleSort(field: "age"),
  ).build(),
);
print(s.result.map((e) => e["name"]).toList()); // [Alice, Carol]

final one = db.executeQuery(
  RawQueryBuilder.searchOne(target: "users", queryNode: FieldEquals("id", 1)).build(),
);
print(one.result.first["name"]); // Bob

final all = db.executeQuery(RawQueryBuilder.getAll(target: "users").build());
print(all.result.length); // 3
```

## Paging

Use one of these together with `limit`:

- `offset`: skip that many items. It has priority over the others.
- `startAfter`: pass the last item of the previous page; returns the items after it.
  It compares whole items, so items must be distinguishable. Stable even if items are added meanwhile.
  If the passed item was updated or deleted, the position is determined by its `sortObj` values (0.10.0 or later), and other
  items with the same values can be skipped. To sort by a field with duplicates, use `MultiSort` with an ID at the
  end. Without `sortObj`, the query fails (`isSuccess` is false): read again from the first page.
- `endBefore`: returns up to `limit` items before the given item. The same rules apply.

Builders also have `setOffset`, `setStartAfter`, `setEndBefore` and `setLimit` to change these before `build()`.

```dart
final page1 = db.executeQuery(
  RawQueryBuilder.getAll(target: "users", sortObj: SingleSort(field: "id"), limit: 2).build(),
);
final page2 = db.executeQuery(
  RawQueryBuilder.getAll(
    target: "users",
    sortObj: SingleSort(field: "id"),
    startAfter: page1.result.last,
    limit: 2,
  ).build(),
);
print(page2.result.map((e) => e["id"]).toList()); // [2]
```

## update / updateOne

`overrideData` contains only the fields to change; other fields are kept.
`update` changes every match, `updateOne` only the first.

```dart
final u = db.executeQuery(
  RawQueryBuilder.update(
    target: "users",
    queryNode: FieldEquals("address.city", "Tokyo"),
    overrideData: {"tier": "gold"},
  ).build(),
);
print(u.updateCount); // 2
db.executeQuery(
  RawQueryBuilder.updateOne(
    target: "users",
    queryNode: FieldEquals("id", 1),
    overrideData: {"age": 26},
  ).build(),
);
```

## delete / deleteOne

`delete` deletes every match, `deleteOne` only the first.

```dart
final d = db.executeQuery(
  RawQueryBuilder.delete(
    target: "users",
    queryNode: FieldLessThan("age", 30),
    returnData: true,
  ).build(),
);
print(d.result.map((e) => e["name"]).toList()); // [Bob]
```

## count

Returns the number of items in the collection in `hitCount` (and `dbLength`).
It takes no condition; to count matching items use the `aggregate` query (`aggregate.md`).

```dart
print(db.executeQuery(RawQueryBuilder.count(target: "users").build()).hitCount); // 2
```

## clear / clearAdd

`clear` empties the collection. `clearAdd` empties it and adds new items in one step,
which is convenient for replacing UI state (listeners are notified once).
Both accept `resetSerial`.

```dart
db.executeQuery(
  RawQueryBuilder.clearAdd(
    target: "tags",
    rawAddData: [
      {"id": -1, "label": "new"},
    ],
    serialKey: "id",
    resetSerial: true,
  ).build(),
);
db.executeQuery(RawQueryBuilder.clear(target: "tags").build());
```

## addCsv / clearAddCsv

`addCsv` adds the rows of CSV text (like `add`), and `clearAddCsv` empties the collection first (like `clearAdd`).
They accept `serialKey`, `returnData` and `mustAffectAtLeastOne` (and `resetSerial` for `clearAddCsv`, `skipDuplicateKeys` for `addCsv`).
The first record is the header, and each following row becomes an item of `{column name: cell text}`.
**All values are strings** — use `decimal_` (or another `vType`) to compare, sort or aggregate them as numbers.
Quoted values (`"a, b"`, `""` for a quote, line breaks inside quotes), LF / CRLF / CR line ends, a leading BOM
and trailing empty lines are supported. An invalid CSV fails the query without changing anything
(no collection is created), and `errorMessage` shows the kind and line, e.g. `CsvFormatError(columnCount, line 3)`.
A column whose name contains a dot (e.g. `No.`) cannot be used in conditions or sorting, because the dot means nesting:
rename it with `renameField` after the import.
`UtilCsv.toItems(text)` checks and converts a CSV with the same rules and raises `CsvFormatError`
(`kind`: `EnumCsvErrorKind.header` / `columnCount` / `format`, and `line`). Requires DeltaTraceDB 0.4.0 or later.
The constructors are on `QueryBuilder` only.

```dart
final imported = db.executeQuery(
  QueryBuilder.addCsv(
    target: "items",
    csvText: 'id,name,price\n,"Pen, blue",1.20\n,Notebook,3.50\n',
    serialKey: "id",
    returnData: true,
  ).build(),
);
print(imported.result.first); // {id: 0, name: Pen, blue, price: 1.20}

final bad = db.executeQuery(QueryBuilder.addCsv(target: "items", csvText: "id,name\n1").build());
print(bad.errorMessage); // CsvFormatError(columnCount, line 2)
```

`UtilCsv.fromItems(items)` is the reverse: it converts items (e.g. the `result` of a `getAll` query) to CSV text
for SQL databases or spreadsheets. The columns are the top-level keys in the order they first appear;
null and missing keys are empty cells, bools are `true` / `false`, doubles are written without exponent,
and nested maps and lists are JSON in one cell. `NaN` and `Infinity` in them are written as
`{"$float":"NaN"}` etc. (0.10.1 or later; previously an error). Records end with CRLF, and no BOM is added.
It throws `ArgumentError` for a value that cannot be converted (e.g. a `DateTime`).
Requires DeltaTraceDB 0.7.0 or later.

```dart
final csv = UtilCsv.fromItems([
  {"id": 1, "user": {"name": "Ann"}, "score": 1e16},
  {"id": 2, "tags": ["a", "b"]},
]);
print(csv.replaceAll("\r\n", "|")); // id,user,score,tags|1,"{""name"":""Ann""}",10000000000000000.0,|2,,,"[""a"",""b""]"|
```

## conformToTemplate

Changes the shape of every item: fields missing from `template` are deleted, and fields only in
`template` are added with the template value. Existing values of kept fields are not changed.
`updateCount` is the number of all items.
Back up the database first; this cannot be undone.

```dart
db.executeQuery(
  RawQueryBuilder.conformToTemplate(
    target: "users",
    template: {"id": -1, "name": "", "age": 0, "email": ""},
  ).build(),
);
```

## renameField

Renames a **top-level** field in all items (nested fields cannot be renamed). If any item lacks the field or already has
the new name, the query fails without changing anything.

```dart
db.executeQuery(
  RawQueryBuilder.renameField(target: "users", renameBefore: "email", renameAfter: "mail").build(),
);
```

## getKeys

Returns the names of all fields used in the collection. Every item is scanned, so fields that only some items
have are found. Nested fields are joined with `.`; the inside of a list is not searched.
Keys that are data themselves (e.g. a map keyed by user name) are returned too.
Requires DeltaTraceDB 0.8.0 or later.

```dart
db.executeQuery(
  RawQueryBuilder.add(
    target: "patients",
    rawAddData: [
      {"name": "Ann", "disease": "A", "address": {"city": "Tokyo", "zip": "100"}},
      {"name": "Ben", "address": "Osaka 530"},
      {"name": "Cid"},
    ],
  ).build(),
);
final keys = db.executeQuery(RawQueryBuilder.getKeys(target: "patients").build());
print(keys.result.first["keys"]); // [name, disease, address, address.city, address.zip]
```

## patch / patchOne

Changes only parts of items. `patch` changes every match, `patchOne` only the first. `updates` is a list of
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

```dart
db.executeQuery(
  RawQueryBuilder.add(
    target: "tasks",
    rawAddData: [
      {"id": 1, "title": "Undo button", "votes": 2, "tags": ["ui"], "place": {"city": "Tokyo", "floor": 1}},
      {"id": 2, "title": "Login page", "votes": 5},
    ],
  ).build(),
);
final p = db.executeQuery(
  RawQueryBuilder.patch(
    target: "tasks",
    queryNode: FieldEquals("id", 1),
    updates: [
      FieldUpdate(EnumFieldUpdateType.increment_, "votes", value: 1),
      FieldUpdate(EnumFieldUpdateType.append_, "tags", values: ["new"]),
      FieldUpdate(EnumFieldUpdateType.set_, "place.city", value: "Osaka"),
      FieldUpdate(EnumFieldUpdateType.remove_, "place.floor"),
    ],
    returnData: true,
  ).build(),
);
print(p.result.first); // {id: 1, title: Undo button, votes: 3, tags: [ui, new], place: {city: Osaka}}
```

## upsert

Overwrites the items whose values of all `matchKeys` are equal, and adds the others. Fields that the given item does
not have are kept, but a map in a field is replaced as a whole (use `patch` to change a part of it).
`hitCount` is the number of existing items that matched, `updateCount` that of the written items.
Fails without changing anything if a match key is missing, null or `NaN`, or if two or more existing items have the same keys.
`serialKey` numbers only the added items. Needs the `upsert` permission. Requires DeltaTraceDB 0.11.0 or later.

```dart
final up = db.executeQuery(
  RawQueryBuilder.upsert(
    target: "tasks",
    rawAddData: [
      {"id": 2, "votes": 6},
      {"id": 3, "title": "Dark mode"},
    ],
    matchKeys: ["id"],
  ).build(),
);
print([up.updateCount, up.hitCount]); // [2, 1]
```

## searchText

Finds items by words and returns the closest first; `scores` of the result has a value of up to 1.0 for each item.
Case, full / half width and hiragana / katakana are not distinguished, and not all words have to be found.
Join words with the same meaning with `|`. Without `textFields`, all strings in the items are used.
`queryNode` limits the items, `sortObj` orders items with the same score; `offset` and `limit` work,
`startAfter` does not. It compares characters, not meanings. Requires DeltaTraceDB 0.11.0 or later.
From 0.11.3, the query fails if `text` is longer than 1000 characters.

```dart
final st = db.executeQuery(
  RawQueryBuilder.searchText(
    target: "tasks",
    text: "cancel|undo BUTTON",
    textFields: ["title"],
    limit: 10,
  ).build(),
);
print(st.result.map((e) => e["title"]).toList()); // [Undo button]
print(st.scores); // [1.0]
```

## getSchema

Returns the structure of a collection (or of all collections if `target` is omitted or `"*"`): names, types, counts and up to 5
example values of the fields. `limit` is the number of items to **examine**, not to return.
With permissions, the examples (which can contain personal information) are left out unless the user also has `search` or
`searchOne`. Requires DeltaTraceDB 0.11.0 or later.

```dart
final schema = db.executeQuery(RawQueryBuilder.getSchema(target: "tasks").build()).result;
print(schema.first["length"]); // 3
print(schema.first["fields"][0]); // {name: id, count: 3, types: {int: 3}, examples: [1, 2, 3], isAllValues: true}
```

## copyCollection

Deep copies a collection under a new name and inherits its serial counter; listeners are not copied.
Fails if the target is missing or `copyTo` already exists. Not allowed in transactions.
Permissions: search or searchOne on the target, and copyCollection on the new collection.
Requires DeltaTraceDB 0.8.0 or later.

```dart
final copied = db.executeQuery(
  RawQueryBuilder.copyCollection(target: "patients", copyTo: "maskedPatients").build(),
);
print(copied.updateCount); // 1
```

## mask

Overwrites `maskFields` with one `maskValue` in **all** items. This cannot be undone, so mask a copy if the
original is still needed. Requires DeltaTraceDB 0.8.0 or later.

- `addMissingFields: true` (default) also adds the fields to items that lack them and moves the masked fields
  to the end, so the absence of a value is hidden too. `false` leaves items without the field unchanged.
- Nested fields use `.`. If the parent is a string, number or list, it is replaced with a map that has only the
  masked field, in both modes. For data that is not uniform, mask the whole parent (`"address"`).
- The inside of a list is not searched; specify the list itself.
- A key that itself contains a dot cannot be masked. If all items have the key, rename it with `renameField` first.
- `returnData: true` returns the changed items with their unmasked fields, even without the search permission.
- If a field exists in no item (e.g. a typo), the query fails without changing anything.

```dart
db.executeQuery(
  RawQueryBuilder.mask(
    target: "maskedPatients",
    maskFields: ["disease", "address.city"],
    maskValue: "***",
  ).build(),
);
print(db.collection("maskedPatients").raw[0]); // {name: Ann, disease: ***, address: {zip: 100, city: ***}}
print(db.collection("maskedPatients").raw[1]); // {name: Ben, disease: ***, address: {city: ***}}
print(db.collection("maskedPatients").raw[2]); // {name: Cid, disease: ***, address: {city: ***}}
```

## removeCollection

Deletes the collection itself. Listeners are not called, and it cannot be used in a transaction.

```dart
db.executeQuery(RawQueryBuilder.removeCollection(target: "tags", mustAffectAtLeastOne: false).build());
```

## Transactions

`TransactionQuery` runs queries in order and reverts every involved collection if any query fails.
Listeners are notified only on success. `removeCollection`, `merge` and `copyCollection` are not allowed inside.
Execute it with `executeTransactionQuery` (or `executeQueryObject`), not `executeQuery`.

```dart
final tx = db.executeTransactionQuery(
  TransactionQuery(
    queries: [
      RawQueryBuilder.add(target: "orders", rawAddData: [{"item": "pen", "qty": 1}]).build(),
      RawQueryBuilder.updateOne(
        target: "users",
        queryNode: FieldEquals("id", 0),
        overrideData: {"age": 31},
      ).build(),
    ],
  ),
);
print(tx.isSuccess); // true
print(tx.results.map((e) => e.updateCount).toList()); // [1, 1]
```

## merge

Builds a new `output` collection by joining each `base` item with at most one item from each
`source` collection (`relationKey` of base == `sourceKeys[i]` of source i). Existing collections are
not modified. Intended for maintenance; not allowed in transactions.

`dslTmp` defines each output field:

| Expression | Meaning |
|---|---|
| `base.field` | Field of the base item (dot notation allowed). |
| `0.field`, `1.field` | Field of the matched item of `source[0]`, `source[1]` (null if no match). |
| `int(1)`, `float(1.5)`, `bool(true)`, `str(text)` | Literal values. |
| `[0.email]` | Wrap one expression in a one-element list (only a single expression). |
| `popped.base[a,b]`, `popped.0[a]` | Copy of the item with the listed fields removed (null if no match). |

`serialBase` inherits the serial counter of a collection; `serialKey` assigns new serial numbers in the output.
Permissions: search or searchOne on base / source / serialBase, and merge on output.

```dart
db.executeQuery(
  RawQueryBuilder.add(target: "profiles", rawAddData: [{"userId": 0, "bio": "hello"}]).build(),
);
final m = db.executeQuery(
  RawQueryBuilder.merge(
    mergeQueryParams: MergeQueryParams(
      base: "users",
      source: ["profiles"],
      relationKey: "id",
      sourceKeys: ["userId"],
      output: "userViews",
      dslTmp: {"name": "base.name", "bio": "0.bio", "active": "bool(true)"},
    ),
  ).build(),
);
print(m.isSuccess); // true
```
