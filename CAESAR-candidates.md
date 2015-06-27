Comprehensive table of CAESAR candidates, their implementation and compilation status within EACirc. Further details about the competition can be found on [official homepage](http://competitions.cr.yp.to/caesar.html). All the implementations were taken from the [SUPERCOP repository](http://github.com/floodyberry/supercop) (a [benchmarking project](http://bench.cr.yp.to/supercop.html) by [VAMPIRE](http://hyperelliptic.org/ECRYPTII/vampire/)).

Designers are advised that many existing applications use 80-bit, 128-bit, or 256-bit keys; 96-bit or 104-bit public message numbers; 0-bit secret message numbers; and 32, 64, 96, 128, or 160 extra bits (used for authentication) in ciphertext compared to plaintext. However, submissions are not required to support these sizes, and are not limited to these sizes. The maximal supported length of plaintext and associated data must be at least 64 kB.

Each submission specifies a family of authenticated ciphers. Family members may vary in external parameters such as key length, and may vary in submission-defined parameters such as the number of "rounds". However, a submission is also permitted to specify a family containing just 1 authenticated cipher. Each submission requires disclosure of all parts (although some parts may remain patented despite disclosure).

Num | Candidate | Key length | Max tag length | Status | Notes
----|----|----|----|----|----
1 | **ACORN** | 128 | 128 | Ok | 
2 | **++AE** | 128 | 128 | Ok, needs OpenSSL | 
3 | **++AE** | 128 | 64 | Ok, needs OpenSSL | 
4 | **++AE** | 128 | 96 | Ok, needs OpenSSL | 
5 | **++AE** | 192 | 128 | Ok, needs OpenSSL | 
6 | **++AE** | 192 | 64 | Ok, needs OpenSSL | 
7 | **++AE** | 192 | 96 | Ok, needs OpenSSL | 
8 | **++AE** | 256 | 128 | Ok, needs OpenSSL | 
9 | **++AE** | 256 | 64 | Ok, needs OpenSSL | 
10 | **++AE** | 256 | 96 | Ok, needs OpenSSL | 
11 | **AEGIS** | 128 | 128 | Ok | 
12 | **AEGIS** | 1024 | 128 | Ok | 
13 | **AEGIS** | 256 | 128 | Ok | 
14 | **AVALANCHE** | 384 | 384 | Not compiling | 
15 | **AES-CPFB** | 128 | 128 | Not compiling | 
16 | **AES-GCM** | 128 | 128 | Ok | 
17 | **Marble** | 128 | 128 | Ok | 
18 | **CLOC** | 128 | 64 | Ok | 
19 | **SILC** | 128 | 64 | Not compiling | 
20 | **CLOC** | 128 | 64 | Ok | 
21 | **SILC** | 128 | 64 | Not compiling | 
22 | **AES-OTR** | 128 | 128 | Ok | 
23 | **AES-OTR** | 128 | 128 | Ok | 
24 | **POET** | 128 | 128 | Ok | 
25 | **POET** | 128 | 128 | Ok | 
26 | **AVALANCHE** | 448 | 384 | Not compiling | 
27 | **AVALANCHE** | 518 | 384 | Not compiling | 
28 | **AES-CPFB** | 256 | 128 | Ok | 
29 | **AES-GCM** | 256| 128 | Ok | 
30 | **AES-OTR** | 256 | 128 | Ok | 
31 | **AES-OTR** | 256 | 128 | Ok | 
32 | **AES-COPA** | 128 | 128 | Ok | 
33 | **AES-JAMBU** | 128 | 64 | Ok | 
34 | **AEZ** | 128 | 128 | Ok | v1
35 | **AEZ** | 128 | 128 | Ok | v3
36 | **Artemia** | 128 | 352 | Ok | 
37 | **Artemia** | 256 | 608 | Ok | 
38 | **Ascon** | 128 | 128 | Ok | 
39 | **Ascon** | 96 | 96 | Ok | 
40 | **Calico** | 384 | 64 | Ok | 
41 | **CBA** | 128 | 32 | Ok | 
42 | **CBA** | 256 | 96 | Ok | 
43 | **CBA** | 128 | 32 | Ok | 
44 | **CBA** | 128 | 64 | Ok | 
45 | **CBA** | 128 | 64 | Ok | 
46 | **CBA** | 128 | 64 | Ok | 
47 | **CBA** | 128 | 96 | Ok | 
48 | **CBA** | 128 | 96 | Ok | 
49 | **CBA** | 128 | 96 | Ok | 
50 | **CBA** | 192 | 64 | Ok | 
51 | **AES-CMCC** | 640 | 16 | Ok | 
52 | **AES-CMCC** | 640 | 16 | Ok | 
53 | **AES-CMCC** | 640 | 32 | Ok | 
54 | **AES-CMCC** | 640 | 32 | Ok | 
55 | **AES-CMCC** | 640 | 64 | Ok | 
57 | **Deoxys** | 128 | 128 | Ok | 
58 | **Deoxys** | 256 | 128 | Ok | 
59 | **Deoxys** | 128 | 128 | Ok | 
60 | **Deoxys** | 256 | 128 | Ok | 
61 | **ELmD** | 128 | 320 | Ok | 
62 | **ELmD** | 128 | 192 | Ok | 
63 | **ELmD** | 128 | 4416 | Ok | 
64 | **ELmD** | 128 | 4288 | Ok | 
65 | **ELmD** | 128 | 320 | Ok | 
66 | **ELmD** | 128 | 192 | Ok | 
67 | **ELmD** | 128 | 4416 | Ok | 
68 | **ELmD** | 128 | 4288 | Ok | 
69 | **Enchilada** | 256 | 256 | Ok | 
70 | **Enchilada** | 256 | 128 | Not compiling | 
71 | **HS1-SIV** | 256 | 256 | Ok | 
72 | **HS1-SIV** | 128 | 64 | Ok | 
73 | **HS1-SIV** | 128 | 128 | Ok | 
74 | **ICEPOLE** | 128 | 128 | Ok | 
75 | **ICEPOLE** | 128 | 256 | Ok | 
76 | **ICEPOLE** | 256 | 128 | Ok | 
77 | **iFeed[AES]** | 128 | 128 | Ok | 
78 | **iFeed[AES]** | 128 | 128 | Ok | 
79 | **SCREAM** | 128 | 128 | Ok | 
80 | **SCREAM** | 128 | 128 | Ok | 
81 | **SCREAM** | 128 | 128 | Ok | 
82 | **SCREAM** | 128 | 128 | Ok | 
83 | **Joltik** | 128 | 64 | Not processed | 
84 | **Joltik** | 64 | 64 | Not processed | 
85 | **Joltik** | 80 | 64 | Not processed | 
86 | **Joltik** | 96 | 64 | Not processed | 
87 | **Joltik** | 128 | 64 | Not processed | 
88 | **Joltik** | 64 | 64 | Not processed | 
89 | **Joltik** | 80 | 64 | Not processed | 
90 | **Joltik** | 96 | 64 | Not processed | 
91 | **Julius** | 128 | 256 | Not processed | 
92 | **Ketje** | 96 | 96 | Not processed | 
93 | **Ketje** | 128 | 128 | Not processed | 
94 | **KIASU** | 128 | 128 | Not processed | 
95 | **KIASU** | 128 | 128 | Not processed | 
96 | **LAC** | 80 | 64 | Not processed | 
97 | **Keyak** | 128 | 128 | Not processed | 
98 | **SILC** | 80 | 32 | Not processed | 
99 | **Minalpher** | 128 | 384 | Not processed | 
100 | **MORUS** | 128 | 128 | Not processed | 
101 | **MORUS** | 256 | 128 | Not processed | 
102 | **MORUS** | 128 | 128 | Not processed | 
103 | **NORX** | 128 | 128 | Not processed | 
104 | **NORX** | 128 | 128 | Not processed | 
105 | **NORX** | 256 | 256 | Not processed | 
106 | **NORX** | 256 | 256 | Not processed | 
107 | **NORX** | 256 | 256 | Not processed | 
108 | **Keyak** | 128 | 128 | Not processed | 
109 | **OMD** | 128 | 128 | Not processed | 
110 | **OMD** | 128 | 64 | Not processed | 
111 | **OMD** | 128 | 96 | Not processed | 
112 | **OMD** | 128 | 64 | Not processed | 
113 | **OMD** | 256 | 160 | Not processed | 
114 | **OMD** | 256 | 256 | Not processed | 
115 | **OMD** | 256 | 256 | Not processed | 
116 | **OMD** | 256 | 256 | Not processed | 
117 | **OMD** | 512 | 256 | Not processed | 
118 | **PAEQ** | 128 | 128 | Not processed | 
119 | **PAEQ** | 128 | 512 | Not processed | 
120 | **PAEQ** | 128 | 512 | Not processed | 
121 | **PAEQ** | 160 | 160 | Not processed | 
122 | **PAEQ** | 64 | 64 | Not processed | 
123 | **PAEQ** | 80 | 80 | Not processed | 
124 | **π-Cipher** | 96 | 256 | Not processed | 
125 | **π-Cipher** | 128 | 256 | Not processed | 
126 | **π-Cipher** | 128 | 512 | Not processed | 
127 | **π-Cipher** | 256 | 512 | Not processed | 
128 | **π-Cipher** | 128 | 1024 | Not processed | 
129 | **π-Cipher** | 256 | 1024 | Not processed | 
130 | **π-Cipher** | 256 | 512 | Not processed | 
131 | **π-Cipher** | 256 | 512 | Not processed | 
132 | **POLAWIS** | ? | ? | Not processed | 
133 | **PAES** | 128 | 128 | Not processed | 
134 | **SILC** | 80 | 32 | Not processed | 
135 | **PRIMATEs** | 240 | 352 | Not processed | 
136 | **PRIMATEs** | 160 | 232 | Not processed | 
137 | **PRIMATEs** | 120 | 120 | Not processed | 
138 | **PRIMATEs** | 80 | 80 | Not processed | 
139 | **PRIMATEs** | 120 | 120 | Not processed | 
140 | **PRIMATEs** | 80 | 80 | Not processed | 
141 | **Prøst** | 128 | 256 | Not processed | 
142 | **Prøst** | 256 | 384 | Not processed | 
143 | **Prøst** | 256 | 384 | Not processed | 
144 | **Prøst** | 256 | 512 | Not processed | 
145 | **Prøst** | 512 | 768 | Not processed | 
146 | **Prøst** | 512 | 768 | Not processed | 
147 | **Raviyoyla** | 256 | 512 | Not processed | 
148 | **Keyak** | 128 | 128 | Not processed | 
149 | **Sablier** | 80 | 32 | Not processed | 
150 | **SCREAM** | 128 | 128 | Not processed | 
151 | **SCREAM** | 128 | 128 | Not processed | 
152 | **SCREAM** | 128 | 128 | Not processed | 
153 | **SCREAM** | 128 | 128 | Not processed | 
154 | **Keyak** | 128 | 128 | Not processed | 
155 | **SHELL** | 128 | 128 | Not processed | 
156 | **SHELL** | 128 | 128 | Not processed | 
157 | **SHELL** | 128 | 128 | Not processed | 
158 | **SHELL** | 128 | 128 | Not processed | 
159 | **SHELL** | 128 | 128 | Not processed | 
160 | **SHELL** | 128 | 128 | Not processed | 
161 | **SHELL** | 128 | 128 | Not processed | 
162 | **SHELL** | 128 | 128 | Not processed | 
163 | **SHELL** | 128 | 128 | Not processed | 
164 | **SHELL** | 128 | 128 | Not processed | 
165 | **Silver** | 128 | 128 | Not processed | 
166 | **STRIBOB** | 192 | 128 | Not processed | 
167 | **Tiaoxin** | 128 | 128 | Not processed | 
168 | **TriviA-ck** | 128 | 128 | Not processed | 
169 | **TriviA-ck** | 128 | 4194432 | Not processed | 
170 | **CLOC** | 80 | 32 | Not processed | 
171 | **Wheesht** | 512 | 256 | Not processed | 
172 | **Wheesht** | 512 | 256 | Not processed | 
173 | **Wheesht** | 512 | 256 | Not processed | 
174 | **Wheesht** | 512 | 256 | Not processed | 
175 | **YAES** | 128 | 128 | Not processed | 