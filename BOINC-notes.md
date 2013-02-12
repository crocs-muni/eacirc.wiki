A handful of notes for running EACirc in the lab (LaBAK@BOINC).

### Config transformation (example)
0: (\<PROB_MUTATION>)(\S+)(<\/PROB_MUTATION>) -> \1 <? $id*0.05 ?> \3  
0: (\<ROUNDS_ALG_1>)(\d+)(<\/ROUNDS_ALG_1>) -> \1 <? 1 + $id % 30 ?> \3

### CLI options to use
-log2file

### Files to retrieve
config.xml, eacirc.log, scores.log, population_initial.xml, population.xml, state_initial.xml, state.xml, avgfit_graph.txt, bestfit_graph.txt, fitness_progress.txt, EAC_circuit.bin, EAC_circuit.dot, EAC_circuit.c, EAC_circuit.txt