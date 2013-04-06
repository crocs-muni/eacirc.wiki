Table containing some useful information about the SHA-3 candidate functions along with their licence conditions and link to authors' website. Further details about the SHA-3 public competition can be found [on NIST's website](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html) or [The SHA-3 Zoo](http://ehash.iaik.tugraz.at/wiki/The_SHA-3_Zoo) at ECRYPT project.

Num | Hash function | State | Supported output lengths | Number of rounds | Licence | Project webpage
----|----|----|----|----|----|----
foo | foo  | foo | foo  | foo | foo
foo | foo  | foo | foo  | foo | foo
foo | foo  | foo | foo  | foo | foo

**Num**  
Constant used to distinguish this function inside EACirc. For detailed usage, see [configuration of SHA-3 project](Project-SHA3-(configuration\))

**Hash function**  
Name of the function as submitted to the SHA-3 competition.

**State**  
Working state in EACirc - 'ok'/'no-compile-win'/'no-compile-linux'/'no-run-windows'/'no-run-linux'.

**Supported output lengths**  
The competition required the algorithms to support 224, 256, 384, and 512-bit message digests and support a maximum message length of at least 264 bits. However, some hash functions also provide other message digest lengths.

**Number of rounds**  
If a function can be reduced in number of rounds, allowed range is stated here. Standard number of rounds is written in parentheses.

**Licence**  
Licence of hash function's code. For more details, see function's webpage.

**Project webpage**  
Link to webpage provided by the authors of the function, as submitted to SHA-3 competition.