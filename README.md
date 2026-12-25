# Quarto Trainer

1. Go here: https://bracketdash.github.io/quarto/
2. Play the game as normal: tap a piece from the pieces left to hand it over, then tap a square on the board to place it. Player 1 gives the first piece. The line above the board says whose step it is, giving or placing, and who won; the winning four are ringed in green. The piece placed last is on a yellow square.
3. See the best move: the ringed piece is the best one to hand over, and once a piece is picked, the ringed square is the best place for it. Tapped the wrong piece? Tap the right one before it's placed.
4. To match a game already in progress, tap Edit board, tap a piece and then a square to place it (tap a placed piece to take it off), leave the piece that's been given picked, then tap Done. Switch whose turn it is at any time and undo moves (on a phone, with the arrow beside whose turn it is).
5. Or play against MinnieMax: the control bar has a row for each player: P1 for Player 1 (who gives the first piece) and P2 for Player 2. Choose Low, Mid or High in one row and MinnieMax plays that side by itself, thinking that hard; Manual, the default, is you. The best move always shows on your turns (*Highlight best move*, under the rows, stays on): this is for finding good moves, not a replacement for the real game. Choose an effort in both rows to watch MinnieMax play itself.

## How it works

The suggestions come from [MinnieMax](https://github.com/bracketdash/minnie-max), which assumes both players play their best, so the suggested move is the one that holds up against the strongest reply. Giving a piece and placing one are separate steps, each made by the player who decides it: the giver hands the turn over, and the other player places the piece and then gives the next one. It gets about 1 second to think over a suggestion; when it plays a side, Low, Mid or High gives it about half a second, 1 second or 4.6 seconds, and it looks as many steps ahead as it can in that time.

The rules live in `quarto.js`. Whose step it is follows from the board: with an even number of pieces placed, player 1 gives and player 2 places; with an odd number, the other way around. That's what lets an edited board work out who's next by itself. Switching the turn hands the step you're on to the other player (with a piece in hand, the player who gave it places it instead), and the game remembers that it was handed over, so it carries on correctly from there.

## Built with

[MinnieMax](https://bracketdash.github.io/minnie-max/) does the thinking and draws the control bar, and [Playset](https://bracketdash.github.io/playset/) draws the page: its stylesheet, the help window and the light / dark / system switch. Both load from jsDelivr, so the folder is just the page, `app.js` (the page's code), `quarto.js` (the rules) and `styles.css`. Open `index.html` straight from disk, or see it live.

Tests: `npm install`, then `npm test`. `tests/rules.test.js` checks that the piece placed last is found in random games. It also checks giving and placing, every kind of Quarto and the lines that make it, who moves next (with the turn handed over too), and which saved or edited steps make sense. `tests/page.test.js` checks that `index.html` asks for the newest copy of each file. Run `npm run stamp` after changing one, so nobody's browser mixes the new page with an old file it had saved.
