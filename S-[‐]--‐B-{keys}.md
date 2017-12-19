Under the commands 'S -B {Key}' and 'S - -B {Key}', Krypto provides users with the means of encrypting their original text with a **variation of the Viginere Cipher**, where the ciphertext is produced by subtracting (modulo 26) the plaintext character by its coresponding character in repeating key. By performing such a computation, encryption using this variation of the Viginere Cipher mimics the decryption of the original Viginere Cipher (and vice versa).



For example, consider the text "What does this all mean", under the key "SecrEt":
We first repeat the key so that it matches the length of the plaintext.
```
Key      :  S  e  c  r    E  t  S  e    c  r  e  t    S  e  c    r  e  t  S
Plaintext:  W  h  a  t    d  o  e  s    t  h  i  s    a  l  l    m  e  a  n 

```

Next, we find the value of each character in the plaintext and the key
```
Plaintext:  W  h  a  t    d  o  e  s    t  h  i  s    a  l  l    m  e  a  n 
Value    : 22  7  0  19   3  14 4  18   19 7  8  18   0  11 11   12 4  0  13

Key      :  S  e  c  r    E  t  S  e    c  r  e  t    S  e  c    r  e  t  S
Value    :  18 4  2  17   4  19 18 4    2  17 4  19   18 4  2    17 4  19 18

```

Finally, we subtract (modulo 26) the value of key and from the value of the plaintext before converting the values result into ciphertext
```
Plaintext :  22 7  0  19   3  14 4  18   19 7  8  18   0  11 11   12 4  0  13
Key       :  18 4  2  17   4  19 18 4    2  17 4  19   18 4  2    17 4  19 18

Result    :  4  3  24 3    25 21 12 14   17 16 4  25   8  7  9    21 0  7  21
Ciphertext:  E  d  y  c    z  v  m  o    r  q  e  z    i  h  j    v  a  h  v
                              ^ e.g. 14 - 21 = -7 (mod 26) = 21 -> 'v'

```

<br>

*To keep this article short, the decryption algorithm will not be included as it is simply the reverse of the encryption algorithm*

<br> 

## Input

### {keys}
The Viginere Cipher in Krypto expects  a **string** that contains alphabets. Using other characters (numbers, symbols) will result in an error message.

<br> 

## Sample Usage
### Encryption and Decryption under the key - 'SecrEt'
```
-> p
What does this all mean

-> S - B SecrEt
-> p
Edyc zvmo rqez ihj vahv

-> S - - B SecrEt
-> p
What does this all mean

```

### Bad Cases
#### No key specified
```
-> S -v
-> S - -v
Usage: S [-] -[gvbB] {keys}
```
#### Invalid characters in key
Throw a warning stating the first invalid character
```
-> S - B1ABC
-> S - - B1##22
Invalid character 1
```

## See Also
InverseViginere(String key) <br>