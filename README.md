# Wordle Solver

A command-line Wordle helper that filters a 5-letter dictionary based on the color feedback you give it after each guess.

This is the first version, and it's still very raw. I plan to come back to it later and give each word a weight so the most likely answers appear first. I also want to add an interactive website so you can use the solver in your browser as well as on the command line.

## Setup

```bash
git clone https://github.com/udodi-n/wordle-solver.git
cd wordle-solver
python main.py
```

## How it works

1. The solver picks a random 5-letter word from `dict.txt` and prints it.
2. You play that word in Wordle, then come back and enter the color result for each position: `grey`, `green`, or `yellow`, separated by spaces.
3. The solver filters the word list in three passes:
   - Removes words containing letters marked `grey`
   - Keeps only words with `green` letters in the exact positions
   - Keeps only words that contain `yellow` letters but *not* in the positions you marked
4. The solver prints the remaining words. You choose your next guess, play it in Wordle, and repeat the process. Once you've solved the puzzle, press `Ctrl+C` to exit.

## How to input

When prompted `Write the colors:`, enter exactly 5 space-separated values, one per letter position:

```
grey green yellow grey green
```

- `grey` or `gray` — the letter is absent or you've guessed more copies of it than the answer contains
- `green` — the letter is correct and in the right position
- `yellow` — the letter is in the word but in a different position

Example: if your guess was `CRANE` and the result was grey-green-grey-yellow-grey, you'd type:

```
grey green grey yellow grey
```

After the list narrows down, you'll be asked `New word:`. Type your next five-letter guess in lowercase, then enter its color results.

## Current limitations

- **Repeated letters can throw off the results.** If you guess `sleep` and one `e` is green while the other is grey, the answer contains exactly one `e`. The solver can miss that distinction and keep words with extra copies or rule out the right answer.
- **The list is unranked.** The first guess is random. After that, you choose from the remaining words in `dict.txt`. Uncommon words appear alongside likely answers, and the solver can't find an answer missing from the dictionary.
- **There's no input validation or undo.** The solver silently ignores misspelled colors and can crash if you enter too few colors. If a mistake removes the answer from the list, you'll need to restart.
- **Conflicting clues can go unnoticed.** If applying the grey or yellow clues would leave no matches, the solver skips that filter without warning. You may see words that contradict your feedback.
- **The solver runs in the terminal only.** You enter each guess and its colors by hand. Even after five greens, it keeps asking for another guess.

## First-version benchmarks

The solver kept the correct answer available in **85.00%** of 1,297,200 simulated games. It solved **65.54%** within six guesses.

| Outcome | First version | Exact feedback matching |
| --- | ---: | ---: |
| Solved within six guesses | 850,154 (65.54%) | 1,088,254 (83.89%) |
| Filtered out the correct answer before the sixth guess | 194,546 (15.00%) | 0 (0.00%) |
| Ran out of guesses with the answer still available | 252,500 (19.47%) | 208,946 (16.11%) |

Every incorrect removal followed a **guess with repeated letters**, even when the answer had five distinct letters. For comparison, I tested a separate filter that kept only words that would produce exactly the same colors for every guess. Its win rate was 18.35 percentage points higher under the same guessing strategy.

I tested each of the 12,972 words in `dict.txt` against the same 100 randomly sampled opening guesses (seed 42). The simulation chose each later guess at random from the remaining untried words. Games with identical clues shared the same next guess. Every dictionary word counted equally, so results on daily puzzles may differ.

## Files

- `main.py` — the solver
- `dict.txt` — the full 5-letter word list
