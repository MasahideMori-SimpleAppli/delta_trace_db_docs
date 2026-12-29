# Disk-based version: delta-trace-db-disk (Python)

`pip install delta-trace-db-disk` (Windows, macOS, Linux). It executes the same queries as `DeltaTraceDatabase` and returns
the same results, but saves every change to a directory and keeps the history. Use it when the data must survive
a restart, is larger than memory, or needs "who changed this and why", undo, or restoring a past state.
Its version number is the same as that of the `delta-trace-db` it requires, so update both together.

```python
from datetime import datetime, timezone

from delta_trace_db import *
from delta_trace_db_disk import (DatabaseLockedError, DeltaTraceDiskDatabase, HistoryQuery, LocalServer,
                                 UndoQuery)


def cause(why: str) -> Cause:
    return Cause(
        who=Actor(EnumActorType.human, actor_id="user_123"),
        when=TemporalTrace(nodes=[TimestampNode(timestamp=datetime.now(timezone.utc), location="server")]),
        what="Edit tasks", why=why, from_="web")


db = DeltaTraceDiskDatabase("app_db")  # a directory used only for this database; created if missing
db.execute_query(RawQueryBuilder.add(
    target="tasks", raw_add_data=[{"id": -1, "title": "Write docs", "status": "open"}],
    serial_key="id", cause=cause("Planned")).build())  # commit 1
db.execute_query(RawQueryBuilder.patch(
    target="tasks", query_node=FieldEquals("id", 0),
    updates=[FieldUpdate(EnumFieldUpdateType.set_, "status", "done")], cause=cause("Published")).build())  # commit 2
print(db.commit_id)  # 2
```

When a query returns success, the change is on the disk; there is nothing to save. Call `close()` at the end, or use
`with DeltaTraceDiskDatabase(path) as db:`.

## Differences from the in-memory version

- **Only one process can open a database**, and only once: open it when the program starts, and share the object between threads.
  A second open raises `DatabaseLockedError`. With several server workers, let one process own the database.
  Do not use a network drive.
- There is no `collection()`, `raw`, `find_collection()`, `remove_collection()`, `from_dict()` or `clone()`.
  Use queries, `collection_to_dict(name)`, `import_dict(src)` and `to_dict()`.
- File problems raise exceptions instead of returning a failed result: `DiskDatabaseError` (`DatabaseLockedError`,
  `CorruptedError`, `DecodeError`, `UnsupportedFormatError`, `WriteFailedError`) or `OSError`. If the message of `WriteFailedError` tells you to
  open the database again, close and open it; the saved data is not lost.
- Integers over 64 bits and keys that are not strings cannot be saved; the query fails.
- Each commit waits for the disk. Put many items in one `add`, or many queries in one transaction.

```python
try:
    DeltaTraceDiskDatabase("app_db")
except DatabaseLockedError as e:
    print(type(e).__name__)  # DatabaseLockedError
```

Constructor options (all keyword-only): `create=True`, `sync=True` (`False` is faster, but the last commits may be lost on power
failure), `compact_bytes`, `compaction="process"` (`"thread"` if processes cannot be created, `"manual"`), `cache_blocks`, `encode` and `decode` (see Encryption).

## Moving data and indexes

```python
memory = DeltaTraceDatabase()
memory.execute_query(RawQueryBuilder.add(target="users", raw_add_data=[{"id": 1}]).build())
with DeltaTraceDiskDatabase("moved_db") as moved:
    moved.import_dict(memory.to_dict())  # replaces everything; also accepts a loaded JSON backup
    moved.export_file("backup.json")     # the same JSON as to_dict(), without loading everything into memory
    print(moved.to_memory().to_dict() == memory.to_dict())  # True

db.create_index("tasks", "id")  # remains after closing; dot notation is allowed
print(db.list_indexes())  # {'tasks': ['id']}
```

An index makes `==`, `<`, `<=`, `>`, `>=` and `FieldIn` with `v_type=auto_` faster. Results do not change.
It also speeds up `upsert` (`match_keys`) and `skip_duplicate_keys`. Index the fields you look items up by.

## History and undo

Give every write query a `cause`: the history is only useful if it says why.

```python
h = db.search_history(HistoryQuery("tasks", item_node=FieldEquals("id", 0), with_changes=True, limit=10))
last = h.commits[0]  # plain dicts with camelCase keys, newest first
print(last["commitId"], last["cause"]["why"])  # 2 Published
print(last["changes"][0]["before"]["status"], last["changes"][0]["after"]["status"])  # open done

u = db.undo(UndoQuery(2, cause=cause("Not published yet")))  # undoes only commit 2, as a new commit
print(u.is_success, u.commit_id)  # True 4 (create_index was commit 3)
```

