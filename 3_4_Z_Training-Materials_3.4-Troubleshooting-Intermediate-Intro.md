# Training materials

## Most common errors

As part of the development of any type of complex software, it could be that while using your FABLE calculator, you may encounter some issues that need double-checking. Even better, this document guides you to the key elements that you should check for while using your model, as a way to find out if something might be off in some parts of the calculator.

**Tables defined/named incorrectly**

By Table, it is understood here, the formal object defined within Excel, that has distinct properties and options in a separate menu called “Table Design”. Any other Excel object (a set of columns or rows) is not a table, until it is defined as such. To define a table, you can find instructions on the Training Website, page “Model description”, box “Use of tables”. The FABLE Calculator makes all of its analyses based on the relationships between tables, hence, the names of tables are the one most important coded information to build upon. Always double-check names of tables, especially when copying them from other files. To do this, click on any cell of the formally defined table, go to the emerging menu called Table Design, and look for Properties -> Table name. Check the name that is written below, and make sure it matches the name given in an Update Package. 

**Duplicated values**

When copying data from outside sources, a common error is that the resulting data table will have some type of duplicated values. Always make sure to have one row for each individual type of unit of analysis (product [product], final product [fproduct], crop [crop] or category [prodgroup], depending on the worksheet), per year. An easy check in this regard is to select the entire table to be checked for click on Data=>Remove duplicates => Excel will suggest you to expand the selection to the other columns of the table => you should say yes. After the removal of duplicates (if any were found) you can check, for instance soybean => it should appear only once for each year from 2000 to 2050.

**Inserted columns not specified in the Update Packages**

The spirit of FABLE is to bring country teams’ preferences and heterogeneity into a more encompassing and nationally-relevant scenario analysis. Therefore, we encourage countries to add national datasets, and to modify columns and formulas to their own needs. Two exceptions to this general recommendation are: a) the Scenathon_Report tab, when the calculators are used for Scenathons, and b) when the insertion of formulas affects the calculations of other variables. An example of the latter is to insert a column in the middle of a calculation table (a table whose name starts with calc_xxx), when the newly inserted column could also be included in another previous operation, or affects in other ways previously determined operations. Thus, country teams should be very careful when they insert new columns, making sure that the newly inserted column does not alter previous calculations. 

**Total land should always remain constant**

The calculated amount of total land should have the same values for all the years, to ensure that the production does not exceed the natural limits of land available to the country, to the region, and when the aggregation of calculators is done through a Scenathon, to the planet. Total land can be found in two places, with equivalent formulas: 

Worksheet LAND, ResultsLand[Total], with the formula:
=[Cropland]+[Pasture]+[Urban]+[NewForest]+[Forest]+[OtherLand]

Worksheet 4_calc_land, calc_land[Total], with the formula:
=[CalcNewForest]+[CalcOtherLand]+[CalcForest]+[CalcUrban]+[CalcCropland]+[CalcPasture]

When total land is not constant for all the years, a first rule of thumb suggestion is to notice patterns in the differences: a) is the first year different than the rest of them?; b) are these patterns similar to some patterns in each of the elements of the formulas above? The next step, which is not always straightforward, is to analyze each of the elements of the formulas, to find out where the error might be happening. 






