The following operations are supported through ChatCalculator:  

|    Operation    | Description | Operator | Number Usage | Example |
| :-------------: | ----------- | :------: | :----------- | ------- |
|  **Addition**   | Adds two numbers | **+** | **x** - addend<br>**y** - addend | `3 + 4`<br> = 7 |
| **Subtraction** | Subtracts two numbers | **-** | **x** - minuend<br>**y** - subtrahend | `10 - 7`<br> = 3 |
| **Multiplication** | Multiplies two numbers | __\*__ | **x** - multiplier<br>**y** - multiplier | `3 * 5`<br> = 15 |
| **Division** | Divides two numbers | **/** | **x** - dividend<br>**y** - divisor | `30 / 6`<br> = 5 |
| **Modulation** (Remainders) | Finds the remainder of dividing two numbers | **%** | See Division | `20 % 3`<br> = 2 |
| **Powers** | Raises a number to another | **^** | **x** - base<br>**y** - power | `5 ^ 2`<br> = 25 |
| **Logarithms** | Finds the **z**th power | **log** | **x** - base<br>**y** - antilogarithm | `2 log 32`<br> = 5 |  
| **Roots** | Finds the **x**th root of y | **rt** | **x** - degree<br>**y** - radicand | `3 rt 8`<br> = 2 |
| **Random Integers** | Gives a random integer (whole number) between the range **x** and **y** <br> [***x***, ***y***) | **randi** | **x** - minimum<br> **y** - maximum | `5 randi 10`<br>= 9 |
| **Random Doubles** | Gives a random double (with decimals) between the range **x** and **y** <br> [***x***, ***y***) | **randd** | **x** - minimum<br> **y** - maximum | `5 randd 10`<br>= 9.012157862836332... |
| **Sine**\*\* | Finds the sine of the given value | **sin** | **x** - value<br>**y**\*\* | `90 sin d`<br>= 1 |
| **Cosine**\*\* | Finds the cosine of the given value | **cos** | **x** - value<br>**y**\*\* | `90 cos d`<br>= 0 |
| **Tangent**\*\* | Finds the tangent of the given value | **tan** | **x** - value<br>**y**\*\* | `45 tan d`<br>= 1 |
| **Cosecant**\*\* | Finds the sine of the given value | **csc** | **x** - value<br>**y**\*\* | `90 csc d`<br>= 1 |
| **Secant**\*\* | Finds the secant of the given value | **sec** | **x** - value<br>**y**\*\* | `180 sec d`<br>= -1 |
| **Cotangent**\*\* | Finds the cotangent of the given value | **cot** | **x** - value<br>**y**\*\* | `45 cot d`<br>= 1 |

__\*__ If one of these terms does not make sense, consult on [Wikipedia's page](http://en.wikipedia.org/wiki/Template:Calculation_results).  
__\*\*__ **All** trig functions (and their inverses) must have the second term as either **d** (degrees) or **r** (radians), and values will be found accordingly. **Please note** that after testing various Unit Circle values, trig values are not always exact. For example, according to ChatCalculator, `45 tan d` is `0.9999999999...` which in reality is 1. If a number is in scientific notation with a huge negative power, i.e. `1.914E-16`, assume it is 0.