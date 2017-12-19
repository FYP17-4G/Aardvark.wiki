> *print the [n most] frequent strings of length seqlen*

<p>
This function performs a frequency analysis, counting the number of times strings of a specified length (seqlen) occur within the modified text and displaying the results in a tabular form. 
</p>

<p>
Users can also choose to provide a second integer (n), that limits the number of entries that the function will display. Entries shown are sorted according to the number of occurences.
</p>

<br>

## Example
**Consider the following text, where the seqlen = 1 and n = 2**
```
Abba Kadabra
```
We now generate a table containing each sequence, and the number of times they occur

| Sequence | Frequency |
| --- | --- |
| a | 4 |
| b | 3 |
| A | 1 |
| K | 1 |
| d | 1 |
| r | 1 | 

Finally we produce the output by showing only 2 (defined by n) entries, starting from the sequences with the highest frequency of occurrence
```
a  4
b  3
```
<br>

## Input:

### seqlen*
Expects an **integer** that defines the length of the sequence Krypto will look for. 
For example, if seqlen is 1, Krypto will count the number of times each character occurs.

### n
Expects an **integer** that describes the number of top entries to display from a table that stores the sequence of characters and the number of times it has occured.

<br>

*\* denotes arguments that must be provided*

<br>

## Sample Usage

### Show occurence of every character\*\*
```
-> f 1
e   35
t   35
a   33
s   27
...
```
### Show top 5 most occuring bigrams
```
-> f 2 5
th  14
he  10
in  10
re  9
an  8
```
### No arguments
```
-> f
Usage: f [seqlen [num]]

```
### Non-integer arguments (Output identical to 'f 1')\*\*
```
-> f a b
e   35
t   35
a   33
s   27
...

```
<br>

*\*\*shortened output*

---

### See Also:
void frequencyAnalysis() <br>
void frequencyAnalysis(int seqlen)<br>
void frequencyAnalysis(int seqlen, int n)<br>

***
