# Queries written by an AI, dry runs and local LLMs (Dart)

Queries are plain JSON, so an AI can write one and `executeQueryObject` executes it as it is.
Everything in this file requires DeltaTraceDB 0.11.0 or later. On a server, always pass `collectionPermissions`.

Recommended flow: `getSchema` (structure of the data) → the AI writes a query → on an error or a warning, give the message
back to the AI → for a query that changes data, `DryRunQuery` first.

## Errors and warnings

- Keys whose values are the defaults (`vType`, `returnData`, `mustAffectAtLeastOne`, ...) can be omitted in JSON.
- A wrong or missing value raises `QueryFormatError` (a subclass of `ArgumentError`). The message says where it is and
  what can be used instead. Some mistakes return a failed result instead, so also check `errorMessage`.
- With `"withWarnings": true` (`setWithWarnings()` in a builder), probable mistakes are returned in `warnings`
  (maps with `code`, `name`, `message` and so on). **The query is still executed.**
- Unknown keys are reported only if the JSON itself is passed to `executeQueryObject`, not after `convertFromJson`,
  and not in a transaction or a `DryRunQuery`.

```dart
import 'package:delta_trace_db/delta_trace_db.dart';

final db = DeltaTraceDatabase();
db.executeQuery(
  RawQueryBuilder.add(
    target: "tasks",
    rawAddData: [
      {"id": 1, "title": "Undo button", "state": "open"},
      {"id": 2, "title": "Login page", "state": "done"},
    ],
  ).build(),
);

try {
  db.executeQueryObject({"className": "Query", "target": "tasks", "type": "serch"});
} on QueryFormatError catch (e) {
  print(e.message); // Query.type: "serch" cannot be used. Did you mean "search"?
}

final w = db.executeQueryObject({
  "className": "Query", "target": "tasks", "type": "getAll", "withWarnings": true, "limt": 1,
}) as QueryResult;
print(w.warnings!.first["message"]); // The key "limt" is ignored. Did you mean "limit"?
```

## Small results

- `setResultFields([...])` returns only these fields. It does not replace permissions.
- `setMaxResultBytes(n)` limits the size of `result` as JSON. If items were left out, `isTruncated` is true, and
  `nextOffset` is set if the rest can be obtained with `offset`.
- `toShortDict()` leaves out the parts without a meaning. It cannot be converted back to a `QueryResult`.

```dart
final small = db.executeQuery(
  RawQueryBuilder.getAll(target: "tasks").setResultFields(["id"]).setMaxResultBytes(10).build(),
);
print(small.toShortDict()); // {isSuccess: true, hitCount: 2, result: [{id: 1}], isTruncated: true, nextOffset: 1}
```

## DryRunQuery

Returns what a `Query` or a `TransactionQuery` would change. The database and the serial numbers do not change, and listeners are
not called. Execute it with `executeQueryObject`; it returns a `DryRunResult` with `isSuccess`, `result` (the result that the
query would return) and `changes` (for each collection: `collection`, `added`, `changed`, `deleted`, `isCreated`, `isRemoved`, `examples`).
`exampleLimit` is the number of examples for each collection (default 3). The same permissions as for the real execution are needed.
On a server, do not save it in the operation log.

```dart
final dry = db.executeQueryObject(
  DryRunQuery(RawQueryBuilder.delete(target: "tasks", queryNode: FieldEquals("state", "done")).build()),
) as DryRunResult;
print(dry.changes.first["deleted"]); // 1
print(dry.changes.first["examples"]); // [{before: {id: 2, title: Login page, state: done}, after: null}]
print(db.collection("tasks").length); // 2
```

## UtilLlm

Works on the result of `getSchema`. `schemaText` makes a short text for a prompt. `querySchema` makes a JSON Schema for an LLM that
can limit its output to it, so that it cannot write names that do not exist; the output has the form `{"query": {...}}`, and its
`"query"` is passed to `executeQueryObject`. Types: `search`, `aggregate` (these two by default), `update` and `delete`; others raise an error.

```dart
final schema = db.executeQuery(RawQueryBuilder.getSchema().build()).result;
print(UtilLlm.schemaText(schema).split("\n")[1]); // - id: int (only 1, 2)
final querySchema = UtilLlm.querySchema(schema, types: [EnumQueryType.search], maxLimit: 20);
print(querySchema["required"]); // [query]
```
