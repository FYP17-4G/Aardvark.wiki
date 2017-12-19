> print current code

This feature prints the modified text and original text in alternating lines, making it easy to compare them. However, this feature fails if/when the contents of original text does not end with a endline character.

For example, consider the original text 
```
What does
this all mean
```
which has had all its 'a's replaced with 'x's to produce the modified text 
```
Whxt does
this xll mexn
```

Krypto will display it in the following manner:
```

Whxt does 
What does 

this xll mexn
this all mean

```

## Sample Usage

### Read file, substitute characters and print text
```
-> r file.txt
-> p
What does
this all mean

-> s a x
-> p
Whxt does 
What does 

this xll mexn
this all mean

->

```

### No endline character in original text
Fails to properly output
```
-> r file.txt
-> p
What does this all mean-> s a x
-> p
-> Whxt does this xll mexn->

```

## See Also:
print()
