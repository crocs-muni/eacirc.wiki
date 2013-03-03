Table containing a few useful characteristics about the eStream ciphers

***

num = algorithm number used for the cipher int the config.xml file  
impl? = is the cipher implemented in EncryptorDecryptor?  
works? = is the code functuional (+comments if not)  
ronds? = can the cipher be run in reduced number of rounds? (standard round-count in parenthesis)

    num ciphername  works?  rounds
    ---------------------------------
    1   ABC         no(A)   -  
    2   Achterbahn  yes     no  
    3   CryptMT     ? (G)   -  
    4   DECIM       yes     1-8 (8)  
    5   DICING      yes     no  
    6   Dragon      yes     no  
    7   Edon80      no(C)   -  
    8   F-FCSR      yes     no  
    9   Fubuki      yes     1-32 (4)  
    10  Grain       yes     1-13 (13)  
    11  HC          yes     1-2 (2)
    12  Hermes      yes     1-13 (10)  
    13  LEX         ! (D)   1-10 (10) (up to 14 when altering internal constant)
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

(A) passing same streams for output every time, not used  
(B) unable to get it working, not used  
(C) cannot use 128b IV (only 80b)  
(D) works in Linux, not in Windows(Qt), should be working!  
(E) not implemented in EncryptorDecryptor.cpp, not used  
(F) does not work, sould be working!  
(G) seems to work in Ubuntu, TBD: win