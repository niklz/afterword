# Afterword

A Wordle coach for after you've played, in hard mode by default (switch it off for normal rules). Pick a day on the calendar, replay your game guess by guess, then see each move scored against perfect play, with the line optimal play would have taken from any point. A glossary at the bottom of the page explains the terms.

Live at https://niklz.github.io/afterword/

## How it works

- **Exact results** come from [Ballpark-Figures/wordle](https://github.com/Ballpark-Figures/wordle): expected guesses for all 12,972 openers and the optimal decision tree from each one, for both hard and normal mode. The trees are compacted into `trees/<letter>.txt` (hard) and `trees-normal/<letter>.txt` (normal); only nodes with three or more remaining answers are kept, and smaller sets are solved directly.
- **Positions off the optimal tree** are scored by a look-ahead search that runs in a Web Worker in the browser.
- **Daily answers** (`data/daily.txt`: date, puzzle number, answer) come from the New York Times puzzle archive, up to the day before the data was last refreshed. Today's answer is never bundled: you enter it yourself after you've played.
- Hard mode (on by default) follows the NYT rule: greens stay in place and every revealed letter must be reused, as often as it was revealed. The setting is remembered in your browser.

- **Autofill** (optional): a bookmark you tap on nytimes.com after a game reads the finished game the NYT page saved in your browser and opens Afterword with `#import=DATE,ANSWER,GUESS1,…`. Afterword checks the import against the known answer and the word list, and asks before replacing guesses already saved for that day. The setup steps are at the bottom of the page. It doesn't work with the NYT Games app.

Your games are stored in your browser's local storage only.

## Data files

| File | Contents |
|---|---|
| `data/guess.txt` | every allowed guess: first the solver's 12,972, each with its exact hard-mode and normal-mode totals over the 2,315 answers, then the words the NYT has added since (no totals; these are scored by the search, and the daily Action appends new ones) |
| `data/answers.txt` | the original 2,315-word answer list the solver data is built on |
| `data/daily.txt` | the NYT answer for each past day |
| `trees/*.txt` | one optimal hard-mode tree per opener, grouped by first letter |
| `trees-normal/*.txt` | the same for normal mode (no tree for QAJAQ, which the source data lacks) |
