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

* `ACT`

TODO

* `BTM`

TODO

* `==`

TODO

* `!=`

TODO

* `DUP`

## Sinks

Let us begin by going over the set of sinks currently supported by MORK.

* `-`

TODO

* `+`

TODO

* `ACT`

TODO

* `PATHS`

TODO

* `COUNT`

TODO

* `SUM`

TODO