Comprehensive table of CAESAR candidates, their implementation and compilation status within EACirc. Further details about the competition can be found on [official homepage](http://competitions.cr.yp.to/caesar.html). All the implementations were taken from the [SUPERCOP repository](http://github.com/floodyberry/supercop) (a [benchmarking project](http://bench.cr.yp.to/supercop.html) by [VAMPIRE](http://hyperelliptic.org/ECRYPTII/vampire/)).

Designers are advised that many existing applications use 80-bit, 128-bit, or 256-bit keys; 96-bit or 104-bit public message numbers; 0-bit secret message numbers; and 32, 64, 96, 128, or 160 extra bits (used for authentication) in ciphertext compared to plaintext. However, submissions are not required to support these sizes, and are not limited to these sizes. The maximal supported length of plaintext and associated data must be at least 64 kB.

Each submission specifies a family of authenticated ciphers. Family members may vary in external parameters such as key length, and may vary in submission-defined parameters such as the number of "rounds". However, a submission is also permitted to specify a family containing just 1 authenticated cipher.

Licence? 

Num | Candidate | Key length | Status | Notes
----|----|----|----|----
1 | **ACORN** | 128 | ? | 