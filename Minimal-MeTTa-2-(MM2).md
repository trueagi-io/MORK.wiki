## Operational Semantics

Computation within MM2 takes place via the `exec` construct that has the following structure

```scheme
(exec LOCATION_OF_COMPUTATION PATTERNS [GROUNDS] TEMPLATES)
```

- `LOCATION_OF_COMPUTATION` can be currently understood as a priority (see further details below).
- `PATTERNS` is a comma separated collection of patterns that must be matched.
- `GROUNDS` is an optional argument where further calculation and filtering can happen.
- `TEMPLATES` is a comma separated collection of rewriting templates that will be written to the global space.

It looks like the computational loop works as follows: 
1. At each step select the `exec` instruction with the highest priority.
2. Pattern match the conjunction of patterns in `PATTERNS`.
3. Optionally operate groundings to filter out matches and binding additional variables.
4. Write the content of the templates to the global space.
5. Consume the `exec` instruction (remove it from the global space).

Note that the `exec` instruction is consumed no matter what, regardless of whether any pattern matched.

### Priority Ranking of Location of Computation Argument

Among possibly other usages `LOCATION_OF_COMPUTATION` is used to determining the priority of selecting `exec` among a multitude.  An empirical search seems to indicate that priority is set according to the following rules:

- Expression has higher priority than symbol. For instance `(exec (d e f) ...)` is selected over `(exec a ...)`.
- If both are expressions, then the lower arity expression has higher priority. For instance `(exec (a b) ...)` is selected over `(exec (d e f) ...)`.
- If both are symbol, then shorter symbol has higher priority. For instance `(exec z ...)` will be selected over `(exec ab ...)`.
- If both are symbols of equal size, then symbol coming earlier in lexicographic order has higher priority. For instance `(exec abc ...)` will be selected over `(exec abz ...)`.
- Individual characters are ordered according to [ASCII codes](https://www.ascii-code.com/).  For instance `(exec 1 ...)` is selected over `(exec A ...)` which is selected over `(exec a ...)`.
- If all priorities are equal, then MM2 will pick up one of them according to some arbitrary (but not random) order determined by the content of `exec` instructions.

### Backend (where the MM2 code lives)

This is rust, but it's the canonical source with respect to understanding behavior:

1. Inside the file https://github.com/trueagi-io/MORK/blob/main/kernel/src/main.rs any constructor (const) or function (fn) with mm2 in the name is relevant. There are also a number of comments containing the string `MM2` which could possibly be helpful.

2. Also, there's one other file with 2 relevant functions. As of 2025.09.25, they are located just below https://github.com/trueagi-io/MORK/blob/728e83e3d396ed409be0124167034b43652d68e6/kernel/src/space.rs#L1306 extending to line 1357 -- in case modifications are made to shift those line numbers, the 2 functions are: `pub fn interpret(&mut self, rt: Expr)` and `pub fn metta_calculus(&mut self, steps: usize) -> usize`.