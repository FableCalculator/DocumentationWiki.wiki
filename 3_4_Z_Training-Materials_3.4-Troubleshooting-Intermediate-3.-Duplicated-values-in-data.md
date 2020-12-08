## Training Materials

### 3.4 Troubleshooting duplicated values

The problem reported by the country team is that the Scenario of TABLE: PA_Scen of PA  Expansion creates problems with food results. The problem is shown in the following comparison of food indicators when one selects on and off respectively the relevant protected areas scenario:

![](https://user-images.githubusercontent.com/68918893/101497141-ef5b8080-396a-11eb-97d6-92ec102bed0a.png)

![](https://user-images.githubusercontent.com/68918893/101497180-fc786f80-396a-11eb-9c46-539e3e597c9f.png)

_Solution:_

_The problem was found to be duplicated rows in the table PATarget, in the worksheet Scenarios Definition. Once these duplicated rows were removed, the problem was solved._