# @deckyard/jsonpath

[RFC 9535](https://www.rfc-editor.org/rfc/rfc9535) JSONPath queries over
`json.Value`. The whole RFC is covered: name, wildcard, index, slice and
filter selectors, descendant segments, comparisons, `&&` `||` `!`, and the
functions `length`, `count`, `match`, `search` and `value`. Every case of the
official [JSONPath Compliance Test Suite](https://github.com/jsonpath-standard/jsonpath-compliance-test-suite)
passes. Pure computation: no capability, and it runs on `jennifer-tiny`.

## Conventions

Snippets assume the `use` and `import` lines of this example:

```jennifer
use fs;
use io;
use json;
import "@deckyard/jsonpath/" as jsonpath;

def doc as json.Value init json.decode(fs.readString("store.json"));
for (def title in jsonpath.query($doc, "$.store.book[?@.price < 10].title")) {
    io.printf("%s\n", json.asString($title));
}
```

Three functions take a query string:

| Function | Gives |
|---|---|
| `jsonpath.query` | the selected values |
| `jsonpath.paths` | their JSON Pointers, for `json.get`, `json.set` and `json.remove` |
| `jsonpath.normalizedPaths` | their RFC 9535 normalized paths, `$['store']['book'][0]` |

`jsonpath.compile` parses a query once; `jsonpath.find` runs it on a
document and returns all three for each node as a `Match`. Results come in
the order RFC 9535 defines; an object's members in document order.

## Guides

| Page | What it covers |
|---|---|
| [Query syntax](syntax.md) | selectors, filters and functions |
| [Changing what a query found](changing.md) | feeding the found pointers to the `json` writers |
| [Untrusted queries](untrusted.md) | running a query you did not write |
| [Errors](errors.md) | `Error{kind: "jsonpath"}`, and the work cap |

## Requirements

Jennifer 0.29.0 or newer, default or `jennifer-tiny` binary.
