## Training Materials

### 3.4 Troubleshooting land differences in various years

Problem statement: The other land category drops between 2010 and 2015 in a strange way i.e. the drop is much higher than for the other periods

![](https://user-images.githubusercontent.com/68918893/101494428-9dfdc200-3967-11eb-9d73-d157b91bed75.png)

Is this normal? What would create this difference between 2010 and 2015? How would you fix it? 


**Proposed solution:**

_As can be see in the above graphs of land use change, there are two abrupt increases/decreases of land use change for different types of land, and for two specific years. In the overall trend of the pathway of land use change, a general rule of thumb is that there should not be drastic increases of any quantity, unless these are expected by the assumptions and changes that the country team has included in the preparation of the pathway. If the country team cannot trace these sudden unexpected changes within their narrative, it is likely that they are errors in the calculator that should be eradicated to guarantee the best validity of the results._

 _A first rule of thumb to erradicate these errors is to trace back the formulas, starting from the graphed results of the LAND worksheet, back to 4_calc-land and its source data, all the way to the Scenarios definition and historical data. In one of the cases above, the difference in 2015 was partially explained by the afforestation scenario chosen by the country team, and its related implementation decisions (shifter, coefficient, timing)._

_When this has been done, and no apparent source of the inconsistent data appears, the next suggestion is to follow the calculation of land cover types done in the table calc_land_cor, reasoning their logic, what they are calculating, and how they affect each other. Of additional help is the table ChkCrops, which enlists side by side the most important indicators that can be used for troubleshooting, as is explained in the relevant section. The last rule of thumb for dealing with inconsistent data, is, when no others have given any apparent solution, to carry out a comparison of scenarios. The easiest way to compare scenarios is to first select all the scenarios with “No change” options, copy and paste the graphs in question in a separate document, and then change each relevant scenario at a time, copying and pasting the resulting graphs, unitl there is one graph that explains the large change. This will give some light as to the source of the problem._

_For one of the problems above, we present below a flow chart of the troubleshooting processes carried out._

![](https://user-images.githubusercontent.com/68918893/101494874-28462600-3968-11eb-9803-a633e73d68ee.png)


_The first step in deducing what was going wrong in the calculation of Other Natural Land, or “Otherland”, was to go to its main indicator, calc_land_cor[CalcOtherLand]. By looking at its components, it was clear that the next indicator to investigate was the change in other natural land [ExpOtherLand], which showed a decrease between 2010 and 2015 of 799 kha, exactly the amount that was showing as inconsistent in the graph above. 
So our objective became to decompose this quantity, and investigate what were its main components._

_As can be seen in the Figure above, the main components of the [ExpOtherLand] are three: the total expansion of productive area [MaxExpansion] minus the expansion of the productive area that occurred inside of the forests, the reduction of productive land [Reduction] and the afforestation of other natural land [AfforOtherland]. An analysis of the relations of these indicators with the stock of Other Natural land was undertaken: how the expansion/reduction of each of the components affects the expansion/reduction of the stock of Otherland, following the respective signs and concepts. A resulting conclusion is, if our problem is a reduction of other natural land (-799 kha), then only two components could add to this: an expansion of productive area or afforestation on other natural land. Checking the respective indicators, we see that afforestation did account for some of the decrease of the stock of other natural land (for 192 kha, according to the country team’s scenario definition), but not all of it. In fact, the component that accounted most for the reduction of other natural land was the expansion of productive land (of 607 kha), which was best explained by the expansion of cropland (377 kha)._

_The expansion of productive land [MaxExpansion] is explained by three components: the expansionof pasture, cropland and urban areas. Of these three, the highest and atypical increase for the same years of the problem, between 2010 and 2015, was an increase of 377 kha in cropland area. This indicator [ExpCropland] is explained by four components: the maximum and targeted cropland expansion, the computed cropland area at the end of the period, the initial cropland area at the beginning of the period and the afforestation which occurs on cropland area. Tracing such sudden increase of 377 within ExpCropland led us finally to the connection to calc_crops that was the root of this increase, calc_crops[PlantArea]. In the table of calc_crops, the analysis takes us to the product and crop level, so the question for this table was: what are the differences in PlantArea that explain the sudden jump of 377 kha between 2010 and 2015, and which crops are responsible for this change. Three products were the main culprits of error, their production changing as follows:_

![](https://user-images.githubusercontent.com/68918893/101495114-6c392b00-3968-11eb-8235-e9bae94047c7.png)

_Such change of 278 kha of PlantArea between 2010 and 2015 explained most of the sudden change of 377 kha mentioned above and was atypical in comparison with the rest of the years analyzed. Delving into what caused this change for these products, it was found that there was an error in the way the calculator incorporated feed into the calculated consumption of all products. Once this error was fixed, the numbers above improved._











