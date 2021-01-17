# Artisanal Dice

## Purpose

This library is intended to aid table-top and board game developers in designing non-standard dice or dice rolling mechanics and rapidly fine-tuning their probabilities. 

## Features

### Building dice

Users can construct a Die struct that has any number of sides (so long as it's at least 2 (a coin)) with any number of different symbols. This allows users to model non-standard dice like those found in the [X-Wing Miniatures Game](https://xwing-miniatures.fandom.com/wiki/Dice).

### Testing rolls

Users can test the likelihood of a roll achieving a particular target. Currently the library supports one of three target types:
* Exactly N symbols
* At least N symbols
* At most N symbols

## Roadmap

### Probability Printouts

Users should be able to retrieve a full table of probabilities from a roll and print them out as plain text, either to console or to a file.

### Collection types

Not every game has players rolling a pool of dice and collecting the sum of the roll. Users should be able to specify one of 5 (for now) collection types for any roll and calculate those odds:
* Sum all
* Take highest N symbols
* Take lowest N symbols
* Remove highest N symbols
* Remove lowest N symbols

### Compare rolls

Users should be able to compare two Die rolls, providing a collection of symbols for each roll, and produce probabilities of the outcome.

### Rerolls

Users should be able to calculate statistics of rerolls, provided a reroll scheme (likely an enum in code) that defines how players would choose which and how many dice to reroll.

