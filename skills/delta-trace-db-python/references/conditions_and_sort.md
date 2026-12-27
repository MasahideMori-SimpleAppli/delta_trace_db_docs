# Conditions and sorting (Python)

## Comparison nodes

All nodes take the field name first. Nested fields use dot notation (`"address.city"`).

| Node | True when |
|---|---|
| `FieldEquals(field, value)` | field == value |
| `FieldNotEquals(field, value)` | field != value |
| `FieldGreaterThan(field, value)` | field > value |
| `FieldGreaterThanOrEqual(field, value)` | field >= value |
| `FieldLessThan(field, value)` | field < value |
| `FieldLessThanOrEqual(field, value)` | field <= value |
| `FieldContains(field, value)` | field (str or list) contains value |
| `FieldIn(field, values)` | field is one of values |
| `FieldNotIn(field, values)` | field is none of values |
| `FieldMatchesRegex(field, pattern)` | field matches the regular expression (reject it in queries from untrusted users; see metadata_and_server.md). Each language uses its own regular expressions: to get the same results in Dart and Python, use `[0-9]` and `[A-Za-z0-9_]` instead of `\d` and `\w`, and avoid `\A`, `(?i)` and named groups |
| `FieldStartsWith(field, value)` | field starts with value |
| `FieldEndsWith(field, value)` | field ends with value |

The six equality / relational nodes accept an optional `v_type` of type `EnumValueType`.
With any type other than `auto_`, both the field value and `value` are converted before comparing,
and a conversion failure makes the node `False` (it never raises).
Strings are **not** converted with `int()` / `float()`: the rules match the Dart version, so `"1_000"`,
`"inf"` and non-ASCII digits are not converted, `int_` accepts `"0x10"` (16), int_ does not convert float or
bool values, and `boolean_` accepts only `"true"` / `"false"`.
`None` / missing fields are never greater or less than anything.
The comparison and sort rules on this page are those of DeltaTraceDB 0.9.0 or later.
Earlier versions gave different results in the Dart and Python versions for strings with `auto_`, lists and booleans.

## Logical nodes

```python
from delta_trace_db import *

node = AndNode([
    FieldGreaterThanOrEqual("age", 20),
    OrNode([FieldEquals("city", "Tokyo"), FieldEquals("city", "Osaka")]),
    NotNode(FieldEquals("banned", True)),
])
print(node.evaluate({"age": 30, "city": "Osaka", "banned": False}))  # True
```

`node.evaluate(dict)` is handy for testing conditions without a database.

## EnumValueType

Member names are written exactly as below (camelCase with a trailing underscore).

| Value | Comparison |
|---|---|
| `auto_` (default) | Values as they are, without conversion. Lists and dicts are equal if their contents are equal. `True` and `1` are different. Numbers can be compared with numbers and strings with strings; for other combinations, greater / less is always false. |
| `datetime_` | Both converted to date-times. The compare value can be a `datetime` or an ISO 8601 string (0.10.0 or later; earlier versions need a `datetime`). Set automatically when the value is a `datetime`. |
| `int_` | Both converted to int. |
| `floatStrict_` | Both converted to float, compared exactly. |
| `floatEpsilon12_` | Float; equal if the difference is below 1e-12. |
| `boolean_` | Both compared as booleans (string form, case-insensitive). |
| `string_` | Both converted to str. Booleans become `"true"` / `"false"`, lists `"[a, 1]"`. `NaN` equals no number (not even itself); search for it with `string_` and `"NaN"`. |
| `stringIgnoreCase_` | Strings, case-insensitive. |
| `decimal_` | Exact decimal comparison by value (`"1.50"` equals `"1.5"`). Set automatically when the value is a `PortableDecimal`. |
| `rational_` | Exact rational comparison; also accepts fractions such as `"1/3"`. Set automatically when the value is a `PortableRational`. |

### Exact numbers: decimal_ and rational_

Use these for money and other values where floating-point error is not acceptable.
They use the `simple-portable-numeric` package, which gives the same results as the Dart version
of DeltaTraceDB. `PortableDecimal`, `PortableRational` and `EnumRoundingMode` can be imported from `delta_trace_db`.

- Only **str** values (plain notation such as `"-12.340"`; no exponent, whitespace or `_`) and
  `PortableDecimal` / `PortableRational` objects are converted.
  For a value in exponent notation, such as `"1.2E-05"` in a CSV file exported from spreadsheet software,
  convert it with `PortableDecimal.parse_lenient` and store its `str()`
  (needs simple-portable-numeric 0.1.0 or later).
- `int`, `float` and `bool` values are treated as conversion failures, both in the database and as the
  node value, because their exactness cannot be guaranteed across systems.
  So store such values as strings, and write `"11"`, not `11`, in conditions.
- Queries using these types need DeltaTraceDB 0.2.0 or later to be read.

