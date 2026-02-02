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
As an example, we will use the [MM2-formatted dataset of the royal families](https://github.com/trueagi-io/metta-examples/blob/main/aunt-kg/royal92_simple.metta). Note that the [preprocessing of this dataset is also done in MM2](https://github.com/trueagi-io/MORK/blob/33ea346af5335755e41d7bb1ab003583be7bc517/python/aunt-kg.py#L24-L40).

#### Data Separation
Since datasets “in the wild” can become large, it is good practice to keep data in separate files from the code itself, unlike in the mock example above. This separation improves readability and makes it easier to maintain both the data and the logic independently.
Before execution, we concatenate the data and code files into a single file. We then execute the merged file as usual.

In our case, you can download the [royal family dataset](https://github.com/trueagi-io/metta-examples/blob/main/aunt-kg/royal92_simple.metta) and save it locally in, for example, `royal92_simple.mm2`.  
We place our code in a separate file, for example, `ReachabilityP1.mm2`.

To run the code with the data, we concatenate both files into a new file, for example, `eval.mm2`. We can merge the files either by manually copying the contents of both files into `eval.mm2`, 
or via the command line using `cat royal92_simple.mm2 ReachabilityPt1Royal.mm2 > eval.mm2`. 
We then execute the resulting `eval.mm2` file.

You can find more information on structuring code and data files in [the MM2 structuring code tutorial](https://github.com/ClarkeRemy/MM2_Structuring_Code/blob/main/structuring_code/structuring_code_02_Basics.md).


#### Dataset Overview

Let’s look at a small sample of the dataset:
```mm2
(hasName "@I1534@" "Edward the_Confessor //")
(hasName "@I1779@" "Edgar the_Peaceful //")
(hasName "@I1532@" "Emma of_Normandy //")
(hasName "@I1533@" "Ethelred_II the_Unready //")
(hasName "@I1530@" "Richard_I the_Fearless of_Normandy//")
(hasName "@I1531@" "Gunnor of_Denmark //")
...
(hasId "Edward the_Confessor //" "@I1534@")
(hasId "Edgar the_Peaceful //" "@I1779@")
(hasId "Emma of_Normandy //" "@I1532@")
(hasId "Ethelred_II the_Unready //" "@I1533@")
(hasId "Richard_I the_Fearless of_Normandy//" "@I1530@")
(hasId "Gunnor of_Denmark //" "@I1531@")
...
(male "@I1534@")
(male "@I1779@")
(male "@I1533@")
(male "@I1530@")
(female "@I1532@")
(female "@I1531@")
...
(parent "@I1779@" "@I1533@")
(parent "@I1533@" "@I1534@")
(parent "@I1530@" "@I1532@")
(parent "@I1532@" "@I1534@")
(parent "@I1531@" "@I1532@")
...
```

Since multiple royals may share the same name, each person is assigned a unique identifier. These identifiers have the form `"@Ixxxx@"`, where the `x` characters represent digits. 
All relationships in the dataset are defined using these identifiers rather than names.

#### Using Our Code

We can use the code developed earlier in this tutorial directly on this new dataset. For example, we can find all ancestors of Edward the Confessor, with identifier `"@I1534@"`.
In this case, our `ReachabilityP1.mm2` file looks as follows:
```
(poi "@I1534@")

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

After concatenating with the data, this gives us the following results:

```mm2
(anscestor "@I1534@" "@I1530@")
(anscestor "@I1534@" "@I1531@")
(anscestor "@I1534@" "@I1532@")
(anscestor "@I1534@" "@I1533@")
(anscestor "@I1534@" "@I1779@")
(anscestor "@I1534@" "@I1780@")
(anscestor "@I1534@" "@I1786@")
(anscestor "@I1534@" "@I1787@")
(anscestor "@I1534@" "@I1792@")
(anscestor "@I1534@" "@I1793@")
(anscestor "@I1534@" "@I1964@")
(anscestor "@I1534@" "@I1965@")
(anscestor "@I1534@" "@I1966@")
(anscestor "@I1534@" "@I1967@")
(anscestor "@I1534@" "@I1973@")
(anscestor "@I1534@" "@I1974@")
```

While the identifier-based output is correct, it is not very readable. 
With minimal changes, we can improve usability by working with names instead of identifiers.

#### Add-on: Names Instead of IDs

We continue to use identifiers rather than names as input. The reason is that multiple people can share the same name, while identifiers uniquely distinguish individuals in the dataset.

In a real-world use case, the typical workflow is first to search the data for a given name. If this name corresponds to multiple identifiers, additional attributes, such as gender, birth date, or other available metadata, are used to disambiguate until a unique person of interest and their corresponding ID are identified.

After computing the ancestor relationships using these identifiers, we use the `hasName` relation to map them back to human-readable names. We keep both the name and the identifier, again because multiple people can share the same name. 

The adjusted code looks as follows:

```mm2
(poi "@I1534@")

(exec (0 0) (, (parent $p $c))
            (, (child $c $p)))

(exec (0 1) (, (poi $c) (child $c $p))
            (, (generation Z $c $p)))
            
(exec (1 Z) (, (exec (1 $l) $ps $ts)
               (generation $l $c $p) (child $p $gp) )
            (, (exec (1 (S $l)) $ps $ts)
               (generation (S $l) $c $gp) ))

(exec (2 0) (, (generation $_ $p $a) (hasName $p $pn) (hasName $a $an)) ; <--- get the name of person and anscestor
            (, (anscestor ($p $pn) ($a $an))))                          ; <--- add the names to the ids                  
                       
```

This code produces results listing the names of Edward the Confessor’s ancestors, making the output easier to interpret.

```mm2
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1530@" "Richard_I the_Fearless of_Normandy//"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1531@" "Gunnor of_Denmark //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1532@" "Emma of_Normandy //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1533@" "Ethelred_II the_Unready //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1779@" "Edgar the_Peaceful //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1780@" "Elfrida  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1786@" "Edmund_I the_Elder //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1787@" "St._Elgiva  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1792@" "Edward the_Elder //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1793@" "Edgiva  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1964@" "Alfred the_Great //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1965@" "Ealhswith  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1966@" "Ethelwulf  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1967@" "Osburh  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1973@" "Egbert  //"))
(anscestor ("@I1534@" "Edward the_Confessor //") ("@I1974@" "Redburh  //"))
```



### Exercises
1. **Find all people who are `related` to a given person or set of people.**  
   Use reachability (or your own definition of “related”) to explore the family tree beyond direct ancestral lines.

2. **Use the `ancestor` information computed in this tutorial to detect whether the family contains cases of `incest`. 
Test your code on the [royal family data](https://github.com/trueagi-io/metta-examples/blob/main/aunt-kg/royal92_simple.metta).**  
   Hint: you can use the `related` relation from the previous excercise.

3. **Compute the Ancestral Contribution Score (ACS) of a given person.**  
   The ACS represents the genetic contribution of each ancestor, weighted by their generational distance.  
   For a person at generation *n*, the contribution is approximately:  
   ``ACS ~ |generation_n| * 1/2^n``  
   Implement a rule that sums these contributions across all generations.

## [Part 2 - reachable set via patterns](https://github.com/trueagi-io/MORK/wiki/MM2-tutorial:-Reachability-P2)

## [Part 3 - reachable with budget](https://github.com/trueagi-io/MORK/wiki/MM2-tutorial:-Reachability-P3)

## [Part 4 - path to reachable](https://github.com/trueagi-io/MORK/wiki/MM2-tutorial:-Reachability-P4)

## Part 5 - putting it all together [WIP]
