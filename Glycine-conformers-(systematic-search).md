### Test case: Planar conformers of glycine
(systematic search, no clashes removed)
![GLY](https://github.com/user-attachments/assets/139fd20f-58ff-4df5-bf05-f04c5ebfd619)

```/path/to/program/uniconf m1_00_gly.inp``` where m1_00_GLY-uni.inp is 
```
$BOND
1 5 180 180 0
5 7 180 180 0
1 3 180 180 0 
$END
$ALGO
ALGO=CONF CONNECT=WRITE 
MK=0 ITER1=1 ITER2=1  
$END
$MOLECULE
  C  0.489539550 -0.137286825  0.000000000
  O  0.415700001 -1.343866228  0.000000000
  O  1.668983011  0.530543901  0.000000000
  H  2.366598269 -0.144335929  0.000000000
  C -0.689952803  0.817171210  0.000000000
  H -0.587142605  1.473033075  0.866245499
  N -1.995924447  0.203004587  0.000000000
  H -2.079505439 -0.407088216  0.803719497
  H -2.079505439 -0.407088216 -0.803719497
  H -0.587142605  1.473033075 -0.866245499
$END
$CHARGE
$END
```
### Explanations of keywords:
- Bonds to be rotated are 1 - 5, 5 - 7, 1 - 3
- Each bond is rotated STRICTLY by 180 deg, no further variation in angle is allowed 
- ALGO=conf : conformer generation mode
- CONNECT=WRITE : connectivity file (*bond) is written, connectivity is defined automatically
- MK=0 : systematic conformational search
- ITER1=1 ITER2=1 : after generation, only 1 iteration is allowed, i.e. rigid generation
- No charges are given

#### The results are printed to file: 
[Wiki/m1_00_glyMM.xyz](https://github.com/QuantumChemistryGroup/uniconf-bin/blob/33745cc54811253fa45ed3843ee3d35551740c59/Wiki/m1_00_glyMM.xyz)