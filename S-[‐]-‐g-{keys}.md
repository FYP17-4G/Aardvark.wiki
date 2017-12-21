The 'S -g {key}' provides encryption and decryption under the **Rectangular Key Substitution Cipher**. Categorically, it is a *key-phrase based* , *mono-alphabetic cipher* (each plaintext character is always transformed with its corresponding ciphertext character).
To determine which ciphertext characters to use, Krypto removes all duplicate characters of the given key before placing the remaining alphabets in the english alphabet in the rectangle before reading column by column (i.e. top to bottom, left to right).

For example, consider the text "What does this all mean", under the key "secrEt" (case-insensitive)

To generate the list of transformations, we ACfirst remove all duplicate characters from the key.
```
Original     :  S  e  c  r  E  t
No duplicates:  S  e  c  r  t     <- 'E' has already occured, so it is removed
```
Next, we place the characters in the new key into a rectangle to form the first row. Then, all the remaining characters in the alphabet are also inserted into the rectangle in alphabetical order before being read column by column (i.e. top to bottom, left to right).
```
Rectangle:
S  e  c  r  t
a  b  d  f  g  <- 'c' and 'e' are already used
h  i  j  k  l 
m  n  o  p  q  
u  v  w  x  y  <- 'r', 's', and 't' are already used 
z

Output: 
S  a  h  m  u  z    e  b  i  n  v    c  r  d  j  o  w    r  f  k  p  x    t  g  l  q  y
```

We now form a table to match each character in the alphabet with the output of the rectangle, and substitute each character in the plaintext with its corresponding substitution to get the ciphertext.
```
Plaintext Character : a  b  c  d  e  f  g  h  i  j  k  l  m  n  o  p  q  r  s  t  u  v  w  x  y  z
Substitute Character: S  a  h  m  u  z  e  b  i  n  v  c  d  j  o  w  r  f  k  p  x  t  g  l  q  y


Plaintext : What does this all mean
Ciphertext: Gbsp mouk pbik scc dusj
```

<br>

## Input
### Key
Expects a **String** containing only characters. Krypto removes all duplicate characters from this input, and places in a rectangle before adding all the other alphabets to generate a substitution table.


## Sample Usage
### Encryption and Decryption under the key - 'SecrEt'
```
-> p
What does this all mean

-> S -g secret
-> p
Gbsp mouk pbik scc dusj

-> S - -g
-> p
What does this all mean
```

### Bad Cases
#### No key specified
```
-> S -g
-> S - -g
Usage: S [-] -[gvbB] {keys}The 'S -g {key}' function is a **mono-alphabetic cipher** - meaning that each plaintext character is always transformed with its corresponding ciphertext character.
To determine which ciphertext characters to use, Krypto removes all duplicate characters of the given key before placing the remaining alphabets in the english alphabet in the rectangle before reading column by column (i.e. top to bottom, left to right).

For example, consider the text "What does this all mean", under the key "secrEt" (case-insensitive)

To generate the list of transformations, we ACfirst remove all duplicate characters from the key.
```
Original     :  S  e  c  r  E  t
No duplicates:  S  e  c  r  t     <- 'E' has already occured, so it is removed
```
Next, we place the characters in the new key into a rectangle to form the first row. Then, all the remaining characters in the alphabet are also inserted into the rectangle in alphabetical order before being read column by column (i.e. top to bottom, left to right).
```
Rectangle:
S  e  c  r  t
a  b  d  f  g  <- 'c' and 'e' are already used
h  i  j  k  l 
m  n  o  p  q  
u  v  w  x  y  <- 'r', 's', and 't' are already used 
z

Output: 
S  a  h  m  u  z    e  b  i  n  v    c  d  j  o  w    r  f  k  p  x    t  g  l  q  y
```

We now form a table to match each character in the alphabet with the output of the rectangle, and substitute each character in the plaintext with its corresponding substitution to get the ciphertext.
```
Plaintext Character : a  b  c  d  e  f  g  h  i  j  k  l  m  n  o  p  q  r  s  t  u  v  w  x  y  z
Substitute Character: S  a  h  m  u  z  e  b  i  n  v  c  d  j  o  w  r  f  k  p  x  t  g  l  q  y


Plaintext : What does this all mean
Ciphertext: Gbsp mouk pbik scc dusj
```

<br>

## Input
### Key
Expects a **String** containing only characters. Krypto removes all duplicate characters from this input, and places in a rectangle before adding all the other alphabets to generate a substitution table.


## Sample Usage
### Encryption and Decryption under the key - 'SecrEt'
```
-> p
What does this all mean

-> S -g SecrEt
-> p
Gbsp mouk pbik scc dusj

-> S - -g SecrEt
-> p
What does this all mean
```

### Bad Cases
#### No key specified
```
-> S -g
-> S - -g
Usage: S [-] -[gvbB] {keys}
```
#### Invalid characters in key
Throw a warning stating the first invalid character
```
-> S -g ABC0123
Invalid character 0

-> S - -g B@12
Invalid character @
```


## See Also:
RectangularKeySubstitution(String key) <br>

```
#### Invalid characters in key
Throw a warning stating the first invalid character
```
-> S -g ABC0123
Invalid character 0

-> S - -g B@12
Invalid character @
```


## See Also:
RectangularKeySubstitution(String key) <br>
