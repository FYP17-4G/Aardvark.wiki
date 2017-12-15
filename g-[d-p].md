
> *print the frequency distribution graph of letters*

By default (without any additional arguments) *g* displays a graph based on the how frequently characters appear throughout the modified text. However, users can choose to define the distance (*d*) and the period (*p*) to show a graph of how frequently characters within those boundaries occur.

<br>

## Example
**Consider the following text, under the command 'g 2 4'**

```
The cat in a hat jumped over the wall and barked bow wow.
```
To distribute the characters, we place the first character 'T' in the zero-th row,
'h' in the first, 'e' in the second and 'c' in the third. Since the period is only 4, we place the next character 'a' in the zero-th row again, repeating until all the characters have been sorted.
```
0th row:    T   a   a   j   e   e   e   l   b   e   w
1st row:    h   t   h   u   d   r   w   a   a   d   w
2nd row:    e   i   a   m   o   t   a   n   r   b   o
3rd row:    c   n   t   p   v   h   l   d   k   o   w
```
We then select the 2nd row (because the distance, d is 2) and count the number of occurences of each character and produce the the graph:

```
*           *                             *
*  *        *           *           *  *  *        *
a  b  c  d  e  f  g  h  i  j  k  l  m  n  o  p  q  r  s  t  u  v  w  x  y  z
```



<br>

## Input
__Note:__ *This function ignores characters that are input in place of  distance and period*
**Sample Text File:**
### d
An **integer** input that describes which characters to include in the graph.
If distance d is larger than the period, it modulo is applied to distance.

### p
Expects an **integer** that describes which the number of rows in which to sort characters in the modified string.
Using numbers than are less than or equal to zero as the period will result in error.

<br>

## Sample Usage

```
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
```
### Frequency distribution graph of 2nd line of splitting text into 4
```
      *           *           *           *           *           *         
a  b  c  d  e  f  g  h  i  j  k  l  m  n  o  p  q  r  s  t  u  v  w  x  y  z
```

### Graphs where the period is not specified
*Identical to calling 'g 0 1'*
```
-> g
-> g 5
-> g go pikachu

*  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  *  * 
a  b  c  d  e  f  g  h  i  j  k  l  m  n  o  p  q  r  s  t  u  v  w  x  y  z
```


---

### See Also:
displayGraph() <br>
displayGraph(distance) <br>
displayGraph(distance, period) <br>

***
