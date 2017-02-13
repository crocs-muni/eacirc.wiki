This page gives a brief description of EACirc's internal structure.

## Structure

* `core` directory contains EACirc library
* `eacirc` contains initialization and main computation loop
* `external` directory is for json library, PCG generator and potentially other external dependencies
* `generator` directory contains main for standalone tool for cryptographic data generation
* `solvers` contains multiple metaheuristics for problem optimization
* `streams` implements round-reduced cryptographical functions from either contests or other well known functions