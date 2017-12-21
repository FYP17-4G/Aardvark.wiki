Under the commands 'S -v {Key}' and 'S - -v {Key}', Krypto provides users with the means of encrypting their original text with the **Vigenere Cipher**.

The algorithm performs encryption by performing modulo addition on the value of each plaintext character with the  corresponding value of the character in the key, where the key is repeated to provide enough characters.

It might be useful to note that these commands do not produce any output (error messages aside) and will require users to use a command such as 'p' or 'l' to show changes that have been made by this algorithm.

<br>

### Encryption Algorithm

1.  Let i = 0
1.  Get the i-th character in the plaintext
1.  Get the (i modulo keyLength)-th character in the string
1.  Convert both characters according to their value (A = 0, B = 1, ..., Z = 25) before performing modular addition on them
1.  Convert the value back to a character to get the ciphertext character
1.  Increase i by 1 
1.  Repeat Steps 2 - 6 as long as i is no longer less than the length of the plaintext

For example
Consider the text "Cats go moo", under the key "Doggy":

| Char/Val |     |     |     |     |     |     |     |     |     |     |     |
| ---      | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PT Char  |  C  |  a  |  t  |  s  |     |  g  |  o  |     |  m  |  o  |  o  |
| PT Val   |  2  |  0  |  19 |  18 |     |  6  |  14 |     |  12 |  14 |  14 |
| Key Char |  d  |  o  |  g  |  g  |     |  y  |  d  |     |  o  |  g  |  g  |
| K Val    |  3  |  14 |  6  |  6  |     |  24 |  3  |     |  14 |  6  |  6  |
| CT Char  |  F  |  o  |  z  |  y  |     |  e  |  r  |     |  a  |  u  |  u  |
| CT Val   |  5  |  14 |  25 |  24 |     |  4  |  17 |     |  0  |  20 | 20 |



<br>

*To keep this article short, the decryption algorithm will not be included as it is simply the reverse of the encryption algorithm*

<br> 

## Input

### {keys}
The Vigenere Cipher in Krypto expects  a **string** that contains alphabets. Using other characters (numbers, symbols) will result in an error message.

<br> 

## Sample Usage
### Encryption and Decryption under the key - 'Doggy'
```
-> p
Cats go moo

-> S -v Doggy
-> p
Fozy er auu

-> S - -v Doggy
-> p
Cats go moo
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
-> S -v 1ABC
-> S - -v 1##22
Invalid character 1
```

## See Also
VigenereAdditive(String key) <br>