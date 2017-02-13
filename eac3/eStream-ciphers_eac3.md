Table containing some useful information about the eStream candidate functions along with links to detailed information on [eStream project](http://www.ecrypt.eu.org/stream/project.html)'s website. All ciphers considered were taken from their last successful phase in the competition.

Num | Cipher | State | NumRounds | Note | Licence | Webpage
----|----|----|----|----|----|----
1 | **ABC** | no-run | - | passing same streams for output every time, not used | ? | [phase 2](http://www.ecrypt.eu.org/stream/abcp2.html) 
2 | **Achterbahn** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/achterbahnp2.html)  
3 | **CryptMT** | no-run | - | seems to work in Ubuntu, not in win | Free for noncommercial use | [phase 3](http://www.ecrypt.eu.org/stream/cryptmtp3.html)  
4 | **DECIM** | ok | 1-8 (8) | | Partly patented, but freely available | [phase 3](http://www.ecrypt.eu.org/stream/decimp3.html)
5 | **DICING** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/dicingp2.html)
6 | **Dragon** | ok | n/a | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/dragonp3.html)
7 | **Edon80** | no-run | - | cannot use 128b IV (only 80b) | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/edon80p3.html)
8 | **F-FCSR** | ok | n/a | | Free for any use | [phase 3+](http://www.ecrypt.eu.org/stream/ffcsrpf.html)
- | **Frogbit** | no-code | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/frogbit.html)
9 | **Fubuki** | ok | 1-32 (4) | | ? | [phase 1](http://www.ecrypt.eu.org/stream/cryptmtfubuki.html)
10 | **Grain** | ok | 1-13 (13) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/grainpf.html)
11 | **HC-128** | ok | 1-2 (2) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/hcpf.html)
12 | **Hermes** | ok | 1-13 (10) | | ? | [phase 2](http://www.ecrypt.eu.org/stream/hermes8p2.html)
13 | **LEX** | ok | 1-10 (10) | rounds up to 14 when altering internal constant, rounds only limit number of output bytes (4 per round), not their strength! | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/lexp3.html)
14 | **MAG** | ok | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mag.html)
15 | **MICKEY** | no-cycles | n/a | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/mickeypf.html)
16 | **Mir-1** | ok | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mir1.html)
- | **Moustique** | no-compile | - | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/mosquitop3.html)
- | **NLS** | no-compile | - | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/nlsp3.html)
- | **Phelix** | no-code | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/phelixp2.html)
- | **Polar Bear** | no-compile | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/polarbearp2.html)
17 | **Pomaranch** | ok | n/a | | Free for noncommercial use | [phase 3](http://www.ecrypt.eu.org/stream/pomaranchp3.html)
18 | **Py** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/pyp2.html)
19 | **Rabbit** | ok | n/a | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/rabbitpf.html)
20 | **Salsa20** | ok | 1-20 (20/12) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/salsa20pf.html)
21 | **SFINKS** | ok | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/sfinks.html)
22 | **SOSEMANUK** | ok | n/a | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/sosemanukpf.html)
- | **SSS** | no-code | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/sss.html)
23 | **TEA** | ok | 1-32 (32)  | not from eStream competition | No patents | [portfolio](http://www.lca.ic.unicamp.br/~jlopez/tea.pdf)
- | **TRBDK3 YAEA** | no-code | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/trbdk3.html)
24 | **Trivium** | no-compile (minGW), no-run (MSVS) | - | Should be working! | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/triviumpf.html)
25 | **TSC-4** | ok | 1-32 (32) | | does not generate any output until round 9 | [phase 2](http://www.ecrypt.eu.org/stream/tsc3p2.html)
- | **VEST** | no-code | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/vestp2.html)
26 | **WG** | ok | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/wgp2.html)
27 | **Yamb** | no-compile (minGW), ok (MSVS) | n/a | used to compile! | ? | [phase 1](http://www.ecrypt.eu.org/stream/yamb.html)
28 | **Zk-Crypt** | no-run | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/zkcryptp2.html)

**Num**  
Constant used to distinguish this function inside EACirc. For detailed usage, see [configuration of eStream project](Project-eStream-(configuration\)_eac3)

**Cipher**  
Name of the function as submitted to the eStream competition.

**State**  
Working state in EACirc - 'ok'/'no-compile'/'no-run'/'no-code'.

**NumRounds**  
If a function can be reduced in number of rounds, allowed range is stated here. Standard number of rounds is written in parentheses.

**Note**
Any further information, particularly regarding limiting the number of rounds.

**Licence**  
Licence of hash function's code. For more details, see function's webpage.

**Webpage**  
Link to webpage provided by the authors of the function, as submitted to SHA-3 competition.
