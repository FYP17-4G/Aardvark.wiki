
***
> substitute ch2 for ch1.

This function substitutes (replaces) all occurences of the character described by &lt;ch2&gt; with &lt;ch1&gt; in the modified text. It should be noted that this function does not produce any output and should be used with display functions such as the ['p' command](https://github.com/FYP17-4G/Aardvark/wiki/p).

For example, consider the follwing text
```
What does this all mean
```
If we replace all occurences of 'a' with 'x', we will have:
```
Whxt does this xll mexn
```

## Input
### ch2
Expects a **character**, where numbers, symbols and alphabets are allowed. ch2 is what krypto will replace all occurrences of ch1 with.

### ch1
Expects a **character**, which includes numbers, symbols and alphabets. All occurrences of ch1 is will be replaced by ch2.


## Sample Usage

### Suggested Format
```
-> p
What does
this all mean

-> s a %
-> p
Wh%t does 
What does 

this %ll me%n
this all mean

```

### More than 2 characters
Krypto takes performs substitution based on the first 2 characters it finds
```
-> p
What does
this all mean

-> s elephant
-> p
What dols 
What does 

this all mlan
this all mean

```

### Less than 2 characters
Error message shows proper formage (usage)
```
-> s t
Usage: s <char 1> <char 2>
```

<br>

## See Also:

substitute(char ch1, char ch2) <br>

***

***
