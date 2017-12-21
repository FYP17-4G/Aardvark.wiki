This command provides encryption and decryption by using a **variation of the Viginere Cipher**, 
where the ciphertext is produced by subtracting the value of the plaintext from the value of the character in the repeating key.

For example, consider the text "What does all this mean", under the key "SecrEt". <br>
We first repeat the key to match the length of the plaintext
```
Key      :  S  e  c  r    E  t  S  e    c  r  e  t    S  e  c    r  e  t  S
Plaintext:  W  h  a  t    d  o  e  s    t  h  i  s    a  l  l    m  e  a  n 

```

Next, we find the value of each character in the key and plaintext
```

Key      :  S  e  c  r    E  t  S  e    c  r  e  t    S  e  c    r  e  t  S
Value    :  18 4  2  17   4  19 18 4    2  17 4  19   18 4  2    17 4  19 18

Plaintext:  W  h  a  t    d  o  e  s    t  h  i  s    a  l  l    m  e  a  n 
Value    : 22  7  0  19   3  14 4  18   19 7  8  18   0  11 11   12 4  0  13

```
Finally, we subtract (modulo 26) the value of plaintext and from the value of the key before converting the values result into ciphertext
```

Key       :  18 4  2  17   4  19 18 4    2  17 4  19   18 4  2    17 4  19 18
Plaintext :  22 7  0  19   3  14 4  18   19 7  8  18   0  11 11   12 4  0  13
Result    :  22 23 2  24   1  5  14 12   9  10 22 1    18 19 17   5  0  19 5
Ciphertext:  W  x  b  y    b  f  o  m    j  k  w  b    s  t  r    f  a  t  f
             ^ e.g. 18 - 22 = -4 (mod 26) = 22 -> 'W'

```

## Input
### Key
Expects a **String** that consists only of  **alphabets**. Krypto subtracts the value of the plaintext from the repeated key to produce the ciphertext.


## Sample Usage
### Encryption and Decryption under the key - 'SecrEt'
```
-> p
What does this all mean

-> S -b secrEt
-> p
Wxby bfom jkwb str fatf 

-> S - -b secrEt
-> p
What does this all mean
```

### Bad Cases
#### No key specified
```
-> S -b
-> S - -b
Usage: S [-] -[gvbB] {keys}
```
#### Invalid characters in key
Throw a warning stating the first invalid character
```
-> S -b ABC0123
Invalid character 0

-> S - -b B@12
Invalid character @
```

## See Also:
KeyMinusPlaintextVigenere(String key) <br>
