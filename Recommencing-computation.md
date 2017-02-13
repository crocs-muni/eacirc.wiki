EACirc is able to save complete computation state to disk and recommence computation from such state later.

## Computation determinism

The entire run can be repeated bit-to-bit, providing these criteria are met:
* **seeding**  
  Program is set to run from fixed seed and the same main seed as in previous run is provided.
* **quantum random data**  
  If pre-generated random number data is used (e.g., obtained from Quantum Random Number Generator Service), the same data is provided now as was provided in the previous run.

An alternative bit-to-bit computation is recommencing the initial state of previous computation (that is, loading state and initial population and providing same configuration file and random number data files).

## Computation configuration and output files

To recommence computation from saved state, use directive in configuration file.
To preserve determinism and reproducibility, the following files are needed:
* **configuration file** (`config.json` or given path to option `-c=path_to_config.json`)  
  Most of the configuration settings must be same as in original computation (e.g. circuit settings), some may be changed intentionally (e.g. mutation probability).
* **quantum random data files** (`qrng-0.bin`, ...) - optional  
  In order to provide fully deterministic and repeatable run, the same pre-generated random number data should be used (otherwise the (quantum) random generator state loaded is useless). Important only if pre-generated random number data are used.
* **score files** (`scores.log`, `pvals.txt`, ...) - optional  
  If score and fitness files are provided, new scores are added to existing files.