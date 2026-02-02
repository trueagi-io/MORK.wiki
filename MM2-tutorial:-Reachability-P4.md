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
- `hand-empty`: the robot arm is not holding anything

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

### Final data (generated in MM2)

We generate the transition system by translating the Blocksworld PDDL domain to MM2 and enumerating all applicable actions from each state. 
A worked example of this translation and generation process is available in the [Transition System example](https://github.com/trueagi-io/MORK/wiki/MM2-Example:-Transition-System.md)

For this tutorial we use the instance with three blocks `A`, `B`, and `C`. For readability, we replace hash-based state identifiers with integers.

Below is the resulting transition-system data.
```common lisp
; states
(state 1 (ontable(A))) (state 1 (ontable(B))) (state 1 (ontable(C))) (state 1 (clear(A))) (state 1 (clear(B))) (state 1 (clear(C))) (state 1 (handEmpty))
(state 2 (holding(A))) (state 2 (ontable(B))) (state 2 (ontable(C))) (state 2 (clear(B))) (state 2 (clear(C)))
(state 3 (on(A B))) (state 3 (ontable(B))) (state 3 (ontable(C))) (state 3 (clear(A))) (state 3 (clear(C))) (state 3 (handEmpty))
(state 4 (on(A B))) (state 4 (ontable(B))) (state 4 (holding(C))) (state 4 (clear(A))) 
(state 5 (ontable(B))) (state 5 (on(A B))) (state 5 (on(C A))) (state 5 (clear(C))) (state 5 (handEmpty))
(state 6 (on(A C))) (state 6 (ontable(C))) (state 6 (ontable(B))) (state 6 (clear(A))) (state 6 (clear(B))) (state 6 (handEmpty))
(state 7 (on(A C))) (state 7 (ontable(C))) (state 7 (holding(B))) (state 7 (clear(A))) 
(state 8 (ontable(C))) (state 8 (on(A C))) (state 8 (on(B A))) (state 8 (clear(B))) (state 8 (handEmpty))

(state 9 (holding(B))) (state 9 (ontable(A))) (state 9 (ontable(C))) (state 9 (clear(A))) (state 9 (clear(C)))
(state 10 (on(B A))) (state 10 (ontable(A))) (state 10 (ontable(C))) (state 10 (clear(B))) (state 10 (clear(C))) (state 10 (handEmpty))
(state 11 (on(B A))) (state 11 (ontable(A))) (state 11 (holding(C))) (state 11 (clear(B))) 
(state 12 (ontable(A))) (state 12 (on(B A))) (state 12 (on(C B))) (state 12 (clear(C))) (state 12 (handEmpty))
(state 13 (on(B C))) (state 13 (ontable(C))) (state 13 (ontable(A))) (state 13 (clear(B))) (state 13 (clear(A))) (state 13 (handEmpty))
(state 14 (on(B C))) (state 14 (ontable(C))) (state 14 (holding(A))) (state 14 (clear(B))) 
(state 15 (ontable(C))) (state 15 (on(B C))) (state 15 (on(A B))) (state 15 (clear(A))) (state 15 (handEmpty))

(state 16 (holding(C))) (state 16 (ontable(A))) (state 16 (ontable(B))) (state 16 (clear(A))) (state 16 (clear(B)))
(state 17 (on(C A))) (state 17 (ontable(A))) (state 17 (ontable(B))) (state 17 (clear(C))) (state 17 (clear(B))) (state 17 (handEmpty))
(state 18 (on(C A))) (state 18 (ontable(A))) (state 18 (holding(B))) (state 18 (clear(C))) 
(state 19 (ontable(A))) (state 19 (on(C A))) (state 19 (on(B C))) (state 19 (clear(B))) (state 19 (handEmpty))
(state 20 (on(C B))) (state 20 (ontable(B))) (state 20 (ontable(A))) (state 20 (clear(C))) (state 20 (clear(A))) (state 20 (handEmpty))
(state 21 (on(C B))) (state 21 (ontable(B))) (state 21 (holding(A))) (state 21 (clear(C))) 
(state 22 (ontable(B))) (state 22 (on(C B))) (state 22 (on(A C))) (state 22 (clear(A))) (state 22 (handEmpty))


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
Our goal is to compute all states reachable from a chosen initial state, and store the action sequence used to reach each state. 

We start by selecting an initial state. Here we use state 1, where all three blocks are on the table.
```common lisp
(init 1)
```

#### Representation of paths
To say that state `$t` is reachable from `$s` in `$len` steps, we use the following statement:
`
(reachable $len $s $t)
`

Besides providing extra information, we also use `$len` to keep track of the iterative process. Each iteration, it labels what paths were found in that iteration. The process stops once an iteration adds no new, longer paths.

To store the actual action trace, we store the `$i`th action of each path. 
`(step $i (path $s $t $pid) $a)`
meaning in the path from `s` to `t` with path identifier `$pid`, the `$i`th action is `$a`.

Why the path identifier `$pid`? Even if we only keep the shortest paths, there can still be multiple shortest paths between the same pair of states. The identifier prevents mixing their steps. Here, we simply use the action trace itself as the identifier. As a path identifier, we will use the action trace. 

Finally, we track visited states so we only keep the shortest paths:
`
(visited $x)
`
Once a state is visited, any longer path reaching it is discarded.

#### One-step reachability from the initial state

We first add all one-step transitions out of the initial state. For each transition, we:
- mark the target as reachable at length Z,
- record the single action as step Z,
- mark both endpoints as visited.

```common lisp
(exec (0 1) (, (init $s) (t $s $t $a))
            (, (reachable Z $s $t)
                (step Z (path $s $t $a) $a)   ; <--- use action as path id
                (visited $s) (visited $t)))
```

#### One iteration step
For every path of the previous iteration, we check whether there is a new reachable state that can be reached one transition further away.
Since we only want to find the shortest paths, we remove the paths to states that we have already visited.

```common lisp
(exec (1 0) (, (reachable Z $s $t) (t $t $u $a)     
               (step $i (path $s $t $pa) $a2) 
               (visited $v))
            (O (+ (reachable (S Z) $s $u))          ; extend paths of previous iteration
               (- (reachable (S Z) $s $v))          ; remove if target was already visited
               (+ (step $i (path $s $u ($a $pa)) $a2))  ; copy existing steps
               (- (step $i (path $s $v ($a $pa)) $a2))
               (+ (step (S Z) (path $s $u ($a $pa)) $a))  ; append new last step
               (- (step (S Z) (path $s $v ($a $pa)) $a))
               (+ (visited $u))))
```

#### Make it iterative
To keep iterating, we let the execution statement re-add itself with an incremented iteration counter. This is the same pattern as in earlier parts of the tutorial.

```common lisp
(exec (1 Z) (, (exec (1 $l) $ps $ts)              ; match on itself
               (reachable $l $s $t) (t $t $u $a)
               (step $i (path $s $t $pa) $a2) 
               (visited $v))
            (O (+ (exec (1 (S $l)) $ps $ts))      ; adds itself back to the space
               (+ (reachable (S $l) $s $u))
               (- (reachable (S $l) $s $v))
               (+ (step $i (path $s $u ($a $pa)) $a2))
               (- (step $i (path $s $v ($a $pa)) $a2))
               (+ (step (S $l) (path $s $u ($a $pa)) $a))
               (- (step (S $l) (path $s $v ($a $pa)) $a))
               (+ (visited $u))))
```

### Step-By-Step Run-Through

For simplicity, we omit the statements that define the transition system. To run the system, concatenate the code below with the code in the final data section. 

We start with three statements:
- the initial state,
- the one-step seeding rule, and
- the iterative rule that extends paths by one action.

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

#### Step 0

Running with the `--steps 0` flag fires `exec (0 1)`. It adds all states reachable in one transition from the initial state, and stores the first action for each path. 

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

We see that states 2, 9, and 16 are reachable in one step, each by picking up one of the blocks. 

#### Step 1: First iteration
Next, the iterative execution statement will fire. 

With flag `--steps 1`, the iterative rule fires for the first time, and adds a possible step to each path. 

```common lisp
(init 1)

(visited 1)
(visited 2)
(visited 3) ; <--- Added
(visited 6)
(visited 9)
(visited 10) ; <--- Added
(visited 13) ; <--- Added
(visited 16) ; <--- Added
(visited 17) ; <--- Added
(visited 20) ; <--- Added

(reachable Z 1 2)
(reachable Z 1 9)
(reachable Z 1 16)

; Added all reachable states in two steps
(reachable (S Z) 1 3)
(reachable (S Z) 1 6)
(reachable (S Z) 1 10)
(reachable (S Z) 1 13)
(reachable (S Z) 1 17)
(reachable (S Z) 1 20)

(step Z (path 1 2 (pickup (A))) (pickup (A)))
(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A))) ; <--- First step to reach state 3
(step Z (path 1 6 ((stack (A C)) (pickup (A)))) (pickup (A)))
(step Z (path 1 9 (pickup (B))) (pickup (B)))
(step Z (path 1 10 ((stack (B A)) (pickup (B)))) (pickup (B)))
(step Z (path 1 13 ((stack (B C)) (pickup (B)))) (pickup (B)))
(step Z (path 1 16 (pickup (C))) (pickup (C)))
(step Z (path 1 17 ((stack (C A)) (pickup (C)))) (pickup (C)))
(step Z (path 1 20 ((stack (C B)) (pickup (C)))) (pickup (C)))
(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B))) ; <--- Second step to reach state 3
(step (S Z) (path 1 6 ((stack (A C)) (pickup (A)))) (stack (A C)))
(step (S Z) (path 1 10 ((stack (B A)) (pickup (B)))) (stack (B A)))
(step (S Z) (path 1 13 ((stack (B C)) (pickup (B)))) (stack (B C)))
(step (S Z) (path 1 17 ((stack (C A)) (pickup (C)))) (stack (C A)))
(step (S Z) (path 1 20 ((stack (C B)) (pickup (C)))) (stack (C B)))

