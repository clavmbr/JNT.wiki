# Parameters for input from SPICE


| Parameter | Unit | Default Value | Minimum | Maximum | Description |
|:---|:---:|:---:|:---:|:---:|:---:|
| type | - |  1  | -1 | 1 | nMOS = 1, pMOS = -1 |
| h | m | 10n | 1n | - | Transistor height |
| w | m | 50n | 1n | - | Transistor width |
| l | m | 100n | 1n | - | Transistor channel length |
ndop
m-3
5e24
1e16
1e30
Concentração de dopantes da camada de silício
nsub
m-3
1e21
1e16
1e30
Concentração de dopantes do substrato
tox
m
2n
1n
-
Espessura do oxido de porta
tbox
m
100n
1n
-
Espessura do oxido enterrado
cox_crnr
-
2,30
0
-
Fator de correção da capacitância dos cantos

d_fims      eV
0
-
-
Ajuste do material de porta
qox
C/m2
0
0
-
Densidade de cargas fixas no oxido de porta
qbox
C/m2
0
0
-
Densidade de cargas fixas no oxido enterrado
u0
m2/(V*s)
0,01 (nMOS)
0,004 (pMOS)
0
0,15
Mobilidade de baixo campo
vsat
m/s
1,07e5(nMOS)
8,37e4(pMOS)
1e-9
-
Velocidade de saturação dos portadores
n
-
1(nMOS)
1,04(pMOS)
1,0
2,0
Fator de corpo
qc4
-
10,156
0
18,0 (𝑄𝐶3)
Parâmetro de ajuste da transição entre os modos de condução
qc5
-
8,875
0
100
Parâmetro de ajuste da transição entre os modos de condução
vdsat3
-
2
0
30
Parâmetro de ajuste da transição de VDSSat
theta
-
0
0
5
Coeficiente de degradação da mobilidade pelo campo elétrico vertical
theta2
-
0
0
5
Coeficiente de degradação da mobilidade por tensão de dreno
beta0
-
1,109(nMOS)
1,213(pMOS)
1
10
Coeficiente de degradação da mobilidade por campo elétrico horizontal
betaexp
-
0,66(nMOS
0,17(pMOS)
0
1
Dependência com a temperatura da degradação da mobilidade por



