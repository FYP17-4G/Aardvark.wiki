> Transpose the text by perm of keyword. e.g. T 4,5,2,3,1

The 'T' command in Krypto allows encrypt the original text via  **Periodic Transposition**, where characters are split into blocks, the re-arranged according to the permutations described by either the permutation or key (whichever is being provided). The 'T' command also accepts '-' as an argument before the perm or key to run the decryption algorithm.

The output of the 'T' command is shown with a block length of 5, possibly requiring users to use the 'l' command display the output in a more meaningful way.

## Example
Consider the encryption of the following text, where the key is "never"
```
Jack and Jill ran up the hill
```

To begin, we must first convert the key, a String, into a permutation, which is series of numbers. We do this by sorting the characters in the key and associate an increasing index each character before unsorting them to get the permutation (perm).

```
key    :  n  e  v  E  r   <- initial

sort   :  e  E  n  r  v
index  :  1  2  3  4  5

unsort :  n  e  v  E  r
perm   :  3  1  5  2  4   <- result
```

Next, we split the text into blocks, removing characters that are not alphabets (including whitespace characters) where the length of the block is decided by the length of the permutation - in this case, the length is 5
```
Original Text:
Jack and Jill ran up the hill

Remove whitespace:
JackandJillranupthehill

5-Character blocks:
Jacka ndJil lranu ptheh ill
```

Finally use the permutation, which defines how each character in the block should be re-arranged. In other words, considering that the permutation derived from the key is 
```
3, 1, 5, 2, 4
```
The first character will be moved to the third place in the block, the second character will be moved to the first position and so on. For the final block, whitespace characters are first used to pad so as to allow re-arranging to happen. These whitespace characters are represented below as underscores ('_') and are removed in the output, causing problems when decrypting the same text.
```
PlainText :  Jacka ndJil lranu ptheh ill
CipherText:  cJaak Jnldi alurn hphte lil


Block 4: i  l  l  _  _      <- Plaintext
Permute: l  _  i  _  l      <- Re-arranging step
CipherT: l  i  l            <- Whitespace removed

```
This permutation decides what order
## Input
### perm
Expects a set of unique, increasing **integers**, that starts from 1.
Each integer should be seperated by a comma.
Perm stands for **permutation** and defines the way characters in a block are re-arranged.

### key
Expects a **String** that will be converted into a perm by Krypto internally

## Sample Usage

### Encryption using perm
```
-> T 3,1,5,2,4
cJaak Jnldi alurn hphte lil
```

### Decryption using key
```
-> T - nevEr
Jack and Jill ran up the hill
```

Bad Cases
### Missing number in sequence
```
-> T 1,2,4
3 not specified in permutation.

```

### Non-numeric characters
Displays an error message containing the left-most invalid character
```
-> T 1,%,GG
Invalid permutation at %.
```

<br>

## See Also:
periodicTransposition.encrypt(String key) <br>
periodicTransposition.decrypt(String key)
