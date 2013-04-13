Table containing some useful information about the eStream candidate functions along with links to detailed information on [eStream project](http://www.ecrypt.eu.org/stream/project.html)'s website. All ciphers considered were taken from their last successful phase in the competition.

Num | Cipher | State | NumRounds | Note | Licence | Webpage
----|----|----|----|----|----|----
1 | **ABC** | no-compile (A) | ? |  | ? | [phase 2](http://www.ecrypt.eu.org/stream/abcp2.html) 
2 | **Achterbahn** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/achterbahnp2.html)  
3 | **CryptMT** | no-compile (G) | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/cryptmtp3.html)  
4 | **DECIM** | ok | 1-8 (8) | | ? | [phase 3](http://www.ecrypt.eu.org/stream/decimp3.html)
5 | **DICING** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/dicingp2.html)
6 | **Dragon** | ok | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/dragonp3.html)
7 | **Edon80** | no-compile (C) | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/edon80p3.html)
8 | **F-FCSR** | ok | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/ffcsrp3.html)
9 | **Fubuki** | ok | 1-32 (4) | | ? | [phase 1](http://www.ecrypt.eu.org/stream/cryptmtfubuki.html)
10 | **Grain** | ok | 1-13 (13) | | ? | [phase 3](http://www.ecrypt.eu.org/stream/grainp3.html)
11 | **HC** | ok | 1-2 (2) | | ? | [phase 3](http://www.ecrypt.eu.org/stream/hcp3.html)
12 | **Hermes** | ok | 1-13 (10) | | ? | [phase 2](http://www.ecrypt.eu.org/stream/hermes8p2.html)
13 | **LEX** | ok | 1-10 (10) | rounds up to 14 when altering internal constant | ? | [phase 3](http://www.ecrypt.eu.org/stream/lexp3.html)
14 | **MAG** | ok | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mag.html)
15 | **MICKEY** | ok | n/a | | ? | [phase 3](http://www.ecrypt.eu.org/stream/mickeyp3.html)
16 | **Mir-1** | ok | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mir1.html)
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