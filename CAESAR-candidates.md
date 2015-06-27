Comprehensive table of CAESAR candidates, their implementation and compilation status within EACirc. Further details about the competition can be found on [official homepage](http://competitions.cr.yp.to/caesar.html). All the implementations were taken from the [SUPERCOP repository](http://github.com/floodyberry/supercop) (a [benchmarking project](http://bench.cr.yp.to/supercop.html) by [VAMPIRE](http://hyperelliptic.org/ECRYPTII/vampire/)).

Designers are advised that many existing applications use 80-bit, 128-bit, or 256-bit keys; 96-bit or 104-bit public message numbers; 0-bit secret message numbers; and 32, 64, 96, 128, or 160 extra bits (used for authentication) in ciphertext compared to plaintext. However, submissions are not required to support these sizes, and are not limited to these sizes. The maximal supported length of plaintext and associated data must be at least 64 kB.

Each submission specifies a family of authenticated ciphers. Family members may vary in external parameters such as key length, and may vary in submission-defined parameters such as the number of "rounds". However, a submission is also permitted to specify a family containing just 1 authenticated cipher.

Licence? 

Num | Candidate | Key length | Tag length | Status | Notes
----|----|----|----|----|----
1 | **ACORN** | 128 | ? | Not processed | 
2 | **++AE** | 128 | 128 | Not processed | 
3 | **++AE** | 128 | 64 | Not processed | 
4 | **++AE** | 128 | 96 | Not processed | 
5 | **++AE** | 192 | 128 | Not processed | 
6 | **++AE** | 192 | 64 | Not processed | 
7 | **++AE** | 192 | 96 | Not processed | 
8 | **++AE** | 256 | 128 | Not processed | 
9 | **++AE** | 256 | 64 | Not processed | 
10 | **++AE** | 256 | 96 | Not processed | 
11 | **AEGIS128** |  |  | Not processed | 
12 | **AEGIS128L** |  |  | Not processed | 
13 | **AEGIS256** |  |  | Not processed | 
14 | **AES128AVALANCHEV1** |  |  | Not processed | 
15 | **AES128CPFBV1** |  |  | Not processed | 
16 | **AES128GCMV1** |  |  | Not processed | 
17 | **AES128MARBLE4RV1** |  |  | Not processed | 
18 | **AES128N12CLOCV1** |  |  | Not processed | 
19 | **AES128N12SILCV1** |  |  | Not processed | 
20 | **AES128N8CLOCV1** |  |  | Not processed | 
21 | **AES128N8SILCV1** |  |  | Not processed | 
22 | **AES128OTRPV1** |  |  | Not processed | 
23 | **AES128OTRSV1** |  |  | Not processed | 
24 | **AES128POETV1AES128** |  |  | Not processed | 
25 | **AES128POETV1AES4** |  |  | Not processed | 
26 | **AES192AVALANCHEV1** |  |  | Not processed | 
27 | **AES256AVALANCHEV1** |  |  | Not processed | 
28 | **AES256CPFBV1** |  |  | Not processed | 
29 | **AES256GCMV1** |  |  | Not processed | 
30 | **AES256OTRPV1** |  |  | Not processed | 
31 | **AES256OTRSV1** |  |  | Not processed | 
32 | **AESCOPAV1** |  |  | Not processed | 
33 | **AESJAMBUV1** |  |  | Not processed | 
34 | **AEZV1** |  |  | Not processed | 
35 | **AEZV3** |  |  | Not processed | 
36 | **ARTEMIA128V1** |  |  | Not processed | 
37 | **ARTEMIA256V1** |  |  | Not processed | 
38 | **ASCON128V1** |  |  | Not processed | 
39 | **ASCON96V1** |  |  | Not processed | 
40 | **CALICOV8** |  |  | Not processed | 
41 | **CBA1** |  |  | Not processed | 
42 | **CBA10** |  |  | Not processed | 
43 | **CBA2** |  |  | Not processed | 
44 | **CBA3** |  |  | Not processed | 
45 | **CBA4** |  |  | Not processed | 
46 | **CBA5** |  |  | Not processed | 
47 | **CBA6** |  |  | Not processed | 
48 | **CBA7** |  |  | Not processed | 
49 | **CBA8** |  |  | Not processed | 
50 | **CBA9** |  |  | Not processed | 
51 | **CMCC22V1** |  |  | Not processed | 
52 | **CMCC24V1** |  |  | Not processed | 
53 | **CMCC42V1** |  |  | Not processed | 
54 | **CMCC44V1** |  |  | Not processed | 
55 | **CMCC84V1** |  |  | Not processed | 
57 | **DEOXYSEQ128128V1** |  |  | Not processed | 
58 | **DEOXYSEQ256128V1** |  |  | Not processed | 
59 | **DEOXYSNEQ128128V1** |  |  | Not processed | 
60 | **DEOXYSNEQ256128V1** |  |  | Not processed | 
61 | **ELMD1000V1** |  |  | Not processed | 
62 | **ELMD1001V1** |  |  | Not processed | 
63 | **ELMD101270V1** |  |  | Not processed | 
64 | **ELMD101271V1** |  |  | Not processed | 
65 | **ELMD500V1** |  |  | Not processed | 
66 | **ELMD501V1** |  |  | Not processed | 
67 | **ELMD51270V1** |  |  | Not processed | 
68 | **ELMD51271V1** |  |  | Not processed | 
69 | **ENCHILADA128V1** |  |  | Not processed | 
70 | **ENCHILADA256V1** |  |  | Not processed | 
71 | **HS1SIVHIV1** |  |  | Not processed | 
72 | **HS1SIVLOV1** |  |  | Not processed | 
73 | **HS1SIVV1** |  |  | Not processed | 
74 | **ICEPOLE128AV1** |  |  | Not processed | 
75 | **ICEPOLE128V1** |  |  | Not processed | 
76 | **ICEPOLE256AV1** |  |  | Not processed | 
77 | **IFEEDAES128N104V1** |  |  | Not processed | 
78 | **IFEEDAES128N96V1** |  |  | Not processed | 
79 | **ISCREAM12V1** |  |  | Not processed | 
80 | **ISCREAM12V2** |  |  | Not processed | 
81 | **ISCREAM14V1** |  |  | Not processed | 
82 | **ISCREAM14V2** |  |  | Not processed | 
83 | **JOLTIKEQ12864V1** |  |  | Not processed | 
84 | **JOLTIKEQ6464V1** |  |  | Not processed | 
85 | **JOLTIKEQ8048V1** |  |  | Not processed | 
86 | **JOLTIKEQ9696V1** |  |  | Not processed | 
87 | **JOLTIKNEQ12864V1** |  |  | Not processed | 
88 | **JOLTIKNEQ6464V1** |  |  | Not processed | 
89 | **JOLTIKNEQ8048V1** |  |  | Not processed | 
90 | **JOLTIKNEQ9696V1** |  |  | Not processed | 
91 | **JULIUSV1DRAFT** |  |  | Not processed | 
92 | **KETJEJRV1** |  |  | Not processed | 
93 | **KETJESRV1** |  |  | Not processed | 
94 | **KIASUEQ128V1** |  |  | Not processed | 
95 | **KIASUNEQ128V1** |  |  | Not processed | 
96 | **LACV1** |  |  | Not processed | 
97 | **LAKEKEYAKV1** |  |  | Not processed | 
98 | **LED80N6SILCV1** |  |  | Not processed | 
99 | **MINALPHERV1** |  |  | Not processed | 
100 | **MORUS1280128V1** |  |  | Not processed | 
101 | **MORUS1280256V1** |  |  | Not processed | 
102 | **MORUS640128V1** |  |  | Not processed | 
103 | **NORX3241V1** |  |  | Not processed | 
104 | **NORX3261V1** |  |  | Not processed | 
105 | **NORX6441V1** |  |  | Not processed | 
106 | **NORX6444V1** |  |  | Not processed | 
107 | **NORX6461V1** |  |  | Not processed | 
108 | **OCEANKEYAKV1** |  |  | Not processed | 
109 | **OMDSHA256K128N96TAU128V1** |  |  | Not processed | 
110 | **OMDSHA256K128N96TAU64V1** |  |  | Not processed | 
111 | **OMDSHA256K128N96TAU96V1** |  |  | Not processed | 
112 | **OMDSHA256K192N104TAU128V1** |  |  | Not processed | 
113 | **OMDSHA256K256N104TAU160V1** |  |  | Not processed | 
114 | **OMDSHA256K256N248TAU256V1** |  |  | Not processed | 
115 | **OMDSHA512K128N128TAU128V1** |  |  | Not processed | 
116 | **OMDSHA512K256N256TAU256V1** |  |  | Not processed | 
117 | **OMDSHA512K512N256TAU256V1** |  |  | Not processed | 
118 | **PAEQ128** |  |  | Not processed | 
119 | **PAEQ128T** |  |  | Not processed | 
120 | **PAEQ128TNM** |  |  | Not processed | 
121 | **PAEQ160** |  |  | Not processed | 
122 | **PAEQ64** |  |  | Not processed | 
123 | **PAEQ80** |  |  | Not processed | 
124 | **PI16CIPHER096V1** |  |  | Not processed | 
125 | **PI16CIPHER128V1** |  |  | Not processed | 
126 | **PI32CIPHER128V1** |  |  | Not processed | 
127 | **PI32CIPHER256V1** |  |  | Not processed | 
128 | **PI64CIPHER128V1** |  |  | Not processed | 
129 | **PI64CIPHER256V1** |  |  | Not processed | 
130 | **PI64CIPHER256V1ONEROUND** |  |  | Not processed | 
131 | **PI64CIPHER256V1TWOROUNDS** |  |  | Not processed | 
132 | **POLAWISV1** |  |  | Not processed | 
133 | **PPAEV11** |  |  | Not processed | 
134 | **PRESENT80N6SILCV1** |  |  | Not processed | 
135 | **PRIMATESV1APE120** |  |  | Not processed | 
136 | **PRIMATESV1APE80** |  |  | Not processed | 
137 | **PRIMATESV1GIBBON120** |  |  | Not processed | 
138 | **PRIMATESV1GIBBON80** |  |  | Not processed | 
139 | **PRIMATESV1HANUMAN120** |  |  | Not processed | 
140 | **PRIMATESV1HANUMAN80** |  |  | Not processed | 
141 | **PROEST128APEV1** |  |  | Not processed | 
142 | **PROEST128COPAV1** |  |  | Not processed | 
143 | **PROEST128OTRV1** |  |  | Not processed | 
144 | **PROEST256APEV1** |  |  | Not processed | 
145 | **PROEST256COPAV1** |  |  | Not processed | 
146 | **PROEST256OTRV1** |  |  | Not processed | 
147 | **RAVIYOYLAV1** |  |  | Not processed | 
148 | **RIVERKEYAKV1** |  |  | Not processed | 
149 | **SABLIERV1** |  |  | Not processed | 
150 | **SCREAM10V1** |  |  | Not processed | 
151 | **SCREAM10V2** |  |  | Not processed | 
152 | **SCREAM12V1** |  |  | Not processed | 
153 | **SCREAM12V2** |  |  | Not processed | 
154 | **SEAKEYAKV1** |  |  | Not processed | 
155 | **SHELLAES128V1D4N64** |  |  | Not processed | 
156 | **SHELLAES128V1D4N80** |  |  | Not processed | 
157 | **SHELLAES128V1D5N64** |  |  | Not processed | 
158 | **SHELLAES128V1D5N80** |  |  | Not processed | 
159 | **SHELLAES128V1D6N64** |  |  | Not processed | 
160 | **SHELLAES128V1D6N80** |  |  | Not processed | 
161 | **SHELLAES128V1D7N64** |  |  | Not processed | 
162 | **SHELLAES128V1D7N80** |  |  | Not processed | 
163 | **SHELLAES128V1D8N64** |  |  | Not processed | 
164 | **SHELLAES128V1D8N80** |  |  | Not processed | 
165 | **SILVERV1** |  |  | Not processed | 
166 | **STRIBOB192R1** |  |  | Not processed | 
167 | **TIAOXINV1** |  |  | Not processed | 
168 | **TRIVIA0V1** |  |  | Not processed | 
169 | **TRIVIA128V1** |  |  | Not processed | 
170 | **TWINE80N6CLOCV1** |  |  | Not processed | 
171 | **WHEESHTV1MR3FR1T128** |  |  | Not processed | 
172 | **WHEESHTV1MR3FR1T256** |  |  | Not processed | 
173 | **WHEESHTV1MR3FR3T256** |  |  | Not processed | 
174 | **WHEESHTV1MR5FR7T256** |  |  | Not processed | 
175 | **YAES128V2** |  |  | Not processed | 