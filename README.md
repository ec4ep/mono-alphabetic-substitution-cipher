# Mono-Alphabetic Substitution Cipher Solver

A constraint programming solution for breaking mono-alphabetic substitution ciphers.

## How It Works

This program uses constraint programming to decrypt mono-alphabetic substitution ciphers by:

1. **Finding the shortest word** in the ciphertext
2. **Matching it** with English dictionary words of the same length
3. **Applying character substitutions** from the match across the entire ciphertext
4. **Continuing the process** with the next shortest unmatched words
5. **Backtracking** when invalid (non-dictionary) words are found
6. **Repeating** until a complete valid plaintext is discovered

The algorithm systematically tries different word assignments and backtracks when it encounters meaningless words, ensuring it finds a valid decryption where all words are real English words.

## Requirements

- Python 3.x

## How to Run

Simply run:

```bash
python main.py
```

## Files

- `main.py` - Main solver implementation
- `caesar.py` - Caesar cipher utilities
- `check.py` - Word validation utilities
- `words-dictionary-custom.json` - English dictionary for validation
- `abbreviation.json` - Common abbreviations

