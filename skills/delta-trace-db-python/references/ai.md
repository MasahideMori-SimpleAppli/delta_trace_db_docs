# Queries written by an AI, dry runs and local LLMs (Python)

Queries are plain JSON, so an AI can write one and `execute_query_object` executes it as it is.
Everything in this file requires DeltaTraceDB 0.11.0 or later. On a server, always pass `collection_permissions`.

Recommended flow: `getSchema` (structure of the data) → the AI writes a query → on an error or a warning, give the message
back to the AI → for a query that changes data, `DryRunQuery` first.

## Errors and warnings

- Keys whose values are the defaults (`vType`, `returnData`, `mustAffectAtLeastOne`, ...) can be omitted in JSON.
- A wrong or missing value raises `QueryFormatError` (a subclass of `ValueError`). The message says where it is and
  what can be used instead. Some mistakes return a failed result instead, so also check `error_message`.
- With `"withWarnings": true` (`set_with_warnings()` in a builder), probable mistakes are returned in `warnings`
  (dicts with `code`, `name`, `message` and so on). **The query is still executed.**
- Unknown keys are reported only if the JSON itself is passed to `execute_query_object`, not after `convert_from_json`,
  and not in a transaction or a `DryRunQuery`.

```python
from delta_trace_db import *

db = DeltaTraceDatabase()
db.execute_query(RawQueryBuilder.add(target="tasks", raw_add_data=[
    {"id": 1, "title": "Undo button", "state": "open"},
    {"id": 2, "title": "Login page", "state": "done"},
]).build())

try:
    db.execute_query_object({"className": "Query", "target": "tasks", "type": "serch"})
except QueryFormatError as e:
    print(e)  # Query.type: "serch" cannot be used. Did you mean "search"?

w = db.execute_query_object({"className": "Query", "target": "tasks", "type": "getAll", "withWarnings": True, "limt": 1})
print(w.warnings[0]["message"])  # The key "limt" is ignored. Did you mean "limit"?
```

## Small results

- `set_result_fields([...])` returns only these fields. It does not replace permissions.
- `set_max_result_bytes(n)` limits the size of `result` as JSON. If items were left out, `is_truncated` is true, and
  `next_offset` is set if the rest can be obtained with `offset`.
- `to_short_dict()` leaves out the parts without a meaning. It cannot be converted back to a `QueryResult`.

```python
small = db.execute_query(RawQueryBuilder.get_all(target="tasks")
                         .set_result_fields(["id"]).set_max_result_bytes(10).build())
print(small.to_short_dict())  # {'isSuccess': True, 'hitCount': 2, 'result': [{'id': 1}], 'isTruncated': True, 'nextOffset': 1}
```

## DryRunQuery

Returns what a `Query` or a `TransactionQuery` would change. The database and the serial numbers do not change, and listeners are
not called. Execute it with `execute_query_object`; it returns a `DryRunResult` with `is_success`, `result` (the result that the
query would return) and `changes` (for each collection: `collection`, `added`, `changed`, `deleted`, `isCreated`, `isRemoved`, `examples`).
`example_limit` is the number of examples for each collection (default 3). The same permissions as for the real execution are needed.
On a server, do not save it in the operation log.

```python
dry = db.execute_query_object(DryRunQuery(
    RawQueryBuilder.delete(target="tasks", query_node=FieldEquals("state", "done")).build()))
print(dry.changes[0]["deleted"])  # 1
print(dry.changes[0]["examples"])  # [{'before': {'id': 2, 'title': 'Login page', 'state': 'done'}, 'after': None}]
print(db.collection("tasks").length)  # 2
```

## UtilLlm

Works on the result of `getSchema`. `schema_text` makes a short text for a prompt. `query_schema` makes a JSON Schema for an LLM that
can limit its output to it, so that it cannot write names that do not exist; the output has the form `{"query": {...}}`, and its
`"query"` is passed to `execute_query_object`. Types: `search`, `aggregate` (these two by default), `update` and `delete`; others raise an error.

```python
schema = db.execute_query(RawQueryBuilder.get_schema().build()).result
print(UtilLlm.schema_text(schema).split("\n")[1])  # - id: int (only 1, 2)
query_schema = UtilLlm.query_schema(schema, types=[EnumQueryType.search], max_limit=20)
print(query_schema["required"])  # ['query']
```
