# MM2 Tutorial - Reachability
[Reachability](https://en.wikipedia.org/wiki/Reachability) is the task of determining which elements can be reached from an initial set by repeatedly applying a given relation.
In this tutorial, we will explore several types of reachability tasks, and how to encode them in MM2. 

## Part 1 - Reachable Set via a Fixed Relation (Finding Ancestors)
In this first part, we focus on reachability over a fixed binary relation.
As a running example, we compute all **ancestors** of a set of people in a family tree.

Finding the ancestors of a person naturally produces an iterative process:
start with the person, find their parents, then the parents’ parents, and so on.
In MM2, such iterative processes can be encoded using execution statements that add new execution statements to the space, effectively generating the next iteration.

### Data - the family tree

Consider the following small family tree:
```
;  Fred
;   |
;  Tom x Pam
;   |   \
;  Liz  Bob     Xey x Yip Zac x Whu
;       / \         |         |
;    Ann   Pat     Uru   x   Vic
;           |            |
;          Jim          Ohm
```

In MM2 we represent “\$x is the parent of \$y” using a statement `(parent $x $y)`:

```MM2
(parent Fred Tom)
(parent Tom Bob) (parent Xey Uru)
(parent Pam Bob) (parent Yip Uru)
(parent Tom Liz) (parent Zac Vic)
(parent Bob Ann) (parent Whu Vic)
(parent Bob Pat) (parent Uru Ohm)
(parent Pat Jim) (parent Vic Ohm)
```

### Peano numbers
In our MM2 algorithm, we will keep track of generations. 
Instead of integers, we will use [Peano numbers](https://wiki.haskell.org/Peano_numbers). 
This structure allows us to express arithmetic through pattern matching rather than explicit addition and subtraction, which fits naturally with MM2’s rule‑rewriting model.
Peano numbers encode natural numbers as repeated applications of a successor operator S to zero Z:

```MM2
(peano 0 Z)
(peano 1 (S Z))
(peano 2 (S (S Z)))
(peano 3 (S (S (S Z))))
```
*(Note that it is also possible to implement this using integers and integer operations instead of Peano numbers.)*

### Code
We begin by marking the people whose ancestors we want to compute as our *persons of interest*:
```MM2
(poi Ann)
(poi Vic)
```

From the family trees shown above, we expect the ancestors of Ann and Vic to be:
```MM2
; (ancestor Ann Bob)
; (ancestor Ann Pam)
; (ancestor Ann Tom)
; (ancestor Ann Fred)
; (ancestor Vic Whu)
; (ancestor Vic Zac)
```
Let’s implement this step by step.

#### Step 1: Convert `parent` relations to `child` relations

As a first step, we transpose every parent atom into a child atom.

```MM2
(exec (0 0) (, (parent $p $c))
            (, (child $c $p)))
```
We do this for performance reasons: matching on `(child $c $p)` is much more efficient in large databases than matching on `(parent $p $c)` when `$c` is already, as we will explain in more detail in the next step.

*Sidenote: in MM2, execution statements `exec n`, are executed in the order on `n`. `n` here doesn't have to be a natural number. It can be a character, a word, a list of numbers, ... In this example, we will use tuples, such that (0 0) will be executed before (0, 1), will be executed before (1, Y), and so on.*

#### Step 2: Label the First Generation (Generation 0)

Next we label the parents of each person of interest as generation Z:

```MM2
(exec (0 1) (, (poi $c) (child $c $p))
            (, (generation Z $c $p)))
```
**Why not match on `(parent $p $c)`?**

While `(parent $p $c)` and `(child $c $p)` represent the same relationship, matching on child is dramatically faster for large databases.
Matching `(parent $p $c)` makes MM2 get all parent facts and only afterward filter those matching our persons of interest `(poi $c)`.
Using child lets MM2 jump directly to the entries where a person of interest `$c` appears as a child.


#### Step 3: Iteratively Add Further Generations

Next, we want to iteratively add new generations of ancestors.
To do this, we use an execution rule that **creates the next execution rule** needed for the following iteration.

The rule `exec (1 Z)` first matches with itself.
If it finds that a generation-`$l` ancestor already exists in the space, it:

1. produces the next generation by taking the parents of the ancestors in generation `$l` (resulting in generation `(S $l)`), and  
2. creates a new execution rule `exec (1 (S $l))` to perform the next iteration.

Iteration terminates automatically once no match for `(child $p $gp)` exists, meaning no further generations can be constructed.


```MM2
(exec (1 Z) (, (exec (1 $l) $ps $ts)
               (generation $l $c $p) (child $p $gp) )
            (, (exec (1 (S $l)) $ps $ts)
               (generation (S $l) $c $gp) ))
```

#### Step 4: Collect All Ancestors
Once all generations have been computed, we combine them into the final `ancestor` relation:
```MM2
(exec (2 0) (, (generation $_ $p $a))
            (, (anscestor $p $a)))
```
### Step by step runtrough
#### Step 0: Initial space
We start with our initial space:
```
(poi Ann)
(poi Vic)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Fred Tom)
(parent Tom Liz)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)

(exec (0 0) (, (parent $p $c))
            (, (child $c $p)))

(exec (0 1) (, (poi $c) (child $c $p))
            (, (generation Z $c $p)))
            
(exec (1 Z) (, (exec (1 $l) $ps $ts)
               (generation $l $c $p) (child $p $gp) )
            (, (exec (1 (S $l)) $ps $ts)
               (generation (S $l) $c $gp) ))

(exec (2 0) (, (generation $_ $p $a))
            (, (anscestor $p $a)))
```
#### Step 1 & 2

After executing `exec (0 0)` and `exec (0 1)`, the space contains child relations and the first generation of ancestors.

```MM2
(poi Ann)
(poi Vic)

(child Ann Bob)
(child Bob Pam)
(child Bob Tom)
(child Jim Pat)
(child Liz Tom)
(child Ohm Uru)
(child Ohm Vic)
(child Pat Bob)
(child Tom Fred)
(child Uru Xey)
(child Uru Yip)
(child Vic Whu)
(child Vic Zac)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Tom Liz)
(parent Fred Tom)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)

(exec (1 Z) (, (exec (1 $a) $b $c) (generation $a $d $e) (child $e $f)) (, (exec (1 (S $a)) $b $c) (generation (S $a) $d $f)))
(exec (2 0) (, (generation $a $b $c)) (, (anscestor $b $c)))

(generation Z Ann Bob)
(generation Z Vic Whu)
(generation Z Vic Zac)
```
#### Step 3: Iteratively Add Further Generations
Next, the execution statement `exec (1 Z)` is executed. It locates all ancestors from the previous generation `Z` (Bob, Why and Zac) and labels their parents (Pam and Tom) as belonging to the next generation.  
After doing so, it adds a new execution statement, `exec (1 (S Z))`, to the space, which will handle the next iteration.

```MM2
(poi Ann)
(poi Vic)

(child Ann Bob)
(child Bob Pam)
(child Bob Tom)
(child Jim Pat)
(child Liz Tom)
(child Ohm Uru)
(child Ohm Vic)
(child Pat Bob)
(child Tom Fred)
(child Uru Xey)
(child Uru Yip)
(child Vic Whu)
(child Vic Zac)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Tom Liz)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)
(parent Fred Tom)

(exec (1 (S Z)) (, (exec (1 $a) $b $c) (generation $a $d $e) (child $e $f)) (, (exec (1 (S $a)) $b $c) (generation (S $a) $d $f)))
(exec (2 0) (, (generation $a $b $c)) (, (anscestor $b $c)))

(generation (S Z) Ann Pam)
(generation (S Z) Ann Tom)
(generation Z Ann Bob)
(generation Z Vic Whu)
(generation Z Vic Zac)

```

In the next iteration, the newly created execution statement `exec (1 (S Z))` is executed. Just like in the previous step, it takes the parents of the ancestors from the previous generation, adds them as the next generation, and then produces the next execution statement to continue the process.
```MM2
(poi Ann)
(poi Vic)

(child Ann Bob)
(child Bob Pam)
(child Bob Tom)
(child Jim Pat)
(child Liz Tom)
(child Ohm Uru)
(child Ohm Vic)
(child Pat Bob)
(child Tom Fred)
(child Uru Xey)
(child Uru Yip)
(child Vic Whu)
(child Vic Zac)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Tom Liz)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)
(parent Fred Tom)

(exec (1 (S (S Z))) (, (exec (1 $a) $b $c) (generation $a $d $e) (child $e $f)) (, (exec (1 (S $a)) $b $c) (generation (S $a) $d $f)))
(exec (2 0) (, (generation $a $b $c)) (, (anscestor $b $c)))

(generation (S (S Z)) Ann Fred)
(generation (S Z) Ann Pam)
(generation (S Z) Ann Tom)
(generation Z Ann Bob)
(generation Z Vic Whu)
(generation Z Vic Zac)

```

When executing `exec (1 (S (S Z)))`, we see that the only second-generation ancestor is Fred, so Fred is bound to `$e` in the rule.  
Since Fred has no parents in our database, the pattern `(child $e $f)` fails to match anything in the space.  
As a result, the execution rule does not fire: no new generation is produced, and no new execution statement is added.  

Without a new execution statement, the iterative process has reached its end.


```MM2
(poi Ann)
(poi Vic)

(child Ann Bob)
(child Bob Pam)
(child Bob Tom)
(child Jim Pat)
(child Liz Tom)
(child Ohm Uru)
(child Ohm Vic)
(child Pat Bob)
(child Tom Fred)
(child Uru Xey)
(child Uru Yip)
(child Vic Whu)
(child Vic Zac)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Tom Liz)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)
(parent Fred Tom)

(exec (2 0) (, (generation $a $b $c)) (, (anscestor $b $c)))

(generation (S (S Z)) Ann Fred)
(generation (S Z) Ann Pam)
(generation (S Z) Ann Tom)
(generation Z Ann Bob)
(generation Z Vic Whu)
(generation Z Vic Zac)

```
#### Step 4: Collect All Ancestors
Finally, `exec (2 0)` runs, producing the expected ancestor relations:
```MM2
(poi Ann)
(poi Vic)

(child Ann Bob)
(child Bob Pam)
(child Bob Tom)
(child Jim Pat)
(child Liz Tom)
(child Ohm Uru)
(child Ohm Vic)
(child Pat Bob)
(child Tom Fred)
(child Uru Xey)
(child Uru Yip)
(child Vic Whu)
(child Vic Zac)

(parent Bob Ann)
(parent Bob Pat)
(parent Pam Bob)
(parent Pat Jim)
(parent Tom Bob)
(parent Tom Liz)
(parent Uru Ohm)
(parent Vic Ohm)
(parent Whu Vic)
(parent Xey Uru)
(parent Yip Uru)
(parent Zac Vic)
(parent Fred Tom)

(anscestor Ann Bob)
(anscestor Ann Pam)
(anscestor Ann Tom)
(anscestor Ann Fred)
(anscestor Vic Whu)
(anscestor Vic Zac)

(generation (S (S Z)) Ann Fred)
(generation (S Z) Ann Pam)
(generation (S Z) Ann Tom)
(generation Z Ann Bob)
(generation Z Vic Whu)
(generation Z Vic Zac)

```

### Larger databases
The same algorithm works on larger family trees.
For example, you can try the [MM2-formatted dataset of the British royal family](https://github.com/trueagi-io/metta-examples/blob/main/aunt-kg/royal92_simple.metta).


### Exercises
1. **Find all people who are `related` to a given person or set of people.**  
   Use reachability (or your own definition of “related”) to explore the family tree beyond direct ancestral lines.

2. **Use the `ancestor` information computed in this tutorial to detect whether the family contains cases of `incest`.**  
   Hint: you can use the `related` relation from the previous excercise.

3. **Compute the Ancestral Contribution Score (ACS) of a given person.**  
   The ACS represents the genetic contribution of each ancestor, weighted by their generational distance.  
   For a person at generation *n*, the contribution is approximately:  
   ``ACS ~ |generation_n| * 1/2^n``  
   Implement a rule that sums these contributions across all generations.

## [Part 2 - reachable set via patterns](https://github.com/trueagi-io/MORK/wiki/MM2-tutorial:-Reachability-P2)

## [Part 3 - reachable with budget](https://github.com/trueagi-io/MORK/wiki/MM2-tutorial:-Reachability-P3)

## Part 4 - path to reachable [WIP]

## Part 5 - putting it all together [WIP]
