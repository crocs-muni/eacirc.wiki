Table containing some useful information about the eStream candidate functions along with links to detailed information on [eStream project](http://www.ecrypt.eu.org/stream/project.html)'s website. All ciphers considered were taken from their last successful phase in the competition.

Num | Cipher | State | NumRounds | Note | Licence | Webpage
----|----|----|----|----|----|----
1 | **ABC** | no-compile (A) | ? |  | ? | [phase 2](http://www.ecrypt.eu.org/stream/abcp2.html) 
2 | **Achterbahn** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/achterbahnp2.html)  
3 | **CryptMT** | no-compile (G) | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/cryptmtp3.html)  
4   DECIM       yes     1-8 (8)  
5   DICING      yes     no  
6   Dragon      yes     no  
7   Edon80      no(C)   -  
8   F-FCSR      yes     no  
9   Fubuki      yes     1-32 (4)  
10  Grain       yes     1-13 (13)  
11  HC          yes     1-2 (2)
12  Hermes      yes     1-13 (10)  
13  LEX         yes     1-10 (10) (up to 14 when altering internal constant)
14  MAG         yes     no
15  MICKEY      yes     no
16  Mir-1       yes     no
-   Moustique   -(E)    -
-   NLS         -(E)    -
-   Polarbear   -(E)    -
17  Pomaranch   yes     no
18  Py          yes     no
19  Rabbit      yes     no
20  Salsa20     yes     1-20 (20/12)
21  Sfinks      yes     no
22  SOSEMANUK   yes     no
23  Trivium     ! (F)   no
24  TSC         yes     1-32 (32)
25  WG          yes     no
26  Yamb        yes     no
27  Zk-Crypt    no(B)   -

**Num**  
Constant used to distinguish this function inside EACirc. For detailed usage, see [configuration of eStream project](Project-eStream-(configuration\))

**Cipher**  
Name of the function as submitted to the eStream competition.

**State**  
Working state in EACirc - 'ok'/'no-compile'/'no-run'.

**NumRounds**  
If a function can be reduced in number of rounds, allowed range is stated here. Standard number of rounds is written in parentheses.

**Note**
Any further information, particularly regarding limiting the number of rounds.

**Licence**  
Licence of hash function's code. For more details, see function's webpage.

**Webpage**  
Link to webpage provided by the authors of the function, as submitted to SHA-3 competition.

(A) passing same streams for output every time, not used  
(B) unable to get it working, not used  
(C) cannot use 128b IV (only 80b)  
(E) not implemented in EncryptorDecryptor.cpp, not used  
(F) does not work, sould be working!  
(G) seems to work in Ubuntu, TBD: win