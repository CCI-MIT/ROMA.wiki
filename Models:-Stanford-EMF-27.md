This page will deal with the implementation of the EMF27 Model. For a comprehensive documentation and notes about this model please visit [EMF27 Model](http://climatecolab.org/resources/-/wiki/Main/EMF27+model+runs).
***
# Setup Stanford EMF 27
The EMF Model is included in `roma-core` and `roma-server` therefore please refer to [Development Environment Setup](Development-Environment-Setup) for setup instructions.

# Implementation
The EMF Model is based on (Excel) spreadsheets. These spreadsheets contain projected values for a set of variables (e.g. Population, CO2 Emission, ...) for a given scenario, model and region.
For example for the variable `Global Mean of Temperature` the data is in the format:
```
Model	Scenario	Region	Variable				ModelScenario	2005		2010		2020		2030 		...
EC-IAM	EMF27G1		World	Temperature|Global Mean	EC-IAMEMF27G1	0,808812693	0,917625386	1,164985736	1,440941719 ...
EC-IAM	EMF27G17	World	Temperature|Global Mean	EC-IAMEMF27G17	0,808812693	0,917625386	1,160951268	1,417316422 ...
```

Given a `model` and `scenario` the system will perform a lookup of the projected values for all years and return them. The source code handling this is placed in `roma-server/src/main/java/edu/mit/cci/roma/excel`.

The workflow when an EMF simulation is requested can be divided into these steps (as implemented in `ExcelRunnerStrategy.java`):

1. Verify input parameters including workbook URL.
2. Open Excel workbook and write input parameters to sheet `Input_Input`.
3. Update all formulas in this workbook.
4. Reed calculated values from workbook sheets that end with `_out`. 
5. Return values.