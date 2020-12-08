## Training Materials

### 3.4 Troubleshooting land differences with historical data

A country team had problems with the match of Other Land and Pastureland cover types with historical data, as follows:

![](https://user-images.githubusercontent.com/68918893/101496383-ff269500-3969-11eb-841d-e9d08c01e9bf.png)

The validation reports generated for the country team pointed to several problems with their FABLE calculator. Most of these were fixed, but still, the mismatch of land cover remained. An in-depth review of the various indicators that formed the calculations of  Pastureland was carried out, and the problem was found to be a rather gross estimation of the livestock historical productivity shifter in 2050 compared to 2000. For most of the FABLE country teams, such livestock productivity shifters are calculated at the level of ANIMAL (cattle, chickens, pigs, sheep_goats). For this country team, however, it was found that this level of scaling resulted in rather low values of the shifters, which then resulted in higher values of livestock herd, and thus pasture land needed. 

_The following change was suggested:_

![](https://user-images.githubusercontent.com/68918893/101496501-22514480-396a-11eb-9906-d8b1d7c8ba17.png)

_Correcting the calculation of the livestock productivity shifter at the level of product (i.e. pork instead of pigs, milk instead of cattle, etc), allowed the calculated herd and pasture values to match very well with historical values, improving the calibration of the calculator as follows:_

![](https://user-images.githubusercontent.com/68918893/101496576-385f0500-396a-11eb-94c0-dbcd5c889ff6.png)