- `HistoryQuery(target=None, item_node=None, text=None, who=None, since=None, until=None, serial=None, commit_id=None,
  before_commit=None, oldest_first=False, with_changes=False, max_changes=20, limit=None)`.
  `text` searches the words of `what`, `why`, `from` and `context` (all words are required, up to 1000 characters).
  `item_node` also finds deleted items. For the next page, pass the last `commitId` as `before_commit` while `has_more` is true
  (with `oldest_first=True`, it returns the commits after that one).
- `undo` compares field by field. If something was changed again later, it changes nothing and returns `is_success=False`
  with `error_message` and `conflicts`; `skip_conflicts=True` undoes only the rest.
  A transaction is undone as a whole, so put changes that belong together in one transaction.
- `db.last_change("tasks", node)` returns the last commit that changed the only matching item, or `None`.
- `db.history(start=None, end=None)` iterates over `HistoryEntry` (`commit_id`, `time`, `query`, `cause`, ...) from the oldest.
- `HistoryQuery` and `UndoQuery` cannot be put in a `DryRunQuery` and do not work on the in-memory version
  (`Unsupported query class`).

On a server, pass the JSON to `execute_query_object` as usual. The history contains old and deleted values, so with
`collection_permissions` these two queries are refused unless you also pass `allow_history=True`. Do so only for users who may see them.

```python
permissions = {"tasks": Permission([EnumQueryType.search], deny_regex=True)}
request = {"className": "HistoryQuery", "target": "tasks", "limit": 1}
print(db.execute_query_object(request, collection_permissions=permissions).error_message)  # Operation not permitted.
print(db.execute_query_object(request, collection_permissions=permissions, allow_history=True).is_success)  # True
```

## Backup, restore and deleting old values

```python
db.backup("backups/today")                      # works while in use; the copy can be opened as a database
db.restore_to("restored/before", commit_id=1)   # or time=<timezone-aware datetime>; this database is not changed
with DeltaTraceDiskDatabase("restored/before") as past:
    print(past.execute_query(RawQueryBuilder.get_all(target="tasks").build()).result[0]["status"])  # open

sp = db.create_savepoint()
db.purge_history(keep_from=sp)  # delete the history before the savepoint
db.purge_history()              # delete all history, and old values from the files
print(db.verify())  # []
```

- The destination must not exist or must be empty. Never copy the directory of an open database with other tools.
- The history grows until it is purged. For long use, regularly make a savepoint and purge the history before it.
- **Nothing is encrypted by default** (see below), and deleted or masked values remain in the history. To erase personal data, delete or mask it with a query
  and then call `purge_history()` without arguments. Backups made earlier still contain it.
  Do not put backups or restored copies in shared directories such as `/tmp`.

## Encryption

From 0.11.3.post1, pass `encode` and `decode` (bytes to bytes) to convert all files. Example with AES-GCM (`pip install cryptography`):

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

cipher = AESGCM(AESGCM.generate_key(bit_length=256))  # keep the real key in a safe place, not next to the database


def encrypt(data: bytes) -> bytes:
    nonce = os.urandom(12)  # always new
    return nonce + cipher.encrypt(nonce, data, None)


def decrypt(data: bytes) -> bytes:
    return cipher.decrypt(data[:12], data[12:], None)  # raises if the key or the data is wrong


with DeltaTraceDiskDatabase("secret_db", encode=encrypt, decode=decrypt) as secret:
    secret.import_dict(db.to_dict())  # an existing database cannot be converted in place; move it (without its history)
    print(secret.verify())  # []
```

- Specify both every time. Without them or with a wrong key, opening raises `DecodeError` and changes nothing.
- Backups and restored databases are also encrypted, but `export_file` writes plain JSON.
- If the key is lost, the database and its backups cannot be opened. Do not write the key in the source code.
- The functions must be thread-safe. `dtdb` cannot open such a database directly; use `LocalServer` in the program that has it open.

## Letting AIs use the database (MCP)

`dtdb --db <directory> --as <name> mcp` is an MCP server (stdio) with the tools overview, find, save, patch, delete, history, undo and query.
Several AIs and `dtdb` commands can use the same database at once. `--level read` only allows reading.
While your own program has the database open, serve it to them with `LocalServer`:

```python
with LocalServer(db, level="read", permissions={"tasks": Permission([EnumQueryType.search])}):
    pass  # `dtdb --db app_db mcp` can connect during this block
db.close()
```

Only programs of the same OS user can connect; `--as` is a label for the history, not authentication.
