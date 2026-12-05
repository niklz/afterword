# Afterword

A hard-mode Wordle coach for after you've played. Pick a day on the calendar, replay your game guess by guess, then see each move scored against perfect hard-mode play, with the line optimal play would have taken from any point.

Live at https://niklz.github.io/afterword/

## How it works

- **Exact results** come from [Ballpark-Figures/wordle](https://github.com/Ballpark-Figures/wordle): expected guesses for all 12,972 openers and the optimal hard-mode decision tree from each one. The trees are compacted into `trees/<letter>.txt` (only nodes with three or more remaining answers are kept; smaller sets are solved directly).
- **Positions off the optimal tree** are scored by a look-ahead search that runs in a Web Worker in the browser.
- **Daily answers** (`data/daily.txt`: date, puzzle number, answer) come from the New York Times puzzle archive, up to the day before the data was last refreshed. Today's answer is never bundled: you enter it yourself after you've played.
- Hard mode follows the NYT rule: greens stay in place and every revealed letter must be reused, as often as it was revealed.

Your games are stored in your browser's local storage only.

## Data files

| File | Contents |
|---|---|
| `data/guess.txt` | the 12,972 allowed guesses, each with its exact hard-mode total over the 2,315 answers |
| `data/answers.txt` | the original 2,315-word answer list the solver data is built on |
| `data/daily.txt` | the NYT answer for each past day |
| `trees/*.txt` | one optimal hard-mode tree per opener, grouped by first letter |
