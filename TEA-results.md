# Brief introduction
TEA (Tiny Encryption Algorithm) is used by other research labs for testing, how their EA distinguisher works.

TEA is block cipher, it uses 128 bit key, works with 64 bits blocks and for encryption, Feistel network of 64 rounds = 32 cycles is used (64 rounds of Feistel network is not corresponding to our term "round". Other teams also uses term round for one cycle).

## Results of other teams
Other teams used traditional method of EA. They evolve bit masks, whose are ANDed od ORed with output of TEA. This result is measured -- from simple measurement of weight, to some statistical methods.

J. C. Hernández, J. M. Sierra, P. Isasi, A. Ribagorda, _Genetic Cryptoanalysis of Two Rounds TEA_ [2002] 
* 2 rounds solved.

J. C. Hernandez and P. Isasi, _Finding Efficient Distinguishers for Cryptographic Mappings, with an Application to the Block Cipher TEA_ [27 JUL 2004] 
* proved TEA is weak with 4 rounds.

_Cryptanalysis of TEA Using Quantum-Inspired Genetic Algorithms_ [OCT 2009] 
* 4-5 rounds broken.

Other teams with lower results with later date are skipped.
## Our measured data
### Used settings
* statistical evaluator 26
* 30k generations
* populations size 1 (replacement size 1)
* until now we used only gate circuits, polynomials are next target
* TEA is limited in range 1 -- 32 rounds (32 rounds is full TEA)
* plaintext type is 3, because TEA is now implemented in ECB mode, so we input biased (95%) data to circuit. Random data as input means, that cipher have to insert some pattern into the data, which is not probable. We have to try input sequence of increasing counter and also random input is tried. But results without comment on plaintext uses plaintext type 3.
* key type is 2

### Results
First results with new evaluator used just 100 runs, goal was to find limits of EACirc.

Rounds | Pop | Rejected  | Notes
--- | --- | --- | ---
1 | 1 | 100 | everything OK
2 | 1 | 100 | few (<10) bad configs
3 | 1 | 87  | everything OK
4 | 1 | 23  | everything OK
4 | 20 | 40  | few (<10) bad configs
5 | 1 | 26  | everything OK
5 | 20 | 41  | everything OK
6 | 1 | 15  | everything OK
6 | 20 | 33  | few (<10) bad configs
7 | 1 | 23  | few (<10) bad configs