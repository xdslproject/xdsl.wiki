Commit message format: ``<tag: message>``

PR title format: ``<tag: title>``

``tag`` should:

* start with a lower case letter
* be one of the following words:

  * compiler: compilation (operator, ir, passes, symbolic, ...)
  * xdsl: xdsl specific feature
  * tests: obv
  * examples: obv
  * builtins: obv
  * bench: anything related to benchmarking and profiling
  * misc: tools, docstring/comment updates, pep8 fixups, etc
  * ci: continuous integration-related
  * reqs: package dependence updates
  * install: related to installation (pip ...)

``message`` should:

* start with an upper case letter
* start with a verb in first person
* be as short as possible

Examples:

* `xdsl: Add support for arithmetic operations`
* `install: Update pypi installation`