> Transpose the text by perm of keyword. e.g. T 4,5,2,3,1

The 'B' command in Krypto allows encrypt the original text via  **Transposition Cipher**, where characters are placed in a rectangle, the columns re-arranged according to the permutations described by either the permutation or key (whichever is being provided) and the ciphertext being "read" from top to bottom (column-by-column). The 'B' command also accepts '-' as an argument before the perm or key to run decryption algorithm that works if and only if the length of the plaintext is a multiple of the length of the key (i.e. decryption works only if padding is not required)

The output of the 'B' command is shown with a block length of 5, which means that users are required to use the 'l' command display the output with a more meaningful block size.

## Example
Consider the encryption of the following text, where the key is "never"
```
Jack and Jill ran up the hill
```

To begin, we must first convert the key, a String, into a permutation, which is series of numbers. We do this by sorting the characters in the key and associate an increasing index each character before unsorting them to get the permutation (perm).
*Note that the key / permutation works the same as in the 'T' command on Krypto*

```
key    :  n  E  v  e  r   <- initial

sort   :  E  e  n  r  v
index  :  1  2  3  4  5

unsort :  n  E  v  e  r
perm   :  3  1  5  2  4   <- result
```

Next, we place the plaintext into the rectangle, from left to right,  where the length of the block is decided by the length of the permutation - in this case, the length is 5. In this process, we also  remove characters that are not alphabets (including whitespace characters).
```
Original Text:
Jack and Jill ran up the hill

Place plaintext in rectangle:
1  2  3  4  5
J  a  c  k  a
n  d  J  i  l
l  r  a  n  u
p  t  h  e  h
i  l  l  _  _  <- '_' character denote empty "slots"          

```

Next, we perform the permutation, which defines how each column in the rectangle should be re-arranged. In other words, considering that the permutation derived from the key is 
```
3, 1, 5, 2, 4
```
The first column will be moved to the 3rd place in the rectangle, the second column will be moved to the first position and so on. 

```
Before permutation:

3  1  5  2  4
=============
J  a  c  k  a
n  d  J  i  l
l  r  a  n  u
p  t  h  e  h
i  l  l  _  _ <- '_' characters denote empty "slots"

After Permutation:

1  2  3  4  5
=============
a  k  J  a  j
d  i  n  l  J
r  n  l  u  a
t  e  p  h  h
l  _  i  _  l

```

Finally, we produce the output by reading the rectangle column by column (from top to bottom, left to right).
```
Rectangle:
a  k  J  a  j
d  i  n  l  J
r  n  l  u  a
t  e  p  h  h
l  _  i  _  l


Output:
adrtl kine_ Jnlpi aluh_ iJahl

Krypto:
adrtl knieJ nlpia luhcJ ahl  <- problematic output!
```

However, do note that Krypto does not perform padding nor takes whitespace characters into account. This means that instead of printing characters such as '_', it takes the next character to output (in groups of 5).



## Input
### perm
Expects a set of unique, increasing **integers**, that starts from 1.
Each integer should be seperated by a comma.
Perm stands for **permutation** and defines the way characters in a block are re-arranged.

### key
Expects a **String** that will be converted into a perm by Krypto internally

*When comparing characters for conversion, they are ranked in alphabetical order, and if there are duplicates, by which character appears first in the string.*

## Sample Usage

### Encryption using perm
```
-> T 3,1,5,2,4
-> p
adrtl knieJ nlpia luhcJ ahl
```

### Decryption using key
```
-> B - never
-> p
adrtl knieJ nlpia luhcJ ahl
```

Bad Cases
### Missing number in sequence
```
-> B 1,2,4
3 not specified in permutation.

```

### Non-numeric characters
Displays an error message containing the left-most invalid character
```
-> B 1,%,GG
Invalid permutation at %.
```

<br>

## See Also:
Transposition(int[]) <br>
Transposition(String key) <br>
