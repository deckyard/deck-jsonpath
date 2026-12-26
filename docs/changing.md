# Changing what a query found

The pointers feed the `json` writers. Removing an array element shifts the
ones after it, and `paths` returns RFC 9535 order, which is not document
order for `$[3,1]` or `$[::-1]` and may repeat a node (`$[1,1]`). So remove
each pointer once, highest array index first and descendants before their
ancestors: pad every index token to 16 digits and sort the keys in reverse.

```jennifer
use lists;
use maps;
use regex;
use strings;

def byKey as map of string to string init {};
for (def ptr in jsonpath.paths($doc, "$..book[?@.price > 10]")) {
    def parts as list of string init [];
    for (def token in strings.split($ptr, "/")) {
        if (regex.matches("^(0|[1-9][0-9]*)$", $token)) {
            $parts[] = strings.replicate("0", 16 - len($token)) + $token;
        } else {
            $parts[] = $token;
        }
    }
    $byKey[strings.join($parts, "/")] = $ptr;
}
for (def key in lists.reverse(lists.sort(maps.keys($byKey)))) {
    $doc = json.remove($doc, $byKey[$key]);
}
```

For a query whose results are in document order without repeats (names,
wildcards, filters, `..`, forward slices), removing from the last pointer to
the first is enough.
