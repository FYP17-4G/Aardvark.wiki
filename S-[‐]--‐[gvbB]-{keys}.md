> Perform the substitution specified by the key

The 'S' command provides users with 4 algorithms of encrypting the original text, as well as their corresponding decryption algorithms to provide 8 possible commands. The possible combinations have been grouped according to their ciphers and  are listed as follows (Click on headers to see detailed explanation of each cipher):

### [Rectangular Key Substitution Cipher] (https://github.com/FYP17-4G/Aardvark/wiki/S-%5B%E2%80%90%5D-%E2%80%90v-%7Bkeys%7D)

The input key is placed in a rectangle before every alphabet and read column by column. The output of the previous computation is used as a substitution table to replace each character in the plaintext.
```
S -g {Keys}
S - -g {Keys}
```

### [ [Viginere Cipher | https://github.com/FYP17-4G/Aardvark/wiki/S-%5B%E2%80%90%5D-%E2%80%90g-%7Bkeys%7D ] ]
An additive cipher where the ciphertext's value is obtained by adding the value of the plaintext from the value of the repeating key (modulo 26)
```
S -v {Keys}
S - -v {Keys}
```

### [Key Subtraction Viginere Cipher](https://github.com/FYP17-4G/Aardvark/wiki/S-%5B%E2%80%90%5D-%E2%80%90b-%7Bkeys%7D)
Variation of Viginere where the ciphertext's value is obtained by subtracting the value of the plaintext from the value of the repeating key (modulo 26)
```
S -b {Keys}
S - -b {Keys}
```

### [Inverse Viginere Cipher](https://github.com/FYP17-4G/Aardvark/wiki/S-%5B%E2%80%90%5D--%E2%80%90B-%7Bkeys%7D)
Essentially the Viginere Cipher where the encryption and decryption algorithms are reversed
```
S -B {Keys}
S - -B {Keys}
```
