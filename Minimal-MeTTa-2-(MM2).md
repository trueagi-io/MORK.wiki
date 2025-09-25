## Operational Semantics

Computation within MM2 takes place via the `exec` construct that has the following structure

```scheme
(exec LOCATION_OF_COMPUTATION PATTERNS [GROUNDS] TEMPLATES)
```

- `LOCATION_OF_COMPUTATION` can be currently understood as a priority (see further details below).
- `PATTERNS` is a comma separated collection of patterns that must be matched.
- `GROUNDS` is an optional argument where further calculation and filtering can be inserted.
- `TEMPLATES` is a comma separated collection of rewriting templates that will be written to the global space.

It looks like the computational loop works as follows: 
1. at each step select the `exec` instruction with the highest priority,
2. pattern match the conjunction of patterns in `PATTERNS`,
3. optionally operate groundings to filter out matches and binding additional variables,
4. write the content of the templates to the global space,
5. consume the `exec` instruction (remove it from the global space).

Note that the `exec` instruction is consumed no matter what, regardless of whether any pattern matched.

### Priority Ranking of Location of Computation Argument

As of now, I only understand the `LOCATION_OF_COMPUTATION` argument as determining the priority of selecting `exec`, but I am also aware that they are potential other usages like controlling parallelism and surely more.  Anyhow, an empirical search seems to indicate that priority is set according to the following rules:

1. Expression has higher priority than symbol. For instance `(exec a ...)` is selected over `(exec (d e f) ...)`.
2. If both are expressions, then the lower arity expression has higher priority. For instance `(exec (a b) ...)` is selected over `(exec (d e f) ...)`.
3. If both are symbol, then shorter symbol has higher priority. For instance `(exec z ...)` will be selected over `(exec ab ...)`.
4. If both are symbols of equal size, then symbol coming earlier in lexicographic order has higher priority. For instance `(exec abc ...)` will be selected over `(exec abz ...)`.