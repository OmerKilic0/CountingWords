# Counting Words

A Java console program that counts how often each word appears in a text file, using a hand-written singly linked list.

## How it works

1. Reads `input.txt` word by word.
2. Replaces every character that isn't an English letter with a space, trims the result and lowercases it.
3. Adds the word to the linked list, or increases its count if it is already there.
4. Writes each word and its count to `out.txt`, in the order the words first appeared.

Example output:

```
amex 28
ase 1
asx 6
```

## Running

Run from the `countingWords/` folder so the program finds `input.txt`:

```bash
cd countingWords
javac -d out src/*.java
java -cp out Main
```

The sample `input.txt` has about 700,000 lines, and each new word is looked up by walking the list, so a full run takes several minutes. Use a smaller file for a quick test.

## Project structure

```
countingWords/
├── src/
│   ├── Main.java         # Reads the input and writes the counts
│   ├── LinkedList.java   # Linked list that stores words and counts
│   ├── Node.java         # A word and its count
│   └── FileReader.java   # Helper that joins the list into a string
└── input.txt             # Sample input
```

See also [CountingWordsBSTree](https://github.com/OmerKilic0/CountingWordsBSTree), which solves the same problem with binary search trees.
