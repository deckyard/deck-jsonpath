# Errors

Every failure is `Error{kind: "jsonpath"}`, except a query past its work
budget (`maxNodes`), and on `jennifer-tiny` a query nested past the
interpreter's call-depth limit, which are kind `"limit"`. A query that is not valid RFC
9535 fails in `compile`, `query`, `paths` and `normalizedPaths` with the
reason and the position:

```
jsonpath: only a singular query can be compared at position 10 of "$[?@.* == 1]"
```

That includes the type rules of RFC 9535 section 2.4.3: an unknown function,
a wrong argument count, a query that can select several nodes where one
value is needed, a function returning a value used as a test. `isValid` asks
without throwing. So does a literal `match` / `search` pattern that RE2
cannot compile ([Query syntax](syntax.md#functions)).

A valid query fails on a document only when it needs more work than its
node limit ([Untrusted queries](untrusted.md)) or when a pattern taken from
the document cannot be compiled by RE2. A selector that does not apply (a
name on an array, an index past the end) selects nothing.

Error messages quote at most 64 code points of the query, around the error
position, so a long query from a user does not produce a long message.
