# MM2 Tutorial - Reachability
*By Anneline Daggelinckx*

[Reachability](https://en.wikipedia.org/wiki/Reachability) is the task of determining which elements can be reached from an initial set by repeatedly applying a given relation.
In this tutorial, we will explore various types of reachability tasks and demonstrate how to encode them in MM2.

Each example covers the goal and desired result, introduces the data, builds code stepwise, and walks through an execution trace showing how each statement affects the space.

At the end of each part, you’ll also find a few exercises to try on your own.

If any part of the code is unclear, it can be helpful to start with the execution trace: seeing how the space evolves often makes the intention of the rules easier to understand.


## Part 4 - Tracking Paths
In the previous parts, we learned how to compute reachability using fixed relationships, patterns, and cost constraints.
In this part, we extend that approach: instead of only determining *what* is reachable, we also record *how* it was reached by storing the path of actions taken.

In our example, we will use a labeled transition system that connects states of the world with actions between them. Our goal is to find all reachable states of the world, and keeping track of what actions were taken to get there.
 
The solution is similar to the ancestor example in Part 1, where we followed fixed relations, but now we additionally keep track of the action trace.


### Data - Blocksworld
The data for this example is the Blocksworld planning domain. Blocksworld is a classical planning domain often used to benchmark planning algorithms.
It consists of a set of blocks on a table, and a robot arm that can pick up blocks, put them back on the table, or stack and unstack them. The robot arm can hold one block at a time. 

To create a transition system for Blocksworld, we will start from the PDDL description of Blocksworld, convert this PDDL domain to MM2, build a transition system using MM2, and use that for the tutorial.

If you are only interested in the reachability part, skip ahead to the Final Data section. 

#### PDDL description
The specific workings of the Blocksworld domain are described in the PDDL language, which specifies predicates, actions, and pre- and postconditions of those actions.

The domain is generic: it defines the rules of the world but not the specific blocks.

Blocksworld uses the following predicates:
- `on-table($x)`: block x is on the table
- `clear($x)`: there is no block on top of block x
- `on($x $y)`: block x is on top of block y
- `holding($x)`: the robot arm is holding block x

These predicates will be used to define states. A state consists of the set of predicates that are true in that state; all others are assumed to be false. 

There are four actions. 
- `pickup($x)`: the robot picks `$x` up from the table
- `putdown($x)`: the robot puts `$x` on the table
- `stack($x $y)`: the robot stacks block `$x` on top of block `$y`
- `unstack($x $y)`: block `$x` is on top of block `$y`, and the robot unstacks them, picking up `$x`.

Each action has 
- preconditions: what must be true in order to execute the action
- positive effects: what will become true after executing the action
- negative effects: what will become false after executing the action

To explain the preconditions and effects of an action, let's look at the action `stack($x $y)`, which means that the robot will stack a block `$x` on a block `$y`.
Preconditions: `stack($x $y)` requires:
- `holding($x)`
- `clear($y)` 

After executing it:
- `arm-empty`, `on($x $y)` and `clear($x)` become true (positive effects)
- `clear($y)` and `holding($x)` become false (negative effects)

The full PDDL description is available here:
https://github.com/gerryai/PDDL4J/blob/master/pddl/blockworld/blocksworld.pddl

```pddl
(define (domain blocksworld)
(:requirements :strips :equality)
(:predicates (clear ?x)
             (on-table ?x)
             (arm-empty)
             (holding ?x)
             (on ?x ?y))

(:action pickup
  :parameters (?ob)
  :precondition (and (clear ?ob) (on-table ?ob) (arm-empty))
  :effect (and (holding ?ob) (not (clear ?ob)) (not (on-table ?ob)) 
               (not (arm-empty))))

(:action putdown
  :parameters  (?ob)
  :precondition (and (holding ?ob))
  :effect (and (clear ?ob) (arm-empty) (on-table ?ob) 
               (not (holding ?ob))))

(:action stack
  :parameters  (?ob ?underob)
  :precondition (and  (clear ?underob) (holding ?ob))
  :effect (and (arm-empty) (clear ?ob) (on ?ob ?underob)
               (not (clear ?underob)) (not (holding ?ob))))

(:action unstack
  :parameters  (?ob ?underob)
  :precondition (and (on ?ob ?underob) (clear ?ob) (arm-empty))
  :effect (and (holding ?ob) (clear ?underob)
               (not (on ?ob ?underob)) (not (clear ?ob)) (not (arm-empty)))))

```



To build a transition system, we must define concrete objects and an initial state. For example, with two blocks A and B, and an initial state where all blocks are on the table, we have the following true propositions in our initial state:
- `ontable(A)`
- `ontable(B)`
- `clear(A)`
- `clear(B)`
- `handempty`

From this state, the preconditions for `pickup(A)` are satisfied.
To compute the next state, we:
- add the positive effects of pickup(A), and
- remove its negative effects.

The resulting set of propositions defines the successor state.

### PDDL to MM2
UNDER CONSTRUCTION

### Building the transition system
UNDER CONSTRUCTION

### Final data


```common lisp
; states
(eval 1 (ontable(A))) (eval 1 (ontable(B))) (eval 1 (ontable(C))) (eval 1 (clear(A))) (eval 1 (clear(B))) (eval 1 (clear(C))) (eval 1 (handEmpty))
(eval 2 (holding(A))) (eval 2 (ontable(B))) (eval 2 (ontable(C))) (eval 2 (clear(B))) (eval 2 (clear(C)))
(eval 3 (on(A B))) (eval 3 (ontable(B))) (eval 3 (ontable(C))) (eval 3 (clear(A))) (eval 3 (clear(C))) (eval 3 (handEmpty))
(eval 4 (on(A B))) (eval 4 (ontable(B))) (eval 4 (holding(C))) (eval 4 (clear(A))) 
(eval 5 (ontable(B))) (eval 5 (on(A B))) (eval 5 (on(C A))) (eval 5 (clear(C))) (eval 5 (handEmpty))
(eval 6 (on(A C))) (eval 6 (ontable(C))) (eval 6 (ontable(B))) (eval 6 (clear(A))) (eval 6 (clear(B))) (eval 6 (handEmpty))
(eval 7 (on(A C))) (eval 7 (ontable(C))) (eval 7 (holding(B))) (eval 7 (clear(A))) 
(eval 8 (ontable(C))) (eval 8 (on(A C))) (eval 8 (on(B A))) (eval 8 (clear(B))) (eval 8 (handEmpty))

(eval 9 (holding(B))) (eval 9 (ontable(A))) (eval 9 (ontable(C))) (eval 9 (clear(A))) (eval 9 (clear(C)))
(eval 10 (on(B A))) (eval 10 (ontable(A))) (eval 10 (ontable(C))) (eval 10 (clear(B))) (eval 10 (clear(C))) (eval 10 (handEmpty))
(eval 11 (on(B A))) (eval 11 (ontable(A))) (eval 11 (holding(C))) (eval 11 (clear(B))) 
(eval 12 (ontable(A))) (eval 12 (on(B A))) (eval 12 (on(C B))) (eval 12 (clear(C))) (eval 12 (handEmpty))
(eval 13 (on(B C))) (eval 13 (ontable(C))) (eval 13 (ontable(A))) (eval 13 (clear(B))) (eval 13 (clear(A))) (eval 13 (handEmpty))
(eval 14 (on(B C))) (eval 14 (ontable(C))) (eval 14 (holding(A))) (eval 14 (clear(B))) 
(eval 15 (ontable(C))) (eval 15 (on(B C))) (eval 15 (on(A B))) (eval 15 (clear(A))) (eval 15 (handEmpty))

(eval 16 (holding(C))) (eval 16 (ontable(A))) (eval 16 (ontable(B))) (eval 16 (clear(A))) (eval 16 (clear(B)))
(eval 17 (on(C A))) (eval 17 (ontable(A))) (eval 17 (ontable(B))) (eval 17 (clear(C))) (eval 17 (clear(B))) (eval 17 (handEmpty))
(eval 18 (on(C A))) (eval 18 (ontable(A))) (eval 18 (holding(B))) (eval 18 (clear(C))) 
(eval 19 (ontable(A))) (eval 19 (on(C A))) (eval 19 (on(B C))) (eval 19 (clear(B))) (eval 19 (handEmpty))
(eval 20 (on(C B))) (eval 20 (ontable(B))) (eval 20 (ontable(A))) (eval 20 (clear(C))) (eval 20 (clear(A))) (eval 20 (handEmpty))
(eval 21 (on(C B))) (eval 21 (ontable(B))) (eval 21 (holding(A))) (eval 21 (clear(C))) 
(eval 22 (ontable(B))) (eval 22 (on(C B))) (eval 22 (on(A C))) (eval 22 (clear(A))) (eval 22 (handEmpty))


; Transitions
(t 1 2 (pickup(A))) (t 1 9 (pickup(B))) (t 1 16 (pickup(C)))
(t 2 1 (putdown(A))) (t 2 3 (stack(A B))) (t 2 6 (stack(A C)))
(t 3 2 (unstack(A B))) (t 3 4 (pickup(C)))
(t 4 3 (putdown(C))) (t 4 5 (stack(C A)))
(t 5 4 (unstack(C A)))
(t 6 2 (unstack(A C))) (t 6 7 (pickup(B)))
(t 7 6 (putdown(B))) (t 7 8 (stack(B A)))
(t 8 7 (unstack(B A)))
(t 9 1 (putdown(B))) (t 9 10 (stack(B A))) (t 9 13 (stack(B C)))
(t 10 9 (unstack(B A))) (t 10 11 (pickup(C)))
(t 11 10 (putdown(C))) (t 11 12 (stack(C B)))
(t 12 11 (unstack(C B)))
(t 13 9 (unstack(B C))) (t 13 14 (pickup(A)))
(t 14 13 (putdown(A))) (t 14 15 (stack(A B)))
(t 15 14 (unstack(A B)))
(t 16 1 (putdown(C))) (t 16 17 (stack(C A))) (t 16 20 (stack(C B)))
(t 17 16 (unstack(C A))) (t 17 18 (pickup(B)))
(t 18 17 (putdown(B))) (t 18 19 (stack(B C)))
(t 19 18 (unstack(B C)))
(t 20 16 (unstack(C B))) (t 20 21 (pickup(A)))
(t 21 20 (putdown(A))) (t 21 22 (stack(A C)))
(t 22 21 (unstack(A C)))
```

### Code build-up
The goal is to find all reachable states, starting from a certain initial state, and keeping the trail of actions used to reach that state. 

We will first define an initial state. Let us pick e.g. state 1, where all three blocks are lying on the table.
```common lisp
(init 1)
```

Next, we will engineer what we want our paths to look like. First of all, we want to express what states are reachable, and it can be also nice to know in what number of steps.
Let's say we define statements:
`
(reachable $pathlength $s $t)
`
to say that there is a path from state `$s` to state `$t` of length `$pathlength`. 
The pathlength will also be used to monitor the iterative process, keeping track of what the lastly added paths are.

Next, we also want to keep the actions used to form the path. Let's make statements of `(step $i (path $s $t $pathidentifier) $a)` which say that for a path from `$s` to `$t` with identifier `$pathidentifier`, the `$i`th action taken is `$a`.
The reason we need a path identifier is that, even if we allow only for the shortest path from `$s` to `$t`, there might be multiple paths with the same length.
To be sure not to mix these paths up, we give every path a unique identifier. 
We will let this identifier be the trace of actions taken. 

We can now write code to get that output.

We start by marking all states reachable from the initial state as reachable. 
Since our goal is to find only the shortest path(s) to any reachable state, we also keep track of the visited states. 
We will use this as our **stop criterion**.

```common lisp
(exec (0 1) (, (init $s) (t $s $t $a))
            (, (reachable Z $s $t)
                (step Z (path $s $t ($a)) $a)   ; <--- use action as path identifier
                (visited $s) (visited $t)))
```

Now we have our initial statements in place, we want to start the iterative process. 
For every path of the previous iteration, we see whether there is a new reachable state one step further away.
To only include paths to unvisited states, what we do is we add the new paths to all reachable states, and remove the ones we already visited.
A first step of the iteration process looks like this:

```common lisp
(exec (1 0) (, (reachable Z $s $t) (t $t $u $a)     ; <--- Add one step to the paths of the last iteration
               (step $i (path $s $t $pa) $a2) 
               (visited $v))
            (O (+ (reachable (S Z) $s $u))
               (- (reachable (S Z) $s $v))          ; <--- remove if $u was already visited
               (+ (step $i (path $s $u ($a $pa)) $a2))
               (- (step $i (path $s $v ($a $pa)) $a2))
               (+ (step (S Z) (path $s $u ($a $pa)) $a))
               (- (step (S Z) (path $s $v ($a $pa)) $a))
               (+ (visited $u))))
```

To make the process iterative, we will, similar to the examples in the previous parts of this reachability tutorial, let the execution statement add itself to the space.

```common lisp
(exec (1 Z) (, (exec (1 $l) $ps $ts)
               (reachable $l $s $t) (t $t $u $a)
               (step $i (path $s $t $pa) $a2) 
               (visited $v))
            (O (+ (exec (1 (S $l)) $ps $ts))
               (+ (reachable (S $l) $s $u))
               (- (reachable (S $l) $s $v))
               (+ (step $i (path $s $u ($a $pa)) $a2))
               (- (step $i (path $s $v ($a $pa)) $a2))
               (+ (step (S $l) (path $s $u ($a $pa)) $a))
               (- (step (S $l) (path $s $v ($a $pa)) $a))
               (+ (visited $u))))
```


### Step-By-Step Run-Through

#### Transition system building

#### Reachability
For simplicity, I will leave out the statements that define the transition system.

We start with the whole system:
```common lisp
(init 1)

(exec (0 1) (, (init $s) (t $s $t $a))
            (, (reachable Z $s $t)
        	(step Z (path $s $t ($a)) $a)
        	(visited $s) (visited $t)))



(exec (1 Z) (, (exec (1 $l) $ps $ts)
               (reachable $l $s $t) (t $t $u $a)
               (step $i (path $s $t $pa) $a2) 
               (visited $v))
            (O (+ (exec (1 (S $l)) $ps $ts))
               (+ (reachable (S $l) $s $u))
               (- (reachable (S $l) $s $v))
               (+ (step $i (path $s $u ($a $pa)) $a2))
               (- (step $i (path $s $v ($a $pa)) $a2))
               (+ (step (S $l) (path $s $u ($a $pa)) $a))
               (- (step (S $l) (path $s $v ($a $pa)) $a))
               (+ (visited $u))))
```


`--steps 0` runs `exec (0 1)`.

```common lisp
(init 1)
(visited 1)
(visited 2)
(visited 9)
(visited 16)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)


(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))

(exec (1 Z) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))
```

So, we see that states 2, 9 and 16 are reachable in one step, each by picking up one of the blocks. 
Next, the iterative execution statement will fire. 

`--steps 1`
```common lisp
(init 1)

(visited 1)
(visited 2)
(visited 3)
(visited 6)
(visited 9)
(visited 10)
(visited 13)
(visited 16)
(visited 17)
(visited 20)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)

(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))

(exec (1 (S Z)) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))
```

We see that states 3, 6, 10, 13, 17, and 20 are reachable within two steps from state 1. 
We can check how we reached e.g. state 3. For the path from 1 to 3 we have:
- `(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))`
- `(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))`

Which tells us we can reach state 3 from state 1 by first picking up block A, and then stacking block A on block B.
We see that the execution statement is added to the space again, adding one to the Peano number iteration counter. 

`--steps 2`
```common lisp
(init 1)
(visited 1)
(visited 2)
(visited 3)
(visited 4)
(visited 6)
(visited 7)
(visited 9)
(visited 10)
(visited 11)
(visited 13)
(visited 14)
(visited 16)
(visited 17)
(visited 18)
(visited 20)
(visited 21)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)
(reachable (S (S Z)) 1 4)
(reachable (S (S Z)) 1 7)
(reachable (S (S Z)) 1 11)
(reachable (S (S Z)) 1 14)
(reachable (S (S Z)) 1 18)
(reachable (S (S Z)) 1 21)

(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))
(step Z (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (A)))
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step Z (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))
(step (S Z) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (stack (A B)))
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))
(step (S Z) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (stack (C B)))
(step (S (S Z)) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (C)))
(step (S (S Z)) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (B)))
(step (S (S Z)) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (C)))
(step (S (S Z)) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (A)))
(step (S (S Z)) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (B)))
(step (S (S Z)) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (A)))

(exec (1 (S (S Z))) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))

```

We see that now, the paths of length 3 are added. 

`--steps 3`

```common lisp
(init 1)
(visited 1)
(visited 2)
(visited 3)
(visited 4)
(visited 5)
(visited 6)
(visited 7)
(visited 8)
(visited 9)
(visited 10)
(visited 11)
(visited 12)
(visited 13)
(visited 14)
(visited 15)
(visited 16)
(visited 17)
(visited 18)
(visited 19)
(visited 20)
(visited 21)
(visited 22)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)
(reachable (S (S Z)) 1 4)
(reachable (S (S Z)) 1 7)
(reachable (S (S Z)) 1 11)
(reachable (S (S Z)) 1 14)
(reachable (S (S Z)) 1 18)
(reachable (S (S Z)) 1 21)
(reachable (S (S (S Z))) 1 5)
(reachable (S (S (S Z))) 1 8)
(reachable (S (S (S Z))) 1 12)
(reachable (S (S (S Z))) 1 15)
(reachable (S (S (S Z))) 1 19)
(reachable (S (S (S Z))) 1 22)


(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))
(step Z (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (A)))
(step Z (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (A)))
(step Z (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (B)))
(step Z (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (B)))
(step Z (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (C)))
(step Z (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step Z (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (C)))
(step Z (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))
(step (S Z) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (stack (A B)))
(step (S Z) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (A B)))
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (stack (A C)))
(step (S Z) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (stack (B A)))
(step (S Z) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (stack (B C)))
(step (S Z) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (stack (C A)))
(step (S Z) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))
(step (S Z) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (stack (C B)))
(step (S Z) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (C B)))
(step (S (S Z)) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (C)))
(step (S (S Z)) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (C)))
(step (S (S Z)) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (B)))
(step (S (S Z)) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (B)))
(step (S (S Z)) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (C)))
(step (S (S Z)) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (C)))
(step (S (S Z)) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (A)))
(step (S (S Z)) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (A)))
(step (S (S Z)) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (B)))
(step (S (S Z)) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (B)))
(step (S (S Z)) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (A)))
(step (S (S Z)) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (A)))
(step (S (S (S Z))) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (C A)))
(step (S (S (S Z))) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (B A)))
(step (S (S (S Z))) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (C B)))
(step (S (S (S Z))) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (A B)))
(step (S (S (S Z))) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (B C)))
(step (S (S (S Z))) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (A C)))

(exec (1 (S (S (S Z)))) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))
```

Again, a new execution statement is added, but we also see that all states are marked as visited now. 
This means that, in the execution statement, all statements that will be added, will also be removed again.
Therefore, in our next step, we will see that there is a new execution statement added with iteration label `(S (S (S (S Z))))`, but no new reachable states. 

`--steps 4`

```common lisp
(init 1)
(visited 1)
(visited 2)
(visited 3)
(visited 4)
(visited 5)
(visited 6)
(visited 7)
(visited 8)
(visited 9)
(visited 10)
(visited 11)
(visited 12)
(visited 13)
(visited 14)
(visited 15)
(visited 16)
(visited 17)
(visited 18)
(visited 19)
(visited 20)
(visited 21)
(visited 22)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)
(reachable (S (S Z)) 1 4)
(reachable (S (S Z)) 1 7)
(reachable (S (S Z)) 1 11)
(reachable (S (S Z)) 1 14)
(reachable (S (S Z)) 1 18)
(reachable (S (S Z)) 1 21)
(reachable (S (S (S Z))) 1 5)
(reachable (S (S (S Z))) 1 8)
(reachable (S (S (S Z))) 1 12)
(reachable (S (S (S Z))) 1 15)
(reachable (S (S (S Z))) 1 19)
(reachable (S (S (S Z))) 1 22)


(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))
(step Z (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (A)))
(step Z (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (A)))
(step Z (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (B)))
(step Z (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (B)))
(step Z (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (C)))
(step Z (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step Z (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (C)))
(step Z (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))
(step (S Z) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (stack (A B)))
(step (S Z) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (A B)))
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (stack (A C)))
(step (S Z) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (stack (B A)))
(step (S Z) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (stack (B C)))
(step (S Z) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (stack (C A)))
(step (S Z) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))
(step (S Z) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (stack (C B)))
(step (S Z) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (C B)))
(step (S (S Z)) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (C)))
(step (S (S Z)) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (C)))
(step (S (S Z)) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (B)))
(step (S (S Z)) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (B)))
(step (S (S Z)) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (C)))
(step (S (S Z)) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (C)))
(step (S (S Z)) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (A)))
(step (S (S Z)) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (A)))
(step (S (S Z)) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (B)))
(step (S (S Z)) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (B)))
(step (S (S Z)) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (A)))
(step (S (S Z)) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (A)))
(step (S (S (S Z))) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (C A)))
(step (S (S (S Z))) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (B A)))
(step (S (S (S Z))) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (C B)))
(step (S (S (S Z))) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (A B)))
(step (S (S (S Z))) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (B C)))
(step (S (S (S Z))) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (A C)))

(exec (1 (S (S (S (S Z))))) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))
```

This new execution statement will not match anymore, since there is no statement of the form `(reachable (S (S (S (S Z)))) $d $e)`. 
Running for one more step will thus end the iterative process, and we are left with all reachable states and the steps to get to them.

`--steps 5`
```common lisp
(init 1)
(visited 1)
(visited 2)
(visited 3)
(visited 4)
(visited 5)
(visited 6)
(visited 7)
(visited 8)
(visited 9)
(visited 10)
(visited 11)
(visited 12)
(visited 13)
(visited 14)
(visited 15)
(visited 16)
(visited 17)
(visited 18)
(visited 19)
(visited 20)
(visited 21)
(visited 22)

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)
(reachable (S (S Z)) 1 4)
(reachable (S (S Z)) 1 7)
(reachable (S (S Z)) 1 11)
(reachable (S (S Z)) 1 14)
(reachable (S (S Z)) 1 18)
(reachable (S (S Z)) 1 21)
(reachable (S (S (S Z))) 1 5)
(reachable (S (S (S Z))) 1 8)
(reachable (S (S (S Z))) 1 12)
(reachable (S (S (S Z))) 1 15)
(reachable (S (S (S Z))) 1 19)
(reachable (S (S (S Z))) 1 22)


(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))
(step Z (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (A)))
(step Z (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (A)))
(step Z (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (B)))
(step Z (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (B)))
(step Z (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (C)))
(step Z (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step Z (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (C)))
(step Z (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))
(step (S Z) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (stack (A B)))
(step (S Z) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (A B)))
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (stack (A C)))
(step (S Z) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (stack (B A)))
(step (S Z) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (stack (B C)))
(step (S Z) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (stack (C A)))
(step (S Z) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))
(step (S Z) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (stack (C B)))
(step (S Z) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (C B)))
(step (S (S Z)) (path 1 4 ((pickup (C)) ((stack (A B)) (pickup (A))))) (pickup (C)))
(step (S (S Z)) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (pickup (C)))
(step (S (S Z)) (path 1 7 ((pickup (B)) ((stack (A C)) (pickup (A))))) (pickup (B)))
(step (S (S Z)) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (pickup (B)))
(step (S (S Z)) (path 1 11 ((pickup (C)) ((stack (B A)) (pickup (B))))) (pickup (C)))
(step (S (S Z)) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (pickup (C)))
(step (S (S Z)) (path 1 14 ((pickup (A)) ((stack (B C)) (pickup (B))))) (pickup (A)))
(step (S (S Z)) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (pickup (A)))
(step (S (S Z)) (path 1 18 ((pickup (B)) ((stack (C A)) (pickup (C))))) (pickup (B)))
(step (S (S Z)) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (pickup (B)))
(step (S (S Z)) (path 1 21 ((pickup (A)) ((stack (C B)) (pickup (C))))) (pickup (A)))
(step (S (S Z)) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (pickup (A)))
(step (S (S (S Z))) (path 1 5 ((stack (C A)) ((pickup (C)) ((stack (A B)) (pickup (A)))))) (stack (C A)))
(step (S (S (S Z))) (path 1 8 ((stack (B A)) ((pickup (B)) ((stack (A C)) (pickup (A)))))) (stack (B A)))
(step (S (S (S Z))) (path 1 12 ((stack (C B)) ((pickup (C)) ((stack (B A)) (pickup (B)))))) (stack (C B)))
(step (S (S (S Z))) (path 1 15 ((stack (A B)) ((pickup (A)) ((stack (B C)) (pickup (B)))))) (stack (A B)))
(step (S (S (S Z))) (path 1 19 ((stack (B C)) ((pickup (B)) ((stack (C A)) (pickup (C)))))) (stack (B C)))
(step (S (S (S Z))) (path 1 22 ((stack (A C)) ((pickup (A)) ((stack (C B)) (pickup (C)))))) (stack (A C)))
```

And we are done!