In addition to mere pattern matching and rewrite, MM2 supports sources and sinks, processing that can take place at querying time, via sources, or rewrite time, via sinks.  This can enable a variety of things such as
- Reading or writing from/to a file.
- Performing negative querying.
- Counting results.
- Hashing a collection of results.
- Executing numerical operations.
- Running WebAssembly routines.
- And much more.

Additional, the user, if willing to delve into the Rust code, can implement its own sources and sinks.

## Usage

To use sources, simply replace `,` by `I` (for input) in the pattern argument of the `exec` command.  For example

TODO

To use sinks, simply replace `,` by `O` (for output) in the template argument of the `exec` command.  For example

TODO

Both sources and sinks can be use within the same `exec` command.  For example

TODO

The set of sources and sinks currently supported by MORK are listed below.

## Sources

* `ACT`: pattern match the content of an ACT (Arena Compact Tree) file.  The usage is as follows
  ```
  (exec 0 (I (ACT MY_ACT_FILENAME PATTERN)) TEMPLATE)
  ```
  where `MY_ACT_FILENAME` is a symbol (not a string) representing the name without file extension of an ACT file expected to found under `/dev/shm`.  For example the following MM2 code
  ```
  (: Z Nat)
  (exec 0 (, (: Z Nat)) (O (ACT zero (Put Z in there))))
  (exec 1 (I (ACT zero (Put $k in there))) (, (I have found $k)))
  ```
  saves `(Put Z in there)` in ACT format into `/dev/shm/zero.act` then reads it and adds `(I have found Z)` in the main space.

* `BTM`: pattern match the content in memory (BTM likely stands for Back To Memory).  The usage is as follows
  ```
  (exec 0 (I (BTM PATTERN)) TEMPLATE)
  ```
  For example the following
  ```
  (R A)
  (R B)
  (exec 0 (I (BTM (R $x))) (, (S $x)))
  ```
  outputs
  ```
  (R A)
  (R B)
  (S A)
  (S B)
  ```

* `==`: only match equal terms.  Usage is as follows
  ```
  (exec 0 (I (== PATTERN1 PATTERN2)) TEMPLATE))
  ```
  For example, the following
  ```
  (R A)
  (R B)
  (exec 0 (I (== (R $x) (R $y)) (, (E $x $y))
  ```
  outputs
  ```
  (R A)
  (R B)
  (E A A)
  (E B B)
  ```

* `!=`: only match unequal terms.  Usage is as follows
  ```
  (exec 0 (I (!= PATTERN1 PATTERN2)) TEMPLATE))
  ```
  For example, the following
  ```
  (R A)
  (R B)
  (exec 0 (I (!= (R $x) (R $y)) (, (D $x $y))
  ```
  outputs
  ```
  (R A)
  (R B)
  (D A B)
  (D B A)
  ```

* `DUP`

## Sinks

Let us begin by going over the set of sinks currently supported by MORK.

* `-`

TODO

* `+`

TODO

* `ACT`: write content in an ACT (Arena Compact Tree) file.  The usage is as follows
  ```
  (exec 0 PATTERN (O (ACT MY_ACT_FILENAME TEMPLATE)))
  ```
  where `MY_ACT_FILENAME` is a symbol (not a string) representing the name without file extension of an ACT file expected to found under `/dev/shm`.  For example the following MM2 code
  ```
  (: Z Nat)
  (exec 0 (, (: Z Nat)) (O (ACT zero (Put Z in there))))
  (exec 1 (I (ACT zero (Put $k in there))) (, (I have found $k)))
  ```
  saves `(Put Z in there)` in ACT format into `/dev/shm/zero.act` then reads it and adds `(I have found Z)` in the main space.

  **Warning**: the `ACT` sink will overwrite the content of a previous file of the same name.

* `PATHS`

TODO

* `COUNT`

TODO

* `SUM`

TODO