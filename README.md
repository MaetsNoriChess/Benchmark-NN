# Benchmark NN

[Play it in your browser](https://maetsnorichess.github.io/Benchmark-NN/)

## About
Benchmark NN is a chess neural network that began knowing only common piece values (pawn = 1, knight = 3.2, bishop = 3.3, rook = 5, queen = 9) and the legal rules of the game. (As the net learns, it changes these piece values to its own preferences.)

Next, an endgame net was introduced to random basic endgame positions (king and queen vs. king, king and rook vs. king, king and pawn vs. king). It was left to self-play through these, to discover how to deliver mate and how to defend against it (KBBvK and KBNvK endings are handled by solved tables).

Finally, the main net was shown the opening position and left to discover chess through self-play alone. The training speed: 10ms per move, about 70 games per minute, played on 3 cores (3 simultaneous games). Approximately 4,000 games per hour. 

This net version is fixed: it doesn't learn from your games. It looks ahead using a basic alpha-beta search.

## How it's tested
The network is regularly evaluated as it trains:

1. **Train.** The net plays games against itself, learning as it goes. 20% of training games have intentional noise and randomness introduced into the first few moves, to help the net experience more variety in imbalances and  positions.
2. **Challenge.** Every 1,000 games, the current net plays a 100-game match against the previous best net.
3. **Confirm.** If the current net scores at least 55%, it plays another 50-game confirmation match. Scoring higher than 50% here promotes to the new best net.
4. **Repeat.** Training then carries on. If any net scores below 45% in a challenge match, the trainer rolls back to the previous best net and continues training.

## Playing
Choose your colour, choose how much time per move you'd like the engine to think, then press **Spar**. To make a move, click a pawn or piece, then its destination square. (To avoid the engine always playing the same line(s), its first move is randomized, among its preferred choices.) You can save your game as a PGN, if you like. Enjoy!

## Credits
© 2026 MaetsNori.

Chess pieces: [“Staunty” by sadsnake1](https://github.com/lichess-org/lila/tree/master/public/piece/staunty), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The pieces keep their own licence.
