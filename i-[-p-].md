> calculate the index of coincident of the text

This function calculates the index of coincidence (IC) of the entire modified text. By stating the period, p, Krypto will calculate the IC of every period, as well as calculate the average IC of all the periods.


### The formula for calculating IC used is as follows:
```
IC of A = (freqA / stringLength) * ((freqA - 1) / (stringLength-1)) <br>
IC of String = (IC of A) + (IC of B) + ... (IC of Z)
```


Where **freqA** is the number of times the character **'A'** (case-insensitive) appears in the text and **stringLength** is the length of the modified text (the string we're calculating the IC for)

**Note:** The IC is sometimes multiplied by a  normalizing coefficient (26 for English) in other texts. However, Krypto does not do this.

<br>

## Example
Consider the following text "Animals are cute", and where the period is 2.
```
0th row: A  i  a  s  r  c  t
1st row: n  m  l  a  e  u  e
```
0th row individual ICs
```
IC of 'A' =  ( 2 / 7 ) * ( ( 2 - 1 ) / ( 7 - 1 ) ) = 2/42 = 0.04761904761
IC of 'i' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0
IC of 'a' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0
IC of 's' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0
IC of 'r' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0
IC of 'c' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0
IC of 't' =  ( 1 / 7 ) * ( ( 1 - 1 ) / ( 7 - 1 ) ) = 0

```
Average IC
```
IC of 0th row = ( 0 + 0 + 0 + 0 + 0 + 0 ) = 2/42 = 0.04761904761
IC of 1st row = ( 0 + 0 + 0 + 0 + 0 + 0 ) = 2/42 = 0.04761904761
Average IC = 2/42 = 0.04761904761
```

<br> 

## Input
### p
**Optional** argument. Expects **integer** that denotes the number of periods to calculate, or the number of rows to sort characters into

<br> 

## Sample Usage

### Calculate IC of modified text
```
-> i
IC = 0.065
Average = 0.065
```
<br>

### IC if period is 3
```
-> i 3
IC = 0.065
IC = 0.061
IC = 0.071
Average = 0.066
```
### Non-integer arguments (Output identical to 'i')
```
-> i ,robot
IC = 0.065
Average = 0.065
```

---

### See Also:
indexOfCoincidence() <br>
indexOfCoincidence(period) <br>

***