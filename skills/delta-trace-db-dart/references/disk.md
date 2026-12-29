# Disk-based version: delta_trace_db_disk (Dart)

`dart pub add delta_trace_db delta_trace_db_disk` (or `flutter pub add`). For Flutter desktop apps and command line programs on
Windows, macOS and Linux; not for the web, and not tested on Android and iOS.
It executes the same queries as `DeltaTraceDatabase` and returns the same results, but saves every change to a directory and keeps
the history. Use it when the data must survive a restart, or needs "who changed this and why", undo, or restoring a past state.
Its version number is the same as that of the `delta_trace_db` it requires, so update both together.
The files are compatible with the Python version (`delta-trace-db-disk` on PyPI).

```dart
import 'package:delta_trace_db/delta_trace_db.dart';
import 'package:delta_trace_db_disk/delta_trace_db_disk.dart';

Cause cause(String why) => Cause(
  who: Actor(EnumActorType.human, "user_123"),
  when: TemporalTrace(nodes: [TimestampNode(timestamp: DateTime.now().toUtc(), location: "app")]),
  what: "Edit tasks",
  why: why,
  from: "app",
);

final db = await DeltaTraceDiskDatabase.open("app_db"); // a directory used only for this database; created if missing
await db.executeQuery(RawQueryBuilder.add(
  target: "tasks",
  rawAddData: [{"id": -1, "title": "Write docs", "status": "open"}],
  serialKey: "id",
  cause: cause("Planned"),
).build()); // commit 1
await db.executeQuery(RawQueryBuilder.patch(
  target: "tasks",
  queryNode: FieldEquals("id", 0),
  updates: [FieldUpdate(EnumFieldUpdateType.set_, "status", value: "done")],
  cause: cause("Published"),
).build()); // commit 2
final r = await db.executeQuery<Map<String, dynamic>>(RawQueryBuilder.getAll(target: "tasks").build());
print(r.result.first["status"]); // done
```

When the future completes with a successful result, the change is on the disk; there is nothing to save.

## Differences from the in-memory version

- **Almost every method returns a `Future`; do not forget `await`.** The work runs in another isolate, so the UI does not freeze.
  Queries run one by one in the order of the calls. `DeltaTraceDiskDatabaseSync(path)` has the same methods without futures,
  for command line tools that may block.
- **A database can be opened only once at a time.** Open it once when the app starts and share the object; do not open it per screen.
  A second open throws `DatabaseLockedException` after `lockTimeout` (3 seconds).
- There is no `collection()`, `raw`, `findCollection()`, `fromDict()` or `clone()`.
  Use queries, `collectionToDict(name)`, `importDict(src)` and `toDict()`.
- Results are copies; editing them does not change the database.
- File problems throw instead of returning a failed result: `DiskDatabaseException` (`DatabaseLockedException`,
  `CorruptedException`, `DecodeException`, `UnsupportedFormatException`, `WriteFailedException`) or `FileSystemException`.
  If writes are still refused after a `WriteFailedException`, close and open the database; the saved data is not lost.
- Values that are not JSON (such as `DateTime` objects) and unpaired surrogates cannot be saved; the query fails.
- Each commit waits for the disk. Put many items in one `add` (about 1000 at a time), or many queries in one transaction.

```dart
try {
  await DeltaTraceDiskDatabase.open("app_db", lockTimeout: Duration.zero);
} on DatabaseLockedException {
  print("already open"); // already open
}
```

Options of `open`: `create = true`, `sync = true` (`false` is faster, but the last commits may be lost on power failure),
`compactBytes`, `autoCompact = true`, `cacheBlocks`, `lockTimeout`, `encode` and `decode` (see Encryption).

## Flutter

- Open the database in `main` after `WidgetsFlutterBinding.ensureInitialized()`, in a subfolder of `getApplicationSupportDirectory()`
  (package `path_provider`). Do not use the documents folder: on Windows it is often synchronized by OneDrive.
- `db.addListener("tasks", callback)` is called after a change is saved. Reload in the callback, and check `mounted` after `await`:
  `final r = await db.executeQuery(query); if (!mounted) return; setState(() => items = r.result);`.
  Call `removeListener` in `dispose`.
- Closing the window without `close()` does not lose saved changes. Call `await db.close()` before opening the database again or
  deleting its folder.
- Pass `limit` to searches: large results take time to be sent to the UI isolate.

## Moving data and indexes

```dart
final memory = DeltaTraceDatabase();
memory.executeQuery(RawQueryBuilder.add(target: "users", rawAddData: [{"id": 1}]).build());
final moved = await DeltaTraceDiskDatabase.open("moved_db");
await moved.importDict(memory.toDict()); // replaces everything; also accepts a decoded JSON backup
await moved.exportFile("backup.json"); // the same JSON as toDict(), without loading everything into memory
print((await moved.toMemory()).toDict()["collections"].keys.toList()); // [users]
await moved.close();

await db.createIndex("tasks", "id"); // remains after closing; dot notation is allowed
print(await db.listIndexes()); // {tasks: [id]}
```

