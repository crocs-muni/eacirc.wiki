Table containing some useful information about the SHA-3 candidate functions along with their licence conditions and link to authors' website. Further details about the SHA-3 public competition can be found [on NIST's website](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html) or [The SHA-3 Zoo](http://ehash.iaik.tugraz.at/wiki/The_SHA-3_Zoo) at ECRYPT project.

Num | Hash function | State | Supported output lengths | Number of rounds | Licence | Project webpage
----|----|----|----|----|----|----
1 | Abacus | ok | ? | ? | ? | ?
2 | ARIRANG| ok | ? | ? | ? | ?
3 | Aurora| ok | ? | ? | ? | ?
4 | Blake | ok | ? | ? | ? | [webpage](http://131002.net/blake/)
5 | Blender | ok | ? | ? | ? | ?
6 | BMW| ok | ? | ? | ? | ?
7 | Boole| ok | ? | ? | ? | ?
8 | Cheetah| ok | ? | ? | ? | ?
9 | CHI| ok | ? | ? | ? | ?
10 | CRUNCH| ok | ? | ? | ? | ?
11 | CubeHash| ok | ? | ? | ? | ?
12 | DCH| ok | ? | ? | ? | ?
13 | DynamicSHA| ok | ? | ? | ? | ?
14 | DynamicSHA2| ok | ? | ? | ? | ?
15 | ECHO| ok | ? | ? | ? | ?
16 | ECOH| no-compile | ? | ? | ? | ?
17 | EDON| ok | ? | ? | ? | ?
18 | EnRUPT| no-compile | ? | ? | ? | ?
19 | ESSENCE| ok | ? | ? | ? | ?
20 | Fugue| ok | ? | ? | ? | ?
21 | Grøstl | ok | ? | ? | ? | [webpage](http://www.groestl.info/)
22 | Hamsi| ok | ? | ? | ? | ?
23 | JH | ok | ? | ? | ? | [webpage](http://www3.ntu.edu.sg/home/wuhj/research/jh/)
24 | Keccak| ok | ? | ? | ? | [webpage](http://keccak.noekeon.org/)
25 | Khichidi| ok | ? | ? | ? | ?
26 | Lane| ok | ? | ? | ? | ?
27 | Lesamnta| ok | ? | ? | ? | ?
28 | Luffa| ok | ? | ? | ? | ?
29 | LUX| no-compile | ? | ? | ? | ?
30 | MCSSHA3| ok | ? | ? | ? | ?
31 | MD6| ok | ? | ? | ? | ?
32 | MeshHash | ok | ? | ? | ? | ?
33 | NaSHA| ok | ? | ? | ? | ?
34 | SANDstorm| no-compile | ? | ? | ? | ?
35 | Sarmal| ok | ? | ? | ? | ?
36 | Shabal | ok | ? | ? | ? | ?
37 | Shameta| ok | ? | ? | ? | ?
38 | SHAvite3| ok | ? | ? | ? | ?
39 | SIMD| ok | ? | ? | ? | ?
40 | Skein| ok | ? | ? | ? | [webpage](http://www.skein-hash.info/)
41 | SpectralHash| ok | ? | ? | ? | ?
42 | StreamHash| ok | ? | ? | ? | ?
43 | SWIFFTX| no-compile | ? | ? | ? | ?
44 | Tangle| ok | ? | ? | ? | ?
45 | TIB3| no-compile | ? | ? | ? | ?
46 | Twister| ok | ? | ? | ? | ?
47 | Vortex| ok | ? | ? | ? | ?
48 | WaMM| ok | ? | ? | ? | ?
49 | Waterfall| ok | ? | ? | ? | ?

**Num**  
Constant used to distinguish this function inside EACirc. For detailed usage, see [configuration of SHA-3 project](Project-SHA3-(configuration\))

**Hash function**  
Name of the function as submitted to the SHA-3 competition.

**State**  
Working state in EACirc - 'ok'/'no-compile'/'no-run'.

**Supported output lengths**  
The competition required the algorithms to support 224, 256, 384, and 512-bit message digests and support a maximum message length of at least 264 bits. However, some hash functions also provide other message digest lengths.

**Number of rounds**  
If a function can be reduced in number of rounds, allowed range is stated here. Standard number of rounds is written in parentheses.

**Licence**  
Licence of hash function's code. For more details, see function's webpage.

**Project webpage**  
Link to webpage provided by the authors of the function, as submitted to SHA-3 competition.