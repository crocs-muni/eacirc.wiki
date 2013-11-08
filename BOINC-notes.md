A handful of notes for running EACirc in the lab (LaBAK@BOINC).

http://centaur.fi.muni.cz:8000/boinc/labak_management/

### Pregenerated random files
QRNG_PATH: C:\RNG\  
QRNG_MAX_INDEXR: 192

Also present C:\boincdata\\!RNG\Random\0.bin ... 99.bin (files) - but should not be used due to uncertain origin and wrong names

### Config transformation (example)
0: (\<PROB_MUTATION>)(\S+)(<\/PROB_MUTATION>) -> \1 <? $id*0.05 ?> \3  
0: (\<ROUNDS_ALG_1>)(\d+)(<\/ROUNDS_ALG_1>) -> \1 <? 1 + $id % 30 ?> \3

### CLI options to use
-log2file -c FILE_0

### Files to retrieve
config.xml, eacirc.log, scores.log, population_initial.xml, population.xml, state_initial.xml, state.xml, avgfit_graph.txt, bestfit_graph.txt, fitness_progress.txt, EAC_circuit.xml, EAC_circuit.dot, [EAC_circuit.c], EAC_circuit.txt

_note: Do not forget brackets around EAC_circuit.c!_