```python
price = FieldEquals("price", "1.5", v_type=EnumValueType.decimal_)
print(price.evaluate({"price": "1.50"}))  # True
print(price.evaluate({"price": 1.5}))  # False
tiny = FieldGreaterThan("price", PortableDecimal.parse("0.1"))
print(tiny.v_type.name)  # decimal_
print(tiny.evaluate({"price": "0.10000000000000000001"}))  # True
print(FieldLessThan("r", "1/3", v_type=EnumValueType.rational_).evaluate({"r": "0.333"}))  # True
```

In a data class, keep the value as `PortableDecimal` and save it as a `str` in `to_dict`.
Never write a float into `to_dict` for a field compared with `decimal_`: the item silently stops matching.

```python
from typing import Any, Dict

from file_state_manager import CloneableFile


class Product(CloneableFile):
    def __init__(self, name: str, price: PortableDecimal):
        super().__init__()
        self.name = name
        self.price = price

    @classmethod
    def from_dict(cls, src: Dict[str, Any]) -> "Product":
        return cls(name=src["name"], price=PortableDecimal.parse(src["price"]))

    def to_dict(self) -> Dict[str, Any]:
        return {"name": self.name, "price": self.price.to_string()}  # always a str

    def clone(self) -> "Product":
        return Product.from_dict(self.to_dict())


pdb = DeltaTraceDatabase()
pdb.execute_query(QueryBuilder.add(target="products", add_data=[
    Product(name="pen", price=PortableDecimal.parse("1.50")),
    Product(name="book", price=PortableDecimal.parse("12.00")),
]).build())
cheap = pdb.execute_query(QueryBuilder.search(
    target="products", query_node=FieldLessThan("price", PortableDecimal.parse("10"))).build())
print([f"{p.name}: {p.price}" for p in cheap.convert(Product.from_dict)])  # ['pen: 1.50']
```

### Datetimes

Store datetimes as UTC ISO 8601 strings and use timezone-aware `datetime` values in conditions.

- Only valid ISO 8601 datetimes are converted (e.g. `2025-01-01T09:00:00+09:00`, `2025-01-01T00:00:00Z`,
  `2025-01-01`). Month 13, hour 24, a lowercase `z` and week dates are conversion failures.
- An aware value (`Z` or an offset) and a naive value (no offset) are never compared: the node is
  `False` (even `FieldNotEquals`), so such items are not returned.
- If stored values are naive, pass `naive_utc_offset_minutes` (e.g. `540` for UTC+9): naive values are then
  read as times at UTC + that many minutes.

```python
from datetime import datetime, timezone

after = FieldGreaterThan("createdAt", datetime(2025, 1, 1, tzinfo=timezone.utc))
print(after.evaluate({"createdAt": "2025-06-01T00:00:00+00:00"}))  # True
print(after.evaluate({"createdAt": "2025-06-01T00:00:00"}))  # False
jst = FieldGreaterThan("createdAt", datetime(2025, 1, 1, tzinfo=timezone.utc),
                       v_type=EnumValueType.datetime_, naive_utc_offset_minutes=540)
print(jst.evaluate({"createdAt": "2025-06-01T00:00:00"}))  # True
```

## Sorting

`SingleSort(field, reversed_=False, v_type=EnumValueType.auto_)` sorts by one field
(note the trailing underscore of `reversed_`). `MultiSort([...])` applies several `SingleSort`s in order.

- `None` / missing values go last in ascending order and first in descending order.
- `v_type` converts values before comparing, with the same values as above.
  A value that cannot be converted is treated as `None` (except with `auto_`, which compares values as they
  are and fails the query if they cannot be compared).
- With `datetime_`, a naive value compared with an aware value is treated as `None`, so aware values come first.
  Pass `naive_utc_offset_minutes` to `SingleSort` to sort them together.
- In a `MultiSort`, these rules apply to each `SingleSort`, and `naive_utc_offset_minutes` is set on each `SingleSort`.
- `stringIgnoreCase_` gives case-insensitive alphabetical order.
- Items with equal values keep their original order.
- With `auto_`, `int` and `float` values cannot be sorted together and the query fails without changing anything;
  use `floatStrict_`.
- `int_` and `boolean_` convert more values than in conditions (e.g. `1.9` is sorted as 1, `"yes"` as true).
- Strings that contain emoji may be ordered differently (also in greater / less conditions) from the Dart version.

```python
db = DeltaTraceDatabase()
db.execute_query(RawQueryBuilder.add(target="items", raw_add_data=[
    {"name": "b", "price": "10.5"},
    {"name": "a", "price": "9.99"},
    {"name": "c", "price": "10.50"},
]).build())
sorted_r = db.execute_query(RawQueryBuilder.get_all(target="items", sort_obj=MultiSort([
    SingleSort(field="price", v_type=EnumValueType.decimal_),
    SingleSort(field="name", reversed_=True),
])).build())
print([e["name"] for e in sorted_r.result])  # ['a', 'c', 'b']
```
