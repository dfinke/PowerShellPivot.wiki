# Welcome to the PowerShell Pivot wiki

# New-PSPivotTable [[source]](https://github.com/dfinke/PowerShellPivot/blob/master/Public/New-PivotTable.ps1#L1)

Create a spreadsheet-style pivot table from an array of data.

When data from PowerShell arrays table needs to be summarized so that they can be easily understood then pivot tables is a good choice. The summarization can be upon a variety of statistical ways like sums, averages, etc.

### Parameters
- index - Keys to group by on the pivot table index.
- values - column to aggregate. If not specified then all numeric columns are aggregated.
- ExcludeValues - columns to exclude from aggregation.
- InputObject - The input object to be summarized. 
- aggregateFunction - A single or array to use for aggregating the values. Default is `average`
- MissingValueText - Text to use for missing values in the dimension. Default is `[missing]`
- Fill - Value to replace missing values with (in the resulting pivot table, after aggregation). Default is `[double]::NaN`
- Raw - Return the raw data instead of the formatted pivot table.
### Examples

Using `Get-Process` what are the average number of handles per company.

```powershell
ps | psp company handles # use the alias for New-PSPivotTable
```

```
Company                      average_Handles
-------                      ---------------
[missing]                            395.436
Dell Technologies                        749
Docker Inc.                              859
Intel Corporation                    618.333
Microsoft Corporation                419.157
Node.js                                  632
NVIDIA Corporation                       564
RealDimensions Software, LLC             204
RealNetworks, Inc.                       316
Realtek Semiconductor                    356
```

Let's find out the minimum and maximum number of handles per company along with the average.

```powershell
Get-Process | New-PSPivotTable Company Handles -agg min, max, average

```

```
Company                      min_Handles max_Handles average_Handles
-------                      ----------- ----------- ---------------
[missing]                              0        6907         395.436
Dell Technologies                    357        1075             749
Docker Inc.                          407        1311             859
Intel Corporation                    350        1088         618.333
Microsoft Corporation                 36        4670         419.157
Node.js                              632         632             632
NVIDIA Corporation                   387         781             564
RealDimensions Software, LLC         204         204             204
RealNetworks, Inc.                   316         316             316
Realtek Semiconductor                356         356             356
```

Select the properties you want, pipe it to `New-PSPivotTable`, it creates a pivot table, auto detects numeric fields, and performs the aggregation on those.

```powershell
Get-Process | 
    Select-Object Company, cpu,npm,pm | 
    New-PSPivotTable Company -agg Mean
```

```
Company                        Mean_CPU         Mean_NPM          Mean_PM
-------                        --------         --------          -------
Dell Technologies      2.04166666666667 47509.3333333333 37210794.6666667
Dell Technologies Inc.           0.0625            18624          5267456
Docker Inc.                        3.75            57932         74774528
Intel Corporation                0.9375 38266.6666666667         24555520
Microsoft Corporation  2.48058252427185 29443.4174757282 39601480.0776699
Node.js                        1.984375            87360         41193472
NVIDIA Corporation             1.328125 40829.3333333333 37714602.6666667
RealNetworks, Inc.             0.109375            21544          2736128
Realtek Semiconductor          0.140625            22352          5177344
```

### List of Aggregation Functions

|Name|Description|
|---|---|
|Average|The sum of the data divided by the number of data points|
|Count|Returns the number of elements in the list|
|Entropy|Calculate the entropy of a distribution for given probability values|
|GeometricMean|The geometric mean indicates the central tendency or typical value of the data using the product of the values (as opposed to the arithmetic mean which uses their sum)|
|HarmonicMean|The reciprocal of the arithmetic mean of the reciprocals of the given set of observations|
|LowerQuartile|The middle number between the smallest number and the median|
|UpperQuartile|In mathematical terms, variance is the calculation of how far a set of values is from the average value (the mean)|
|Max|Returns the element from the list with maximum value|
|Mean|The sum of the data divided by the number of data points|
|Median|The midpoint of a frequency distribution of observed values|
|Min|Returns the element from the list with minimum value|
|RootMeanSquare|The square root of the mean square|
|STD|The square root of the sample variance|
|Sum|Return the sum for the list of numbers|
|Variance|Variance is the calculation of how far a set of values is from the average value (the mean)|


# Invoke-PSMelt [[source]](https://github.com/dfinke/PowerShellPivot/blob/master/Public/Invoke-PSMelt.ps1#L1)

Unpivot a given array from wide format to long format.

This function is useful to massage data into a format where one or more columns are identifier variables (id_vars), while all other columns, considered measured variables (value_vars), are "unpivoted" to the row axis, leaving just two non-identifier columns, 'variable' and 'value'.

### Parameters

- Id - Property(s) to use as identifier variables.
- Vars - Property(s) to unpivot. If not specified, uses all columns that are not set as `id_vars`
- ExcludeProperty
- VarName - Name to use for the 'variable’ column. The default is 'variable'.
- ValueName - Name to use for the 'value' column. The default is 'value'.
- InputObject - You can pass the array to be unpivoted. If not specified, uses the pipeline input.

### Examples

```powershell
$data = ConvertFrom-Csv @"
State,Apple,Orange,Banana
Texas,12,10,40
Arizona,9,7,12
Florida,0,14,190
"@
```

```
$data

State   Apple Orange Banana
-----   ----- ------ ------
Texas   12    10     40
Arizona 9     7      12
Florida 0     14     190
```

```powershell
$data | Invoke-PSMelt State
```

```
Name    variable value
----    -------- -----
Texas   Apple    12
Texas   Orange   10
Texas   Banana   40
Arizona Apple    9
Arizona Orange   7
Arizona Banana   12
Florida Apple    0
Florida Orange   14
Florida Banana   190
```

The names of 'variable' and 'value' properties can be customized.

```powershell
$data | Invoke-PSMelt State -VarName Fruit -ValueName Weight
```

```powershell
State   Fruit  Weight
-----   -----  ------
Texas   Apple  12
Texas   Orange 10
Texas   Banana 40
Arizona Apple  9
Arizona Orange 7
Arizona Banana 12
Florida Apple  0
Florida Orange 14
Florida Banana 190
```