## f [<seqlen> [n] ]
- void frequencyAnalysis()
- void frequencyAnalysis(int seqlen)
- void frequencyAnalysis(int seqlen, int n)

## g [ <d> <p> ] 
- void displayGraph()
- void displayGraph(int distance, int period)

## i [ <p> ]
- double calcIndexOfCoincidence()
- double calcIndexOfCoincidence(int period)

## l [ <b> <B> ]
- void displayModifiedString()
- void displayModifiedString(int blockLength, int blocksPerLine)

## p
- displayTexts()

## q
- *\-NIL\-*

## s <ch1> <ch2>
- String substituteChar(String originalText, String modifiedText, char oldChar, char newChar)

## S [-] –[gvbB] {keys}
### S -g
- String RectangularKeySubstitution.encrypt(String modifiedText, String key)
- String RectangularKeySubstitution.decrypt(String modifiedText, String key)

### S [-] -v {keys}
- String Vigenere.encrypt(String modifiedText, String key)
- String Viginere.decrypt(String modifiedText, String key)

### S [-] -b {keys}
- String KeyMinusPlaintextVigenere.encrypt(String modifiedText, String key)
- String KeyMinusPlaintextVigenere.decrypt(String modifiedText, String key)

### S [-] -B {keys}
- String InverseVigenere.encrypt(String modifiedText, String key)
- String InverseViginere.decrypt(String modifiedText, String key)
- 
## T [-] <perm> | key 
- String PeriodicTransposition.encrypt(String modifiedText, String key)
- String PeriodicTransposition.decrypt(String modifiedText, String key)

## t <n> [/regexp]
- String generatePermutation(int keyLength)

## B [-] <perm> | key
- String Transposition.encrypt(String modifiedText, String key)
- String Transposition.decrypt(String modifiedText, String key)

## b <n> [/regexp]
- String generatePermutation(int keyLength)

## u
- void undo()

## z
- void reset()
- 
## r <file>
- *\-NIL\-*
- 
## w <file>
- *\-NIL\-*
