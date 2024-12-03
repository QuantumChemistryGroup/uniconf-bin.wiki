![NaH2O6](https://github.com/user-attachments/assets/afcf364b-0fbd-47c0-82f7-289fd1511d09)

### Na+(H2O) conformer generation

```/path/to/program/uniconf m1_01_NaH2O6.inp``` where m1_01_NaH2O6.inp is 
```
$BOND
$END
$ALGO
ALGO=CONF CONNECT=WRITE DIST=1.4
STRATEGY=1 SCALE=0.55 CLUSTERPROPERTY=IXX SORT=d2
MK=33000 ITER1=100 KMEANS=100  MAXCONF=5000 COM=0
ITER2=15000 KMEANS1=10 MAXCONFPRINT=10
$END
$MOLECULE
 Na    -1.281345     0.818188     1.897845
  O    -1.257168    -1.407319     2.296882
  H    -0.882419    -1.919059     1.547883
  H    -1.138089    -1.960232     3.073918
  O     0.729343     1.909949     1.613776
  H     0.946266     2.049529     0.675611
  H     1.386786     2.395431     2.119528
  O     0.679514     1.755102    -1.221918
  H     1.028377     0.890193    -1.512061
  H     1.004601     2.398557    -1.861154
  O     1.486132    -0.943553    -1.761681
  H     1.457153    -1.227300    -2.684249
  H     2.384873    -1.152519    -1.475878
  O    -1.949370     1.340176    -0.244394
  H    -2.753802     1.500039    -0.745445
  H    -1.210338     1.605619    -0.818793
  O    -0.181451    -2.647318     0.086636
  H     0.278393    -2.128529    -0.591082
  H    -0.727456    -3.276956    -0.395425
$END
$CHARGE
           1 
   -0.752312 
    0.376141 
    0.376172 
   -0.752312 
    0.376141 
    0.376172 
   -0.752312 
    0.376141 
    0.376172 
   -0.752312 
    0.376141 
    0.376172 
   -0.752312 
    0.376141 
    0.376172 
   -0.752312 
    0.376141 
    0.376172 
$END
```
### Explanations of keywords:
- SCALE=0.55 : intrinsic parameter parameter, controlling maximum displacements of fragments relative to their starting positions,
ranging from 0 to 0.99.
- CLUSTERPROPERTY=IXX : properties for clustering, here - sorted principal moments of the whole super-molecule, i.e. 3 floats
- COM=0 : center of system. Here 0 stands for the first separate fragment (Na+), see manual.
- SORT=d2 : sorting based on the smallest average distances to the central fragment, i.e. here to Na+
- Important: charges are provided and these are crucial! I suggest computing the charges for each fragment separately. In this example for Na+ the charge is +1, for water the charges are from CHELPG.

#### The results are printed to file: 
https://github.com/QuantumChemistryGroup/uniconf-bin/blob/66953786b8e4c7e6149665b5a224d965c23d8cd5/Wiki/m1_01_NaH2O6MM.xyz


