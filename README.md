# DNA Pattern Matching Using KMP

A C program that finds all occurrences of a given pattern in linear and circular DNA sequences using the **Knuth–Morris–Pratt (KMP) algorithm**.

### Features
- Performs linear pattern matching.
- Supports circular pattern matching.
- Uses the Longest Prefix Suffix (LPS) array.
- Handles overlapping occurrences.
- Displays all matching indices using 0-based indexing.
- Reads input from a text file.
- Includes a comparison of KMP and Rabin–Karp algorithms.

### Input Format
Create an `input.txt` file containing:
```text
DNA_SEQUENCE
PATTERN
```

### Output
Displays all matching starting indices for both linear and circular sequences.

### Technologies
- Language: C
- Algorithm: Knuth–Morris–Pratt (KMP)
