Under the commands 'S -v <key>' and 'S - -v', Krypto provides users with the means of encrypting their original text with the **Viginere Cipher**.

The algorithm performs encryption by performing modulo addition on the value of each plaintext character with the  corresponding value of the character in the key, where the key is repeated to provide enough characters.

It might be useful to note that these commands do not produce any output (error messages aside) and will require users to use a command such as 'p' or 'l' to show changes that have been made by this algorithm.


### Commands
**Encryption**
```
-> S -v <key>
```
**Decryption**
```
-> S - -v <key>
```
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
To perform encryption on the plaintext  "Cows go moo" under they key "dog"

| PT Char         | C  |
| PT Char Value   | 2  |
| Key Char        | d  |
| Key Char Value  | 3  |
| CT Char         | f  |
| CT Char Value   | 5  |


<br>

*To keep this article short, the decryption algorithm will not be included as it is simply the reverse of the encryption algorithm*

<br> 

## Input

### {keys}
The Viginere Cipher in Krypto expects  a **string** that contains alphabets. Using other characters (numbers, symbols) will result in an error message.

<br> 

## Usage
### Encryption and Decryption under the key - 'Aadvark'
```
-> p
Animals are cute

-> S -v Aadvark
-> p
Anlhacc arh xuko

-> S - -v
-> p
Animals are cute
```

### Bad Cases
#### No key specified
```
-> S -v
-> S - -v
Usage: S [-] -[gcbB] {keys}
```
#### Invalid characters in key
Throw a warning stating the first invalid character
```
-> S -v 1ABC
-> S - -v 1##22
Invalid character 1
```

## See Also
Viginere() <br>