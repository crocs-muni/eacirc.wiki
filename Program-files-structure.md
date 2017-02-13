EACirc produces number of output files containing circuits, statistics and saved state.

### Configuration file
Holds all configuration directives needed to run EACirc. For project specific parts, see project documentation. For its structure and semantics, see [detailed XML structure](Configuration-file-\(XML\)).
### State file
Holds complete state of all random generators, seeds and basic run info. For its structure and semantics, see [detailed XML structure](State-file-\(XML\)).
### Population file
Holds basic population info and full genomes (no statistics!). The order of the directives **IS RELEVANT** -- genome order determines the order when loading population. Although this may be irrelevant in most cases, be aware of it, because it may influence the statistics and bit-to-bit repeatability. For its structure and semantics, see [detailed XML structure](Population-file-\(XML\)).

## Score files
Result files with average and best scores.

### Fitness progress file
Statistics of the selected populations (subset of the GAlib score file contents). Only generations just after (or before) test vector change are displayed. Exact file name can be found in EACirc constants for files (currently *fitnessProgress.txt*).

Each line corresponds to a single generation. Numbers in the line are: generation number, average fitness, maximum fitness, minimum fitness.

## Other files

Miscellaneous other files created by EACirc.

### Log file

Holds run logs, if available. Exact file name can be found in EACirc constants for files (currently *eacirc.log*).

### Test vector files

Used test vectors, if their logging was enabled. Saved in both binary and human readable forms. Exact file names can be found in EACirc constants for files (currently *test_vectors.bin* and *test_vectors_debug.txt*). 

The binary test vector file contains a text header with basic settings (to avoid confusion about the binary data). The header is formatted as a value, tab character and description. After the last value is an extra newline and binary test vectors (pairs of test vector input and output with not separator). Individual sets are not separated.

The human readable test vector file contains the final vectors written in hexadecimal. In case of higher verbosity, extra information such as individual plaintexts, keys and IVs are also provided.