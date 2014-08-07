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

# Combination and Formatting of Excel Sheets
The data derived from the EMF model is spread across a number of workbooks that have to be combined into one workbook to use it as input for the EMF implementation described above. The `EMFCombineSpreadsheetsUtil` utility in `roma-server/src/test/java/edu/mit/cci/roma/excel/utils` was created to combine this workbooks into a single workbook and refactor its formatting to reflect the specified format. The util can be compiled and executed using a local jre and is not part of a deployed webapp.

The steps undertaken by this code are:

1. Copy all sheets in all workbooks from a given directory in a combined workbook and name them appropriately.
2. Create an Inputs_Inputs sheet.
3. Create an output sheet for each sheet created in (1) with the same name and `_out` at the end. Fill this sheet with all model information from the sheet obtained from (1) and a lookup function for all values depending on the scenario specified in Inputs_Inputs.
4. This worksheet is capable of looking up all variable/model values for a given scenario.
5. Additionally this script will create three csv sheets.

After a successful run of this code, the output will look similar to:

```
processing file: emf_excel/PriEnergyNoCarbon.xlsx
processing file: emf_excel/Temperature.xlsx
...
Adding outputs to sheet: CarbonPrice_Sheet1
Adding outputs to sheet: CO2Conc_Sheet1
...
```

And should have generated the following files:

```
emf_combined
   /emf_*_inputs.csv
   /emf_*_outputs.csv
   /emf_*_sim.csv
   /emf_*.xlsx (can be renamed to .xls and opened in Excel)
```

These files can be used for creating a new ROMA simulation as described [here](../wiki/Create-new-Simulation).