## f [&lt;seqlen&gt; [n] ]
- void frequencyAnalysis()
- void frequencyAnalysis(int seqlen)
- void frequencyAnalysis(int seqlen, int n)

## g [ &lt;d&gt; &lt;p&gt; ] 
- void displayGraph()
- void displayGraph(int distance, int period)

## i [ &lt;p&gt; ]
- double calcIndexOfCoincidence()
- double calcIndexOfCoincidence(int period)

## l [ &lt;b&gt; &lt;B&gt; ]
- void displayModifiedString()
- void displayModifiedString(int blockLength, int blocksPerLine)

## p
- displayTexts()

## q
- *\-NIL\-*

## s &lt;ch1&gt; &lt;ch2&gt;
- String substituteChar(String originalText, String modifiedText, char oldChar, char newChar)

## S [\-] \–[gvbB] {keys}
### S -g
- String RectangularKeySubstitution.encrypt(String modifiedText, String key)
- String RectangularKeySubstitution.decrypt(String modifiedText, String key)

### S [\-] \-v {keys}
- String Vigenere.encrypt(String modifiedText, String key)
- String Viginere.decrypt(String modifiedText, String key)

### S [\-] \-b {keys}
- String KeyMinusPlaintextVigenere.encrypt(String modifiedText, String key)
- String KeyMinusPlaintextVigenere.decrypt(String modifiedText, String key)

### S [\-] \-B {keys}
- String InverseVigenere.encrypt(String modifiedText, String key)
- String InverseViginere.decrypt(String modifiedText, String key)
- 
## T [\-] &lt;perm&gt; | key 
- String PeriodicTransposition.encrypt(String modifiedText, String key)
- String PeriodicTransposition.decrypt(String modifiedText, String key)

## t &lt;n&gt; [/regexp]
- String generatePermutation(int keyLength)

## B [\-] &lt;perm&gt; | key
- String Transposition.encrypt(String modifiedText, String key)
- String Transposition.decrypt(String modifiedText, String key)

## b &lt;n&gt; [/regexp]
- String generatePermutation(int keyLength)

## u
- void undo()

## z
- void reset()
- 
## r &lt;file&gt;
- *\-NIL\-*
- 
## w &lt;file&gt;
- *\-NIL\-*
