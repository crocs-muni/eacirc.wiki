notes:

0: (\<PROB_MUTATION>)(\S+)(<\/PROB_MUTATION>) -> \1 <? $id*0.05 ?> \3

0: (\<ROUNDS_ALG_1>)(\d+)(<\/ROUNDS_ALG_1>) -> \1 <? 1 + $id % 30 ?> \3

-log2file

config.xml, eacirc.log, scores.log, population-initial.xml, population.xml, state-initial.xml, state.xml, avgfitgraph.txt, bestfitgraph.txt, fitnessProgress.txt, EAC_circuit.bin, EAC_circuit.dot, EAC_circuit.c, EAC_circuit.txt