An index makes `==`, `<`, `<=`, `>`, `>=` and `FieldIn` with `EnumValueType.auto_` faster. Results do not change.
It also speeds up `upsert` (`matchKeys`) and `skipDuplicateKeys`. Index the fields you look items up by.

## History and undo

Give every write query a `cause`: the history is only useful if it says why.

```dart
final h = await db.searchHistory(
  HistoryQuery(target: "tasks", itemNode: FieldEquals("id", 0), withChanges: true, limit: 10),
);
final last = h.commits.first; // plain maps, newest first
print("${last["commitId"]} ${last["cause"]["why"]}"); // 2 Published
print("${last["changes"][0]["before"]["status"]} ${last["changes"][0]["after"]["status"]}"); // open done

final u = await db.undo(UndoQuery(2, cause: cause("Not published yet"))); // undoes only commit 2, as a new commit
print("${u.isSuccess} ${u.commitId}"); // true 4 (createIndex was commit 3)
```

- `HistoryQuery({target, itemNode, text, who, since, until, serial, commitId, beforeCommit, oldestFirst = false, withChanges = false,
  maxChanges = 20, limit})`.
  `text` searches the words of `what`, `why`, `from` and `context` (all words are required, up to 1000 characters).
  `itemNode` also finds deleted items. For the next page, pass the last `commitId` as `beforeCommit` while `hasMore` is true
  (with `oldestFirst: true`, it returns the commits after that one).
- `undo` compares field by field. If something was changed again later, it changes nothing and returns `isSuccess` false
  with `errorMessage` and `conflicts`; `skipConflicts: true` undoes only the rest.
  A transaction is undone as a whole, so put changes that belong together in one transaction.
- `db.lastChange("tasks", node)` returns the last commit that changed the only matching item, or null.
- `db.history(start: ..., end: ..., limit: ...)` returns a list of `HistoryEntry` from the oldest. Pass `limit`.
- `HistoryQuery` and `UndoQuery` cannot be put in a `DryRunQuery` and do not work on the in-memory version
  (`Unsupported query class`).
- The history contains old and deleted values. So with `collectionPermissions`, `executeQueryObject`, `searchHistory` and `undo`
  refuse them unless you also pass `allowHistory: true`. Do so only for users who may see them.

## Backup, restore and deleting old values

```dart
await db.backup("backups/today"); // works while in use; the copy can be opened as a database
await db.restoreTo("restored/before", commitId: 1); // or time: <DateTime>; this database is not changed
final past = await DeltaTraceDiskDatabase.open("restored/before");
final old = await past.executeQuery<Map<String, dynamic>>(RawQueryBuilder.getAll(target: "tasks").build());
print(old.result.first["status"]); // open
await past.close();

final sp = await db.createSavepoint();
await db.purgeHistory(keepFrom: sp); // delete the history before the savepoint
await db.purgeHistory(); // delete all history, and old values from the files
print(await db.verify()); // []
await db.close();
```

- The destination must not exist or must be empty. Never copy the directory of an open database with other tools.
- The history grows until it is purged. For long use, regularly make a savepoint and purge the history before it.
- **Nothing is encrypted by default** (see below), and deleted or masked values remain in the history. To erase personal data, delete or mask it with a query
  and then call `purgeHistory()` without arguments. Backups made earlier still contain it.
  Do not put backups or restored copies in shared directories such as `/tmp`.

## Encryption

From 0.11.3+1, pass `encode` and `decode` (both `Uint8List Function(Uint8List)`) to `open` to convert all files:
`DeltaTraceDiskDatabase.open(path, encode: encrypt, decode: decrypt)`.

- Copy the AES-GCM functions for `webcrypto` (Dart 3.13.3 or later) from
  https://github.com/MasahideMori-SimpleAppli/delta_trace_db_disk/blob/main/encryption_example/lib/aes_gcm.dart .
  The functions must be synchronous, although `webcrypto` returns futures; that file shows how to call it.
  Do not use `pointycastle` for this: it is too slow.
- Specify both every time. Without them or with a wrong key, opening throws `DecodeException` and changes nothing.
- An existing database cannot be converted in place. Move the contents to a new one with `importDict` (without its history).
- Backups and restored databases are also encrypted, but `exportFile` writes plain JSON.
- If the key is lost, the database and its backups cannot be opened. Do not write the key in the source code;
  in Flutter, keep it with a package such as `flutter_secure_storage`.
- The functions are copied to other isolates, so they must not capture objects that cannot be sent, such as a `State` or a `BuildContext`.
