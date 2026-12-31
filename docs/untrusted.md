# Untrusted queries

A query from a user of your program cannot read files, run code or reach
the network: it only selects parts of the document you pass. What it can do
is cost time and memory. The deck bounds both.

- **Nesting.** Parentheses, filters and function calls nest at most
  `MAX_NESTING` (64) levels deep; a deeper query fails in `compile` at once.
  On `jennifer-tiny` the interpreter's call-depth limit stops a query after a
  few levels, with kind `"limit"`.
- **Work.** One run of a query may do at most `Path.maxNodes` nodes of
  work, `MAX_NODES` (2,000,000) by default. Every node a selector produces
  counts, every child a filter tests, every container a descendant segment
  visits and every child it looks at there, scalars too, every name or index
  selector per input node and every step of a singular query in a filter, inside filter subqueries too. The count is
  checked before the work is done: `$[*,*,*,...]` fails before it builds the
  nodes, and nested descendant filters (`$..[?@..[?@..*]]`, whose cost grows
  with the cube of the document depth) fail once their total passes the
  limit. Past it the query fails with `Error{kind: "limit"}`. Lower it
  for untrusted queries:

  ```jennifer
  import "@deckyard/jsonpath/" as jsonpath;

  def p as jsonpath.Path init jsonpath.compile($userQuery);
  $p.maxNodes = 50000;
  def found as list of jsonpath.Match init jsonpath.find($doc, $p);
  ```

  Run time is linear in the nodes counted, so the budget bounds it:
  `$.store.items[*].name` costs about two nodes per item, and
  `$..[?@..[?@..*]]` on a 200-deep array stops at the limit instead of
  running on. The default is generous: a whole-document `$..*` on a large
  file can pass it, as 100,000 records of 5 members do.
- **Repeated subqueries.** A `$` query inside a filter does not depend on the
  node being tested, so it runs once per `find` rather than once per node.
  `$..*[?count($..*) > 1]` costs two walks of the document, not one per node.
  A pattern taken from the document is translated once per run.
- **Regular expressions** run on RE2, which matches in time linear in the
  input: no pattern backtracks catastrophically. Translating an I-Regexp is
  linear in the pattern. RE2 refuses patterns over 32 KiB or 50,000 instructions and
  repeats over 1000; such a valid I-Regexp throws `Error{kind: "jsonpath"}`,
  at `compile` for a literal and while running for one from the document.
- **Queries.** Parsing is linear in the query length. Error messages quote at most 64 code
  points of the query.

Documents are bounded by `json.decode`, which refuses nesting past 1000
levels (64 on `jennifer-tiny`); descendant segments walk with a stack,
never recursion.
