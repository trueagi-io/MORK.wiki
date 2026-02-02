We implement [Computation Tree Logic](https://en.wikipedia.org/wiki/Computation_tree_logic) 
(CTL) model checking in MM2 over a Kripke model.

To test the implementation, we use the rocket model from Wojciech Jamroga's [Logical Methods for Specification and Verification of Multi-Agent Systems](https://home.ipipan.waw.pl/w.jamroga/papers/jamroga15specifmas-published.pdf)
(see p. 32 for a graphical representation of the model).

This CTL checker also works on other models, so feel free to include your own model and CTL statements to check. 



Limitations/WIP:
- At the moment, only a minimal set of CTL operators is implemented:
  - atomic proposition
  - negation
  - conjunction
  - EX
  - EU
  - EG
  
  All other operations can be derived from these primitives:
  - EFφ ≡ E[true U φ]
  - AX(φ) ≡ ¬(EX(¬φ))
  - AFφ ≡ ¬(EG(¬φ))
  - AGφ ≡ ¬E[trueU¬φ]
  - A[φ1Uφ2] ≡ ¬E[¬φ2U(¬φ1∧¬φ2)]∧¬EG¬φ2

- Currently, users must manually construct a dependency graph for the CTL formula to be checked.
  - e.g., for the formula (¬ (roL))∧(¬(caL)), the dependency graph must be written as:
    - (todo 1 (roL))
    - (todo 1 (caL))
    - (todo 2 (¬ (roL)))
    - (todo 2 (¬ (caL)))
    - (todo 3 ((¬ (roL))∧(¬(caL))))

Both of the above limitations are work in progress. These features will be added soon (in the coming days)!



```scheme
; --------- CTL IN MM2 ---------

; --- Kripke Model (replace by your own model if desired)---
(t 1 1) (t 1 2) (t 1 5) (t 1 6)
(t 2 2) (t 2 3) (t 2 6)
(t 3 3) (t 3 4)
(t 4 4) (t 4 1)
(t 5 5) (t 5 6) (t 5 1) (t 5 2)
(t 6 6) (t 6 2) (t 6 7)
(t 7 7) (t 7 8) (t 7 11) (t 7 12)
(t 8 8) (t 8 5) (t 8 12)
(t 9 9) (t 9 10)
(t 10 10) (t 10 11)
(t 11 11) (t 11 7) (t 11 8) (t 11 12)
(t 12 12) (t 12 8) (t 12 9)

(eval 1 roL) (eval 1 nofuel) (eval 1 caL)
(eval 2 roL) (eval 2 fuelOK) (eval 2 caL)
(eval 3 roP) (eval 3 nofuel) (eval 3 caL)
(eval 4 roP) (eval 4 fuelOK) (eval 4 caL)
(eval 5 roL) (eval 5 nofuel) (eval 5 caR)
(eval 6 roL) (eval 6 fuelOK) (eval 6 caR)
(eval 7 roP) (eval 7 nofuel) (eval 7 caR)
(eval 8 roP) (eval 8 fuelOK) (eval 8 caR)
(eval 9 roL) (eval 9 nofuel) (eval 9 caP)
(eval 10 roL) (eval 10 fuelOK) (eval 10 caP)
(eval 11 roP) (eval 11 nofuel) (eval 11 caP)
(eval 12 roP) (eval 12 fuelOK) (eval 12 caP)


; --- CTL statements to check + dependency graph (replace by own dependency graphs if desired)---

(todo 1 (caR))			    ; 5, 6, 7, 8
(todo 1 (fuelOK))		    ; 2, 4, 6, 8, 10, 12
(todo 1 (roL))			    ; 1, 2, 5, 6, 9, 10
(todo 1 (caL))			    ; 1, 2, 3, 4

; -- example not
(todo 2 (¬ (caR)))		    ; 1, 2, 3, 4, 9, 10, 11, 12

; -- example and
(todo 3 ((caR) ∧ (fuelOK)))	; 6, 8

; -- example EX
(todo 4 (EX(caR)))		    ; 1, 2, 5, 6, 7, 8, 11, 12

; -- example EU
(todo 5 ((fuelOK) EU (caR)))	; 2, 5, 6, 7, 8, 12
(todo 5 ((caR) EU (caL)))	; 1, 2, 3, 4, 5, 6, 7, 8

; -- example EG 
(todo 6 (EG(fuelOK)))		; 2, 4, 6, 8, 10, 12

; -- more interesting EG 
(todo 7 (EG(roL)))		    ; 1, 2, 5, 6, 9, 10


; -- bigger example
; AG(roL ∨ caL) === ¬E[true U (¬roL∧¬caL)]

(todo 8 (¬ (roL)))				; 3, 4, 7, 8, 11, 12
(todo 8 (¬ (caL)))				; 5, 6, 7, 8, 9, 10, 11, 12
(todo 9 ((¬ (roL))∧(¬(caL))))			; 7, 8, 11, 12
(todo 10 ((true) EU ((¬ (roL))∧(¬(caL)))))	; all
(todo 11 (¬((true) EU ((¬ (roL))∧(¬(caL))))))	; none


;-------------------------------
; --- CTL model checker code ---
;-------------------------------
; add true
(exec (0 0) (, (eval $s $_)) (, (true (true) $s)))


; add execution statements depending on the todos
(exec (0 0)
	(, (todo $x ($φ)) ((check ($φ) $x) $ps $ts))
	(O (+ (exec ($x 0) $ps $ts)) (- (todo $x ($φ))))
)


(exec (0 0)
	(, (todo $x ($o $φ)) ((check ($o $φ) $x) $ps $ts))
	(O (+ (exec ($x 0) $ps $ts)) (- (todo $x ($o $φ))))
)

(exec (0 0)
	(, (todo $x ($φ1 $o $φ2)) ((check ($φ1 $o $φ2) $x) $ps $ts))
	(O (+ (exec ($x 0) $ps $ts)) (- (todo $x ($φ1 $o $φ2))))
)

; operator checks


; -- proposition --
; Sat(p)={s∣p∈eval(s)}

((check ($φ) $x)
	(, (eval $s $φ))
	(, (true ($φ) $s))
)

; -- negation --
; Sat(¬ψ)=S∖Sat(ψ)

((check (¬ $φ) $x)
	(, (eval $s1 $_) (true $φ  $s2))
	(O 
		(+ (true (¬ $φ) $s1))
		(- (true (¬ $φ) $s2))
	)
)


; -- conjunction --
; Sat(ψ1∧ψ2)=Sat(ψ1)∩Sat(ψ2)

((check ($φ1 ∧ $φ2) $x)
	(, (true $φ1 $s) (true $φ2 $s))
	(, (true ($φ1 ∧ $φ2) $s))
)


; -- EX --
;Sat(EXψ)={s1∣∃s2:(s1,s2)∈R∧s2∈Sat(ψ)}

((check (EX $φ) $x)
	(, (t $s1 $s2) (true $φ $s2))
	(, (true (EX $φ) $s1))
)


; -- EU -- 
; iterative process!
; W0=Sat(φ2)
; W(i+1)=Wi∪{s∣s∈Sat(φ1)∧∃s′∈Wi:(s,s′)∈R}


; iteration stop criterion -> no new states added!


((check ($φ1 EU $φ2) $x)
	(, (true $φ2 $t))
	(, 
		(true ($φ1 EU $φ2) $t)
		(new ($φ1 EU $φ2) $t)
		(exec ($x 1)
			(, 
				(exec ($x 1) $ps $ts) 
				(true $φ1 $s) (t $s $sp) (true ($φ1 EU $φ2) $sp) 
				(true ($φ1 EU $φ2) $v) (new ($φ1 EU $φ2) $_))
			(O
				(+ (true ($φ1 EU $φ2) $s))
				(+ (new ($φ1 EU $φ2) $s))
				(- (new ($φ1 EU $φ2) $v))
				(+ (exec ($x 1) $ps $ts))	
			)
		)
	)
)


; -- EG --
; W0=Sat(ψ)
; W(i+1)={s∈Wi∣∃s′∈Wi:(s,s′)∈R}


((check (EG $φ) $x)
	(, (true $φ $t))
	(, 
		(Q1 $t) (WIP)
		(exec ($x 3) ;iterative exec
			(, (exec ($x 3) $ps $ts) (WIP) ((EG iter (step $i)) $psi $tsi))
			(, 
				(exec ($x $i) $psi $tsi)
				(exec ($x 3) $ps $ts)
			)
		)
		(exec ($x 4)
			(, (Q1 $s))
			(O (+ (true (EG $φ) $s)) (- (Q1 $s)))
		)
	)
)

((EG iter (step 1))
	(, (t $s $sp) (Q1 $sp) (Q1 $s) (Q1 $v))
	(O 
		(+(to delete $v))
		(-(to delete $s))
		(- (WIP))
	)
)

((EG iter (step 2))
	(, (to delete $s))
	(O (- (Q1 $s)) (- (to delete $s)) (+ (WIP)))
)

```


<details>
<summary>Full program output</summary>

```scheme
((EG iter (step 1)) (, (t $a $b) (Q1 $b) (Q1 $a) (Q1 $c)) (O (+ (to delete $c)) (- (to delete $a)) (- (WIP))))
((EG iter (step 2)) (, (to delete $a)) (O (- (Q1 $a)) (- (to delete $a)) (+ (WIP))))
((check ($a) $b) (, (eval $c $a)) (, (true ($a) $c)))
((check (EG $a) $b) (, (true $a $c)) (, (Q1 $c) (WIP) (exec ($b 3) (, (exec ($b 3) $d $e) (WIP) ((EG iter (step $f)) $g $h)) (, (exec ($b $f) $g $h) (exec ($b 3) $d $e))) (exec ($b 4) (, (Q1 $i)) (O (+ (true (EG $a) $i)) (- (Q1 $i))))))
((check (EX $a) $b) (, (t $c $d) (true $a $d)) (, (true (EX $a) $c)))
((check (¬ $a) $b) (, (eval $c $d) (true $a $e)) (O (+ (true (¬ $a) $c)) (- (true (¬ $a) $e))))
((check ($a EU $b) $c) (, (true $b $d)) (, (true ($a EU $b) $d) (new ($a EU $b) $d) (exec ($c 1) (, (exec ($c 1) $e $f) (true $a $g) (t $g $h) (true ($a EU $b) $h) (true ($a EU $b) $i) (new ($a EU $b) $j)) (O (+ (true ($a EU $b) $g)) (+ (new ($a EU $b) $g)) (- (new ($a EU $b) $i)) (+ (exec ($c 1) $e $f))))))
((check ($a ∧ $b) $c) (, (true $a $d) (true $b $d)) (, (true ($a ∧ $b) $d)))
(t 1 1)
(t 1 2)
(t 1 5)
(t 1 6)
(t 2 2)
(t 2 3)
(t 2 6)
(t 3 3)
(t 3 4)
(t 4 1)
(t 4 4)
(t 5 1)
(t 5 2)
(t 5 5)
(t 5 6)
(t 6 2)
(t 6 6)
(t 6 7)
(t 7 7)
(t 7 8)
(t 7 11)
(t 7 12)
(t 8 5)
(t 8 8)
(t 8 12)
(t 9 9)
(t 9 10)
(t 10 10)
(t 10 11)
(t 11 7)
(t 11 8)
(t 11 11)
(t 11 12)
(t 12 8)
(t 12 9)
(t 12 12)
(eval 1 caL)
(eval 1 roL)
(eval 1 nofuel)
(eval 2 caL)
(eval 2 roL)
(eval 2 fuelOK)
(eval 3 caL)
(eval 3 roP)
(eval 3 nofuel)
(eval 4 caL)
(eval 4 roP)
(eval 4 fuelOK)
(eval 5 caR)
(eval 5 roL)
(eval 5 nofuel)
(eval 6 caR)
(eval 6 roL)
(eval 6 fuelOK)
(eval 7 caR)
(eval 7 roP)
(eval 7 nofuel)
(eval 8 caR)
(eval 8 roP)
(eval 8 fuelOK)
(eval 9 caP)
(eval 9 roL)
(eval 9 nofuel)
(eval 10 caP)
(eval 10 roL)
(eval 10 fuelOK)
(eval 11 caP)
(eval 11 roP)
(eval 11 nofuel)
(eval 12 caP)
(eval 12 roP)
(eval 12 fuelOK)
(true (caL) 1)
(true (caL) 2)
(true (caL) 3)
(true (caL) 4)
(true (caR) 5)
(true (caR) 6)
(true (caR) 7)
(true (caR) 8)
(true (roL) 1)
(true (roL) 2)
(true (roL) 5)
(true (roL) 6)
(true (roL) 9)
(true (roL) 10)
(true (true) 1)
(true (true) 2)
(true (true) 3)
(true (true) 4)
(true (true) 5)
(true (true) 6)
(true (true) 7)
(true (true) 8)
(true (true) 9)
(true (true) 10)
(true (true) 11)
(true (true) 12)
(true (fuelOK) 2)
(true (fuelOK) 4)
(true (fuelOK) 6)
(true (fuelOK) 8)
(true (fuelOK) 10)
(true (fuelOK) 12)
(true (EG (roL)) 1)
(true (EG (roL)) 2)
(true (EG (roL)) 5)
(true (EG (roL)) 6)
(true (EG (roL)) 9)
(true (EG (roL)) 10)
(true (EG (fuelOK)) 2)
(true (EG (fuelOK)) 4)
(true (EG (fuelOK)) 6)
(true (EG (fuelOK)) 8)
(true (EG (fuelOK)) 10)
(true (EG (fuelOK)) 12)
(true (EX (caR)) 1)
(true (EX (caR)) 2)
(true (EX (caR)) 5)
(true (EX (caR)) 6)
(true (EX (caR)) 7)
(true (EX (caR)) 8)
(true (EX (caR)) 11)
(true (EX (caR)) 12)
(true (¬ (caL)) 5)
(true (¬ (caL)) 6)
(true (¬ (caL)) 7)
(true (¬ (caL)) 8)
(true (¬ (caL)) 9)
(true (¬ (caL)) 10)
(true (¬ (caL)) 11)
(true (¬ (caL)) 12)
(true (¬ (caR)) 1)
(true (¬ (caR)) 2)
(true (¬ (caR)) 3)
(true (¬ (caR)) 4)
(true (¬ (caR)) 9)
(true (¬ (caR)) 10)
(true (¬ (caR)) 11)
(true (¬ (caR)) 12)
(true (¬ (roL)) 3)
(true (¬ (roL)) 4)
(true (¬ (roL)) 7)
(true (¬ (roL)) 8)
(true (¬ (roL)) 11)
(true (¬ (roL)) 12)
(true ((caR) EU (caL)) 1)
(true ((caR) EU (caL)) 2)
(true ((caR) EU (caL)) 3)
(true ((caR) EU (caL)) 4)
(true ((caR) EU (caL)) 5)
(true ((caR) EU (caL)) 6)
(true ((caR) EU (caL)) 7)
(true ((caR) EU (caL)) 8)
(true ((caR) ∧ (fuelOK)) 6)
(true ((caR) ∧ (fuelOK)) 8)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 1)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 2)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 3)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 4)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 5)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 6)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 7)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 8)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 9)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 10)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 11)
(true ((true) EU ((¬ (roL)) ∧ (¬ (caL)))) 12)
(true ((fuelOK) EU (caR)) 2)
(true ((fuelOK) EU (caR)) 5)
(true ((fuelOK) EU (caR)) 6)
(true ((fuelOK) EU (caR)) 7)
(true ((fuelOK) EU (caR)) 8)
(true ((fuelOK) EU (caR)) 12)
(true ((¬ (roL)) ∧ (¬ (caL))) 7)
(true ((¬ (roL)) ∧ (¬ (caL))) 8)
(true ((¬ (roL)) ∧ (¬ (caL))) 11)
(true ((¬ (roL)) ∧ (¬ (caL))) 12)
```


</details>