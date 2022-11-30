This page documents the configuration of our MLIR-based CI. Furthermore, the design around the github action caches is explained.
# CI configuration

- On PRs/Pushes on main, the MLIR-based CI workflow is triggered.
- From the MLIR repo, only the commit we want is cloned (no history, no branches). This commit is hardcoded as an environment variable.
- The workflow only compiles the things necessary for the `mlir-opt` executable and the MLIR Python bindings, as both are needed in our tests.
- If we want to speed this CI job up further, we could pre-compile the mlir-opt executable and pull it in each time. Though notice that this will need manual recompilation if we decide to update the commit hash for the CI, whereas the current version does this fully automatically.
- Notice that this CI job __only__ runs the tests in `tests/filecheck/mir-conversion/with-bindings` as all others are already run in the Python-based Testing job. 
- Currently, the ninja installation seems to have issues with nodes that are deprecated. This might lead to this workflow failing in summer 23. I am piggybacking off of some of googles repos, so I am assuming that they will update this, when it becomes really necessary. Still, we should keep this in mind.
- In order to not compile all of MLIR in each execution, the workflow uses [CCache](https://github.com/hendrikmuhs/ccache-action) for gh actions to cache compiled files. This cache is saved on the github action cache and restored each time before trying to rebuild. 
-  If we need to, this cache can be cleaned by following [this](https://github.com/hendrikmuhs/ccache-action/issues/28). 
- Notice that the compiled files need to be linked again for each execution. I moved to clang with [LLD](https://lld.llvm.org/) to speed this up.

# Github action caches ([official docu](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#restrictions-for-accessing-a-cache))

Github action caches can be used to store data in between CI runs. In this way, we can save a lot of execution time since building MLIR needs about 2h, which would make it hard to quickly iterate on PRs. These caches can not only be shared among runs of the CI on one branch, but also among different branches. This is how this works:

Each cache has a `ref` attached to it. 
