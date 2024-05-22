Commit message format: ``<tag: message>``

PR title format: ``<tag: message>``

``tag`` should:

* start with a lower case letter
* be one of the following words:

  * core: changes on the core part of xDSL (ir, textual format, ...)
  * rewriting: changes on xDSL rewrite engine
  * frontend: changes on the Python embedding of xDSL 
  * dialects: (dialect_name) changes on this dialects
  * transformations: changes to rewrite patterns or passes
  * docs: update documentation
  * tests: obv
  * examples: obv
  * builtins: obv
  * bench: anything related to benchmarking and profiling
  * misc: tools, pep8 fixups, etc
  * ci: continuous integration-related
  * reqs: package dependence updates
  * install: related to installation (pip ...)
  * backend: related to backend implementation
  * interactive: related to interactive tools
  * interpreter: related to the xDSL interpreter
  * api: obv
  * dependencies: obv

``message`` should:

* start with an upper case letter
* start with a verb in first person
* be as short as possible

Examples:

* `dialects: (arith) Add support for arithmetic operations`
* `install: Update pypi installation`