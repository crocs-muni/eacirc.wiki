This page gives a brief description of EACirc's internal structure.

## Structure

* `eacirc` contains initialization and main computation loop
* `solvers` contains multiple metaheuristics for problem optimization
* `eacirc-streams` [submodule](Submodules), which implements round-reduced cryptographical functions from either contests or other well known functions
* `eacirc-streams/eacirc-core` [subsubmodule](Submodules), which contains EACirc library
* `eacirc-streams/eacirc-core/external` directory is for json library, PCG generator and potentially other external dependencies