# Word Territory

**A competitive word game built around territory control, tactical positioning and vocabulary.**

[**Play Word Territory on WordScramble.eu**](https://wordscramble.eu/word-territory.html)

Word Territory turns spelling into a battle for space. Two players begin on opposite corners of a shared letter board and take turns forming English words to expand their territory. Letters never move or disappear: the board's geography remains constant, but its ownership changes with every successful capture.

Unlike traditional word-scoring games, there are no letter values or premium squares. A short word that takes a crucial tile may be more valuable than a long word that leaves your position exposed. Victory depends on controlling territory, not simply having a large vocabulary.

## Game at a glance

| Feature | Details |
| --- | --- |
| Genre | Word strategy / territory-control board game |
| Platform | Browser, desktop and mobile |
| Players | Human vs computer or two local players |
| Boards | 5 × 5, 6 × 6 and 7 × 7 |
| Match formats | Standard and Unlimited |
| AI difficulty | Beginner, Casual, Intermediate, Advanced, Master |
| Scoring | One point per owned tile |
| Language | English, including uncommon words |
| Documented version | 0.5.1 |

## The board and objective

At the beginning of a match, each player owns one corner tile. All other tiles are neutral. The aim is to finish the game with more tiles than your opponent. Each tile has the same value, regardless of which letter it displays.

The board is both a vocabulary puzzle and a tactical map. An unclaimed tile can become a bridge to new territory; an exposed opponent tile can be taken; a well-protected tile can make a position harder to attack.

## Rules of play

### Forming a word

1. Select letters anywhere on the board, in spelling order.
2. Each individual tile can be used only once in the same word. A double letter requires two separate tiles.
3. A move must produce a valid English word of the permitted length.
4. A word already played by either player during the match cannot be used again.
5. A word must capture at least one tile to be a legal move.

Tiles you already own, neutral tiles and opposing tiles may all be used to spell a word. The selected letters do not need to touch each other in spelling order. However, capturing territory requires a connected route from your current territory.

### Capturing territory

A selected neutral or opposing tile is captured if it touches your territory horizontally or vertically, or if it is connected to that territory through a chain of selected, capturable tiles. Diagonal contact does not connect territories.

Letters outside this connected area may still be used to complete your word, but they do not change ownership. The game highlights such letters with a red outline before the move is submitted. The spelling order and the direction in which captures spread are independent.

#### Example: playing PLANT

Imagine this simplified 5 × 5 board. The symbol beside each selected letter indicates its role in the move.

| P (own) | L (+) | R | I | S |
| :---: | :---: | :---: | :---: | :---: |
| D | A (+) | N (+) | G | O |
| H | E | U | M | C |
| B | O | R | I | F |
| W | S | E | T (remote) | K (opponent) |

Select P, L, A, N and T to spell **PLANT**. P is already under your control. L touches P, A touches L, and N touches A, so the three selected neutral tiles form a connected capture chain. T is useful for spelling but is too far from your territory to be captured. The move gives you **three additional tiles**, not five.

This is why choosing the right copy of a letter can be just as important as finding the word itself.

### Defending territory

An opposing tile is protected for the current turn if all of its existing horizontal and vertical neighbors belong to that same opponent at the beginning of the turn. Protected tiles can still contribute letters to a word, but their ownership cannot change during that move.

Corners have two neighbors, edges have three, and interior tiles have four. Protection is evaluated before the captures begin. Taking a neighboring tile may expose a previously protected tile on a later turn.

### Scoring

The score is the current number of owned tiles, not a cumulative total of words or letter values.

| Capture | Effect on scores |
| --- | --- |
| Neutral tile | +1 to your score |
| Opposing tile | +1 to your score and −1 to the opponent's score |
| Already owned tile | No score change |
| Remote or protected letter | No score change |

Capturing an opposing tile can therefore change the score difference by two points. The game is designed around the value of space and counterplay rather than the length of a word alone.

## Board sizes and match formats

| Board | Tiles | Allowed word length | Standard turns per player |
| --- | ---: | --- | ---: |
| 5 × 5 | 25 | 3–6 letters | 10 |
| 6 × 6 | 36 | 3–7 letters | 15 |
| 7 × 7 | 49 | 3–8 letters | 20 |

**Standard:** Each player has the corresponding turn allowance. The player controlling more tiles when the match ends wins.

**Unlimited:** There is no fixed turn allowance. Players can keep capturing and recapturing cells, including when every tile is owned. Occupying all neutral spaces does not automatically end the match.

In either format, passing consumes a turn. A match also ends if a player loses all territory, both players pass consecutively, or neither has a legal move. If both sides have the same number of tiles at the end, the result is a draw.

## Computer opponent

The computer is designed to provide different styles of play rather than simply choosing the longest available word. Difficulty profiles vary word familiarity, tactical priorities, candidate selection and consideration of the opponent's possible replies.

| Level | Playing style |
| --- | --- |
| Beginner | Favors familiar, short words and less aggressive expansion. Best for learning the capture system. |
| Casual | Balances accessible vocabulary with modest tactical pressure. |
| Intermediate | Makes more active use of longer words and opportunities to contest territory. |
| Advanced | Values attacking, mobility and stronger board positions. |
| Master | Uses the most demanding available strategic evaluation and a broader range of likely words. |

These are behavioral tendencies, not fixed move rules or guaranteed outcomes. A position can require an unusual word or an aggressive move even on a lower difficulty level.

## English word dictionaries

The game separates human word validation from computer word selection. This allows support for a much wider vocabulary without forcing the computer to rely on obscure words in every match.

In the documented v0.5.1 build:

| Lexicon | Entries | Purpose |
| --- | ---: | --- |
| Player dictionary | 106,133 | Validates human moves across all board sizes |
| Computer dictionary | 41,384 | Supports computer move selection and word familiarity profiles |

The extended player lexicon combines the existing SCOWL word list with eligible ENABLE and ESDB entries. Words are deduplicated and restricted to alphabetic English spellings of three to eight letters. Unlike the computer lexicon, the player dictionary has no frequency filter, so uncommon words remain available to experienced players.

The exact dictionary is an evolving implementation choice, not a claim that every possible English word is included or that every entry is independently certified. Missing words and questionable entries can be reported for review.

## Board generation and game engine

A new board is more than a random collection of letters. Candidate boards are assessed for spelling opportunities, distribution of difficult letters, viable opening captures, balance between starting corners and solvability checks. This helps produce boards with meaningful options from the beginning of a match; it does not guarantee identical tactical opportunities or perfectly equal outcomes.

The game engine separates rule validation, capture resolution, board generation, lexicon handling and computer decision-making. Board generation and computer moves run through browser workers so that the interface can stay responsive while the engine evaluates possibilities.

## Strategy guide

- **Expand with a purpose.** A tile that opens several possible routes may be more useful than a remote corner of the board.
- **Look for connected selections.** Before playing a word, consider whether alternative copies of its letters create a larger capture chain.
- **Watch the frontier.** A neutral expansion gains one point, while taking an exposed enemy tile also reduces the opponent's score.
- **Build protected positions.** Connected territory can shelter internal tiles, reducing immediate capture opportunities for your opponent.
- **Think one move ahead.** A large capture can create an exposed frontier. Sometimes a smaller, safer move is the better long-term choice.
- **Adapt to the format.** In Standard, a lead becomes especially valuable as the turn limit approaches. In Unlimited, preventing counterattacks can matter more than rushing to fill the board.

## Player experience

- A visible word history for both sides, with selection numbers and arrows.
- Mouse, touch and optional keyboard controls. Typing selects letters with a preference for captures; Enter submits the word and Backspace removes the last letter.
- Customizable tile colors, tile finish, letter size and sound settings.
- Personal player names, match statistics and history, including local saved games that can be resumed where available.
- End-of-match summary with the best word, biggest capture, tiles won back and words played.

Saved matches and preferences are stored in the browser on the site. Clearing site data can remove this local progress. Two-player mode currently shares one device; it is not an online multiplayer service.

## Project and feedback

Word Territory is available to play at [WordScramble.eu](https://wordscramble.eu/word-territory.html). This repository documents the playable game, its rules, vocabulary system and design direction. It is not a distributable source-code repository.

Player feedback helps improve both the vocabulary and the strategic balance. For bug reports, missing English words, game-rule questions or feature suggestions, please use the [Issues section](https://github.com/muskoida/word-territory/issues). Include the board size, match format, difficulty level and word or move involved when relevant.

**[Start a game of Word Territory](https://wordscramble.eu/word-territory.html)**
