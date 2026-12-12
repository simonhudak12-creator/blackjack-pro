[README.md](https://github.com/user-attachments/files/36257162/README.md)
# Blackjack Pro

A blackjack trainer and Hi-Lo card counter.

PLAY mode counts the cards for you in the background and then quizzes you on the
true count, so you can practise keeping the count while you play.

## What is inside

| File | What it does |
| --- | --- |
| `main.py` | Starts the program, main menu, switches between the two modes |
| `blackjack.py` | PLAY mode: cards, shoe, hands, all rules, the Hi-Lo trainer (`CountTrainer`) and the table screen |
| `cardcount.py` | CARDCOUNT PROGRAM: running count, true count, remaining decks |
| `ui.py` | Colours, fonts, buttons, card drawing - the shared look |
| `strategy.py` | The two charts, transcribed cell by cell from the PDFs, and the code that reads them |
| `trainer.py` | The TRAINER: question generation, scoring, adaptive weights, the shared mistake memory, saved statistics |
| `trainer_screen.py` | The TRAINER screens: submenu, both drills, statistics |
| `charts_screen.py` | The two strategy charts, opened from the main menu's bookmark |
| `through_deck.py` | THROUGH THE DECK: the 52-card deck, the stopwatch, the saved count-times |
| `through_deck_screen.py` | The THROUGH THE DECK screen and its COUNT-TIMES page |
| `test_logic.py` | Automated tests: `python test_logic.py` |

## The Hi-Lo counting trainer (PLAY mode)

Every card that is shown on the table is counted for you in the background -
the dealer's hole card only when it is turned over. The strip at the bottom of
the felt shows how many decks are left, how many cards have been seen and how
well your answers are going; the running count itself is never shown, because
keeping it is the thing you are practising.

After 10 cards, press **T** (or the **QUIZ** / **TRUE COUNT?** button) and type
the true count. The app scores the answer, shows the right value and updates your
accuracy and streak. The top bar shows how much of the shoe is left.

## The TRAINER

Menu item 3 opens the TRAINER, which has two drills and a statistics page.

**BASIC STRATEGY** asks one hand at a time, straight off `S17-Basic-Strategy.pdf`:
the player's cards, the dealer's up-card and five buttons (HIT, STAND, DOUBLE,
SPLIT, SURRENDER). Buttons the rules do not allow are greyed out, exactly as in
PLAY: DOUBLE and SURRENDER need the first two cards, SPLIT needs two cards of one
rank. Late surrender is on offer on every starting hand - whether it is the right
answer is the chart's business.

Hands nobody needs to practise are never asked: hard 5, 6 and 7 are always a
hit and hard 13 to 21 always a stand, so the drill leaves those totals out (8 to
12, and 14 to 16 where surrender is the question, are asked). Pairs are never
skipped - 9,9 and T,T are still asked, because splitting them is the question.

Two cards of one rank are a pair, whatever else they add up to: 3,3 is the pair
of threes (not only a hard 6), 4,4 the pair of fours (not only a hard 8), 5,5 the
pair of fives (not only a hard 10). They are shown as the pair, SPLIT is offered,
and the answer comes from the pair row. "Do not split" on those rows only rules
out splitting: the hand is then played as its own total. When the dealer shows an ace the question is insurance or even money
instead, and the basic chart says don't take it.

**DEVIATIONS** asks the same hands with a true count attached, off the deviation
chart in `BJA_S17.pdf`. A cell holding a number (`6+`, `-1-`) is a deviation: it
applies at that count and beyond, and the answer is the opposite of the basic
decision. A cell holding `0+` or `0-` is about the sign of the running count, so
those questions show "positive running count" or "negative running count" rather
than a true count.

Every question is generated on its own: there is no shoe and nothing carries over
from one hand to the next. Cards are drawn from an eight-deck composition, and
the same strategic situation comes up with different cards (hard 12 as 8+4, 7+5,
10+2). Y/N on a pair row means split only when double after split is offered - it
is offered here, so Y/N splits.

Learning is adaptive, and the two drills share one memory of mistakes. Every
situation (`hard 16 vs 10`, `soft 18 vs 9`, `pair of 8s vs A`) keeps the result
of its last three answers, and a mistake pulls that situation back into the
drill: it comes up roughly twice as often as usual, mixed in with everything
else, so you keep answering other hands while the weak spot keeps returning.
Each correct answer after a mistake halves that pull, so a situation you have
since mastered stops nagging - but it is never dropped, it still comes up for
review now and then. A mistake made in one drill also makes that situation come
up in the other, a little more gently.

### The strategy charts

The main menu has a small bookmark button in its top-right corner (key `C`).
It drops down two entries: **BASIC STRATEGY** and **DEVIATIONS**. Each opens
the chart full screen, drawn in the app's own colours: the dealer's up-card
across the top, the pairs, soft totals and hard totals down the side, and a
column beside them for surrender and insurance. `1` and `2` jump between the
two charts, `ESC` or BACK goes to the main menu.

The charts are drawn from `strategy.py` - the same tables the TRAINER drills
you on - so what the chart says and what the trainer expects can never
disagree. Rows the PDFs do not list (hard 5, 6 and 7) are not on the screen.

**REVIEW MY MISTAKES** (menu item 4) drills only the situations the shared memory
still calls weak, weakest first: a right answer takes one off the list, a wrong
answer keeps it at the front. Each hand is asked by the drill it belongs to, so
its answer is recorded in that drill's statistics. The button is greyed out while
there is nothing to review.

The STATISTICS page has two resets, both behind a confirmation because neither
can be undone: **RESET STATISTICS** zeroes both drills' numbers and leaves the
memory alone, and **FORGET MISTAKES** clears the memory and leaves the numbers
alone.

Statistics are saved as `trainer_basic.json` and `trainer_deviations.json` in the
project folder, and the shared memory of mistakes as `trainer_memory.json`, all
written after every answer, so they survive closing the app.

### THROUGH THE DECK

Menu item 5 is the speed drill. One shuffled 52-card deck; **ENTER** (or **SPACE**,
or the **NEXT CARD** button) turns the next card and replaces the one before it,
so only one card is on the table at a time. Keep the Hi-Lo running count in your
head; the count is never shown, because counting it is the whole exercise. A
small **CARDS LEFT** counter tells you how far through the deck you are.

The stopwatch starts on the first card and stops on the fifty-second, and the
deck's time is shown under the felt with your best time. Leaving in the middle of
a deck (**ESC**, or **R** to deal a fresh one) throws that deck away - only a deck
counted from first card to last is ever saved.

**COUNT-TIMES** (**S**, or the button) lists your last decks, newest first, with
the best one marked, plus your best, last and average times. It has its own file,
`through_deck_times.json`, separate from the two drills' statistics, and its
CLEAR TIMES button asks before it wipes the list.

This drill is timed only - there is no right or wrong answer to score, and
nothing from it feeds the drills' adaptive memory.

## Keys

* Menu: `1` Play, `2` Cardcount, `3` Trainer, `Esc` quit
* Trainer menu: `1` Basic strategy, `2` Deviations, `3` Statistics,
  `4` Review my mistakes, `5` Through the deck, `Esc` back
* Drill: `1`-`5` answer, `S` statistics, `Enter`/`Space` next hand, `Esc` trainer menu
* Through the deck: `Enter`/`Space` next card, `R` new deck, `S` count-times, `Esc` trainer menu
* Play: mouse for the chips and actions, `T` true-count quiz, `Esc` back to deck selection
* Quiz: type a number, `-` for a negative count, `Enter` submit, `Esc` cancel
* Cardcount: `Up` +1, `Down` -1, `Enter` one deck used, `R` reset, `Esc` menu
* `F11` toggles full screen

Educational practice only - the chips are virtual, no real money is involved.
