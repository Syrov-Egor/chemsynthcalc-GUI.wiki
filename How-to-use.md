# How to use chemsynthcalc's graphical user interface

Let's say that we need to prepare 3 grams of [YBCO](https://en.wikipedia.org/wiki/Yttrium_barium_copper_oxide) by solid-state synthesis from respective carbonates.

We just need to put a reaction string **BaCO3 + Y2(CO3)3 + CuCO3 + O2 = YBa2Cu3O7 + CO2** into the Input field, select target mass to be 3, and click Run. Now we have all the masses! If we click on Details, we can see additional calculation results, like balanced final reaction and normalized final reaction.

Now, let's review all of the controls one by one.

## Calculation mode
### Formula
The formula mode is for calculating properties of a single formula unit, like Fe2O3. These properties are molar mass, mass percents, atomic percents, and oxide percents of elements. The symbols allowed for the input string are: a-z A-Z 0-9 . () {} [] * · • whitespace. Only one adduct (like X*H2O) per formula is allowed. You can put a custom oxide type with // after the formula. For example:

Input: K2La2Ti3O10 // TiO

Output:  
...  
oxide percent: ['K2O': 14.2807 'La2O3': 49.3949 'TiO2': 36.3244]  
**custom oxide percent:** ['K2O': 15.4014 'La2O3': 53.2713 'TiO': 31.3273]  

### Balance
The balance mode is just for balancing a reaction. The user can specify the balancing algorithm (see [Algorithm](https://github.com/Syrov-Egor/chemsynthcalc-GUI/wiki/How-to-use/_edit#algorithm)). For example:

Input: BaCO3 + Y2(CO3)3 + CuCO3 + O2 = YBa2Cu3O7 + CO2  
Output:  
Method: inverse  
Coefficients: [8 2 12 1 4 26]  
Final reaction: 8BaCO3+2Y2(CO3)3+12CuCO3+O2=4YBa2Cu3O7+26CO2  

### Masses
The masses mode is the default mode for calculating masses. After running the calculation, the user gets a full result table with additional details. The symbols allowed for the input string are: a-z A-Z 0-9 . () [] {} * · • = < - > → ⇄ + whitespace. There are other important conditions for calculations.
There must be one reactant-product separator. The sets of atoms in the reactant and product (left-right) parts of equation should be equal (in other words, all atoms in the left must appear on the right). If not, ReactantProductDifference error will be raised.

## Algorithm
There are 4 algorithms:
* inv or matrix inverse Thorne algorithm (see [docs](https://syrov-egor.github.io/chemsynthcalc/API/#chemsynthcalc.balancing_algos.BalancingAlgorithms._inv_algorithm) for details)
* gpinv or general pseudoinverse Risteski algorithm (see [docs](https://syrov-egor.github.io/chemsynthcalc/API/#chemsynthcalc.balancing_algos.BalancingAlgorithms._gpinv_algorithm) for details)
* ppinv or partial pseudoinverse Risteski algorithm (see [docs](https://syrov-egor.github.io/chemsynthcalc/API/#chemsynthcalc.balancing_algos.BalancingAlgorithms._ppinv_algorithm) for details)
* comb or combinatorial algorithm (see [docs](https://syrov-egor.github.io/chemsynthcalc/API/#chemsynthcalc.balancing_algos.BalancingAlgorithms._comb_algorithm) for details)

**Important**: The combinatorial algorithm is naive and requires a lot of calculations, therefore it is slow. The web app that works in a browser can only support one thread. To gain the speed from multi-threading, please use the desktop app.

The auto option tries to balance the reaction by sequentially applying methods from inv to ppinv until the reaction is balanced. For most reactions, the auto option is enough.

## Run modes
### Balance
This is designed for the automatic reaction balancing. It is the default mode. For most reactions, the auto balancing option is enough.

### Check
Check mode is almost the same as force mode, but with mandatory reaction balance checks. Therefore, an unbalanced reaction cannot be calculated.

### Force
Force mode can be used when user enters coefficients in the reaction string and want masses to be calculated whether the reaction is balanced or not. **This mode does not imply any automatic checking of calculation results. Use it at your own risk!**

## Target number
The "target" parameter is the target chemical synthesis substance (i.e., whose mass is known in advance). The target choice is implemented as an integer pointer to formula index in products (right side of equation). Most of the time the target of the synthesis is the first product anyway (which is equal to 0 by default). For example:

Input: Fe2O3+C=Fe3O4+FeO+Fe+Fe3C+CO+CO2  
Target #: 1 (which is FeO)

Output:  
...  
Fe2O3  M = 159.687  g/mol  m = 3.9736  g  
C      M = 12.011   g/mol  m = 0.2836  g  
Fe3O4  M = 231.531  g/mol  m = 1.5273  g  
FeO    M = 71.844   g/mol  m = 1       g  
Fe     M = 55.845   g/mol  m = 0.7794  g  
Fe3C   M = 179.546  g/mol  m = 0.1258  g  
CO     M = 28.01    g/mol  m = 0.3214  g  
CO2    M = 44.009   g/mol  m = 0.5033  g  

Input: Fe2O3+C=Fe3O4+FeO+Fe+Fe3C+CO+CO2  
Target #: 3 (which is Fe3C)  
Output:  
...  
Fe2O3  M = 159.687  g/mol  m = 31.5977  g  
C      M = 12.011   g/mol  m = 2.255    g  
Fe3O4  M = 231.531  g/mol  m = 12.1451  g  
FeO    M = 71.844   g/mol  m = 7.9519   g  
Fe     M = 55.845   g/mol  m = 6.1981   g  
Fe3C   M = 179.546  g/mol  m = 1        g  
CO     M = 28.01    g/mol  m = 2.5556   g  
CO2    M = 44.009   g/mol  m = 4.002    g  

The target can also be negative (with limiting compound).

## Target mass
The mass of target compound, the only mass that we know in advance before synthesis (in grams). Cannot be zero or negative.

## Coefs to integers
Is it required to convert the coefficients to integer values? For example:  
Input: Fe2O3+C=Fe3O4+FeO+Fe+Fe3C+CO+CO2  
Coefs to integers: Yes  
Output: Coefficients: [1954 1854 518 1093 1096 55 901 898] 

Input: Fe2O3+C=Fe3O4+FeO+Fe+Fe3C+CO+CO2  
Coefs to integers: No  
Output: Coefficients: [1.416968818 1.3444525018 0.3756345178 0.7926033358 0.7947788252 0.0398839739 0.6533720087 0.6511965192]  

## Output Precision
Determines how accurately the results will be displayed on the screen (default is 4, like x.yyyy float number).

## Float Tolerance (1e-x)
Determines the precision with which floating point numbers are compared. In general, this value should almost never be changed. You can change this value in case if a reaction with non-integer coefficients that should be balanced is reported as unbalanced. Default is 8 (meaning that coefs should be equal within 0.00000001 tolerance).

## Max coefficient
Only used for the combinatorial algorithm. The algorithm searches for a solution up to and including the maximum coefficient, which means that if the solution contains a higher coefficient, no solution will be found. For most non-trivial reactions, 15 is already a very large coefficient, and searching up to 15 can take up to 10 minutes or more on powerful CPUs. It is not recommended to increase this value (unless you are sure that a solution will be found up to the nth coefficient and are willing to wait).