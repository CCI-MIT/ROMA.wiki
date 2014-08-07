This page shows the steps to create a new simulation based on one of the existing models (Excel/Vensim).
***

# Add the simulation to ROMA

The code to add a new simulation to ROMA based on existing models and either a combined spreadsheet as created by [this article](../wiki/Models:-Stanford-EMF-27#combination-and-formatting-of-excel-sheets) can be seen in
`roma-server/src/test/java/edu/mit/cci/roma/util/CreateSimulations201402.java`.

This class is a unit test that will add the appropriate tuples to ROMA database in order to make the simulation available. It can be executed using maven: `mvn compile test -Dtest=CreateSimulations201402`.

After this step, the command line will show an output similar to:

```
TBD
```

The create and add different simulations copy `CreateSimulations201402` and edit the code to fit your model.

# Add the simulation to the Climate CoLab

TBD