# Spell Checker Project - Assignment

**Student Roll No:** S20230010051
**Assignment:** A1 - SpellChecker-IR-M2025
**Language Used** English.

## Contents submitted
1. `S20230010051-src.zip` - Source code (in `src/` folder)
2. `output/` - A small file `tests.txt` containing 5 test cases int he format (Misspelled -> Suggested corrections)
3. `README.md`

## How it works (high level)
1. `build_index.py` reads a plain-text corpus and builds a unigram frequency index (saved as a pickle file).
2. `spellchecker.py` It checks each word in the input text. If a word is not found in the index, it creates possible corrections by using four edit operations: Insertion,Deletion,Substitution ,Transposition. These possible words are then ranked based on how often they appear in the index (word frequency).

## Files and modules description
- `src/utils.py` - Helper functions like tokenizing text, and loading or saving files.
- `src/build_index.py` - Reads the dataset and creates the word frequency index.
- `src/spellchecker.py` - Main file that checks and corrects spelling mistakes.
  - `edits1(word)` - Makes all one-edit variations of a word.
  - `candidates(word, index)` - Finds possible correct words from the index.
  - `suggest(word, index, topn)` - returns top-n ranked suggestions
  - `correct_text(text, index)` - Finds and suggests corrections for all misspelled words in a sentence.

## Running (example)
1. Use a text dataset to build the word frequency index (used Peter Norvig’s English corpus Dataset):
```
python src/build_index.py src/dataset.txt index.pkl
```
2. Run the spellchecker:
```
python src/spellchecker.py index.pkl "...."
```

## Note :
The current version ranks word suggestions based on how often they appear in the text (frequency).To make it smarter, we can use pre-trained models like Word2Vec, GloVe, or BERT to understand word meanings and context.This feature is not included in this assignment.

## What is I have Submitted
- `S20230010051-src.zip` (source folder)
- `output/tests.txt` (5 test cases and suggested corrections kept in tests.txt)
- `README.md` (this file)

## Dataset Used 
I have used Peter Norvig’s English corpus Dataset.(I have uploaded in google drive https://drive.google.com/file/d/1NbAsksIjPzdU_HLr302VvXp9MN3r793_/view?usp=sharing)


  