(exec (1 (S Z)) (, (exec (1 $a) $b $c) (reachable $a $d $e) (t $e $f $g) (step $h (path $d $e $i) $j) (visited $x10)) (O (+ (exec (1 (S $a)) $b $c)) (+ (reachable (S $a) $d $f)) (- (reachable (S $a) $d $x10)) (+ (step $h (path $d $f ($g $i)) $j)) (- (step $h (path $d $x10 ($g $i)) $j)) (+ (step (S $a) (path $d $f ($g $i)) $g)) (- (step (S $a) (path $d $x10 ($g $i)) $g)) (+ (visited $f))))
```

This adds the states reachable in two steps from state 1: 3, 6, 10, 13, 17, 20.
Each comes with a two-action trace. For example, state 3 is reached by:
- `(step Z (path 1 3 ((stack (A B)) (pickup (A)))) (pickup (A)))`
- `(step (S Z) (path 1 3 ((stack (A B)) (pickup (A)))) (stack (A B)))`

So the shortest plan from 1 to 3 is:
1. `pickup(A)`
2. `stack(A B)`

At the end of this step, the rule also re-adds itself as `exec (1 (S Z))` to continue the process.

#### Step 2 and Step 3: keep extending
With `--steps 2`, the same mechanism produces paths of length 3, marks the newly discovered states as visited, and adds the execution statement back to the space.

<details>
<summary>Space after steps 2</summary>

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
</details>

With `--steps 3`, it produces paths of length 4. At this point, all states are marked `(visited ...)`. 

<details>
<summary>Space after steps 3</summary>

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
</details>

#### Step 4: no new reachable states

Since all states are marked as visited, the consequence is: once every state is visited, any newly proposed (reachable ...) will be immediately removed by the “subtract visited targets” part of the execution statement. So the iteration can no longer grow the reachable set.

<details>
<summary>Space after steps 4</summary>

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
</details>

#### Step 5: termination
On the next step, the new exec fact no longer matches anything because there is no `(reachable <that-iteration> ...)` to extend. Since not all patterns are matched, the templates are not added to the space, the execution statement is not re-added to the space, and execution stops. We are left with:

- all reachable states `(reachable ...)`, labeled by shortest distance, and
- the corresponding action traces `(step ...)` that reconstruct each shortest path.

<details>
<summary>Space after steps 5 - End Result</summary>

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

</details>