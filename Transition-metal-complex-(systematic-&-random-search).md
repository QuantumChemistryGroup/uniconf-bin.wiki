![YIDHAX](https://github.com/user-attachments/assets/1e17e1e6-3708-4356-aa21-2b9b21789ab1)

### 1. Systematic search, no clashes removed
```/path/to/program/uniconf m1_00_yidhax.inp``` where m1_00_yidhax.inp is
```
$BOND
    1     2    60   300    30
    2    22    60   300    30
    1     9    60   300    30
    9    26   120   240    30
   17    26    60   300    30
   26    19   120   240    30
   19    23   120   240    30
   23    44   120   240    30
$END
$ALGO
ALGO=CONF CONNECT=WRITE DIST=1.5
MK=0  ITER1=1 MAXCONF=10000
ITER2=1 MAXCONFPRINT=10000
$END
$MOLECULE
 Au    -0.623543     0.068032     0.069211
  O    -0.734057    -1.999497     0.540610
  F    -0.010834    -4.653790     0.877939
  N    -2.731790     0.327416     0.437242
  F    -2.161730    -4.407946     0.559469
  O    -0.604664    -2.528827    -1.660991
  F    -0.887574    -5.124682    -1.054310
  C    -0.782565     2.040546    -0.297065
  C     1.396849    -0.075755    -0.264025
  H     1.569779    -1.139666    -0.384286
  H     1.631811     0.425053    -1.198620
  C    -3.137530     1.605425     0.271496
  C    -2.091688     2.537634    -0.128885
  C     0.217491     2.901033    -0.702760
  H     1.221933     2.532093    -0.850238
  C    -0.939018    -4.267638    -0.024393
  O     1.805769    -0.223730     2.053836
  C    -0.025078     4.254519    -0.939154
  C     3.714640     0.380236     0.616088
  H     4.240299     0.900256     1.420663
  H     3.935498     0.950614    -0.289842
  C    -0.727580    -2.790110    -0.477580
  C     4.257733    -1.033285     0.490350
  H     3.912514    -1.625824     1.339391
  H     3.843878    -1.515021    -0.397463
  C     2.207608     0.478679     0.878539
  H     1.970943     1.542040     1.017401
  C    -3.578341    -0.633082     0.803997
  H    -3.149470    -1.617924     0.917788
  C    -4.477039     1.921987     0.484426
  H    -4.822603     2.935837     0.355817
  C    -4.915331    -0.370201     1.026642
  H    -5.581182    -1.167214     1.321244
  C    -5.364178     0.932151     0.860609
  H    -6.404644     1.176294     1.025162
  C     1.074998     5.151316    -1.410294
  H     0.881687     6.191401    -1.157008
  H     1.181146     5.095991    -2.495195
  H     2.033876     4.868130    -0.980563
  C    -1.316958     4.736091    -0.752432
  H    -1.528651     5.783765    -0.922241
  C    -2.335049     3.890869    -0.358246
  H    -3.328076     4.298379    -0.227992
  C     5.775731    -1.080823     0.416849
  H     6.193992    -0.611554     1.311865
  H     6.117493    -0.473574    -0.426133
  C     6.321562    -2.491941     0.281190
  H     5.951219    -2.972722    -0.624530
  H     6.020629    -3.113009     1.125206
  H     7.410283    -2.498820     0.236962
  C     2.270826     0.341665     3.257670
  H     3.349671     0.217979     3.393777
  H     1.761642    -0.175470     4.066845
  H     2.035183     1.410964     3.318227
$END
$CHARGE
$END
```
### Explanations of keywords:
- Bonds to be rotated are 1 - 2, etc.
- Bond 1 - 2 is rotated by 60 deg (starting from 0), max angle is 300 deg, allowed variation is +/-30 deg  
- ALGO=conf : conformer generation mode
- CONNECT=WRITE : connectivity file (*bond) is written, connectivity is defined automatically
- MK=0 : systematic conformational search
- DIST=1.5 : upon generation all conformers that contain the non-bonded distance shorter than 1.5 A are removed
- ITER1=1 ITER2=1 : after generation, only 1 iteration is allowed, i.e. rigid generation
- MAXCONF=10000 : after ITER1 procedure, i.e. here after systematic generation, maximum 10 000 conformers are stored
- MAXCONFPRINT=10000 : after ITER2 procedure, maximum 10 000 conformers are printed to file
- No charges are provided
#### The results are printed to file: 
https://github.com/QuantumChemistryGroup/uniconf-bin/blob/4694ba4541502365048e6f6334938435d79d63d4/Wiki/m1_00_yidhaxMM.xyz

### 2. Systematic search, no clashes removed at ITER1, Clustering
```/path/to/program/uniconf m1_00_yidhax_CLUST.inp``` where m1_00_yidhax_CLUST.inp is
```
$BOND
    1     2    60   300    30
    2    22    60   300    30
    1     9    60   300    30
    9    26   120   240    30
   17    26    60   300    30
   26    19   120   240    30
   19    23   120   240    30
   23    44   120   240    30
$END
$ALGO
ALGO=CONF CONNECT=WRITE DIST=1.5
MK=0 STRATEGY=1 ITER1=1 KMEANS=300 MAXCONF=3000
ITER2=1000 KMEANS1=35 MAXCONFPRINT=10
$END
$MOLECULE
 Au    -0.623543     0.068032     0.069211
  O    -0.734057    -1.999497     0.540610
  F    -0.010834    -4.653790     0.877939
  N    -2.731790     0.327416     0.437242
  F    -2.161730    -4.407946     0.559469
  O    -0.604664    -2.528827    -1.660991
  F    -0.887574    -5.124682    -1.054310
  C    -0.782565     2.040546    -0.297065
  C     1.396849    -0.075755    -0.264025
  H     1.569779    -1.139666    -0.384286
  H     1.631811     0.425053    -1.198620
  C    -3.137530     1.605425     0.271496
  C    -2.091688     2.537634    -0.128885
  C     0.217491     2.901033    -0.702760
  H     1.221933     2.532093    -0.850238
  C    -0.939018    -4.267638    -0.024393
  O     1.805769    -0.223730     2.053836
  C    -0.025078     4.254519    -0.939154
  C     3.714640     0.380236     0.616088
  H     4.240299     0.900256     1.420663
  H     3.935498     0.950614    -0.289842
  C    -0.727580    -2.790110    -0.477580
  C     4.257733    -1.033285     0.490350
  H     3.912514    -1.625824     1.339391
  H     3.843878    -1.515021    -0.397463
  C     2.207608     0.478679     0.878539
  H     1.970943     1.542040     1.017401
  C    -3.578341    -0.633082     0.803997
  H    -3.149470    -1.617924     0.917788
  C    -4.477039     1.921987     0.484426
  H    -4.822603     2.935837     0.355817
  C    -4.915331    -0.370201     1.026642
  H    -5.581182    -1.167214     1.321244
  C    -5.364178     0.932151     0.860609
  H    -6.404644     1.176294     1.025162
  C     1.074998     5.151316    -1.410294
  H     0.881687     6.191401    -1.157008
  H     1.181146     5.095991    -2.495195
  H     2.033876     4.868130    -0.980563
  C    -1.316958     4.736091    -0.752432
  H    -1.528651     5.783765    -0.922241
  C    -2.335049     3.890869    -0.358246
  H    -3.328076     4.298379    -0.227992
  C     5.775731    -1.080823     0.416849
  H     6.193992    -0.611554     1.311865
  H     6.117493    -0.473574    -0.426133
  C     6.321562    -2.491941     0.281190
  H     5.951219    -2.972722    -0.624530
  H     6.020629    -3.113009     1.125206
  H     7.410283    -2.498820     0.236962
  C     2.270826     0.341665     3.257670
  H     3.349671     0.217979     3.393777
  H     1.761642    -0.175470     4.066845
  H     2.035183     1.410964     3.318227
$END
$CHARGE
$END
```
### Explanations of additional keywords:
- STRATEGY=1 : After ITER2 additional (second) clustering is done, the results are printed
- MAXCONF=3000 KMEANS=300 : After ITER1 all conformers are sorted based on their energies, and the first 3000 are taken 
and send to clustering with the number of clusters NCLUST=300. The most stable structure of each cluster is then passed to ITER2.
- ITER2=1000 : each structure at ITER2 is optimized in the UFF-like potential with the number of steps of 1000
- KMEANS1=35 : all optimized after ITER2 structures are clustered again with NCLUST = 35
- MAXCONFPRINT=10 : 10 most stable structures are printed to file.
#### The results are printed to file: 
https://github.com/QuantumChemistryGroup/uniconf-bin/blob/f9887ddf0426ced75d13374699b97fcaeddc44e4/Wiki/m1_00_yidhax_CLUSTMM.xyz

### 3. Random search, clashes removed at ITER1, Clustering
```/path/to/program/uniconf m1_00_yidhax_CLUST_MK.inp``` where m1_00_yidhax_CLUST_MK.inp is
```
$BOND
    1     2    60   300    30
    2    22    60   300    30
    1     9    60   300    30
    9    26   120   240    30
   17    26    60   300    30
   26    19   120   240    30
   19    23   120   240    30
   23    44   120   240    30
$END
$ALGO
ALGO=CONF CONNECT=WRITE DIST=1.5
MK=1000 STRATEGY=1 ITER1=55 KMEANS=55 MAXCONF=500
ITER2=1000 KMEANS1=10 MAXCONFPRINT=5
$END
$MOLECULE
 Au    -0.623543     0.068032     0.069211
  O    -0.734057    -1.999497     0.540610
  F    -0.010834    -4.653790     0.877939
  N    -2.731790     0.327416     0.437242
  F    -2.161730    -4.407946     0.559469
  O    -0.604664    -2.528827    -1.660991
  F    -0.887574    -5.124682    -1.054310
  C    -0.782565     2.040546    -0.297065
  C     1.396849    -0.075755    -0.264025
  H     1.569779    -1.139666    -0.384286
  H     1.631811     0.425053    -1.198620
  C    -3.137530     1.605425     0.271496
  C    -2.091688     2.537634    -0.128885
  C     0.217491     2.901033    -0.702760
  H     1.221933     2.532093    -0.850238
  C    -0.939018    -4.267638    -0.024393
  O     1.805769    -0.223730     2.053836
  C    -0.025078     4.254519    -0.939154
  C     3.714640     0.380236     0.616088
  H     4.240299     0.900256     1.420663
  H     3.935498     0.950614    -0.289842
  C    -0.727580    -2.790110    -0.477580
  C     4.257733    -1.033285     0.490350
  H     3.912514    -1.625824     1.339391
  H     3.843878    -1.515021    -0.397463
  C     2.207608     0.478679     0.878539
  H     1.970943     1.542040     1.017401
  C    -3.578341    -0.633082     0.803997
  H    -3.149470    -1.617924     0.917788
  C    -4.477039     1.921987     0.484426
  H    -4.822603     2.935837     0.355817
  C    -4.915331    -0.370201     1.026642
  H    -5.581182    -1.167214     1.321244
  C    -5.364178     0.932151     0.860609
  H    -6.404644     1.176294     1.025162
  C     1.074998     5.151316    -1.410294
  H     0.881687     6.191401    -1.157008
  H     1.181146     5.095991    -2.495195
  H     2.033876     4.868130    -0.980563
  C    -1.316958     4.736091    -0.752432
  H    -1.528651     5.783765    -0.922241
  C    -2.335049     3.890869    -0.358246
  H    -3.328076     4.298379    -0.227992
  C     5.775731    -1.080823     0.416849
  H     6.193992    -0.611554     1.311865
  H     6.117493    -0.473574    -0.426133
  C     6.321562    -2.491941     0.281190
  H     5.951219    -2.972722    -0.624530
  H     6.020629    -3.113009     1.125206
  H     7.410283    -2.498820     0.236962
  C     2.270826     0.341665     3.257670
  H     3.349671     0.217979     3.393777
  H     1.761642    -0.175470     4.066845
  H     2.035183     1.410964     3.318227
$END
$CHARGE
$END
```
### Explanations of additional keywords:
MK=1000 : 1000 conformers are formed by random torsion angle values ascribed to all rotatable bonds

#### The results are printed to file: 
https://github.com/QuantumChemistryGroup/uniconf-bin/blob/23ad13d486002674f3b0a79c9e5679abaf019f54/Wiki/m1_00_yidhax_CLUST_MK.xyz