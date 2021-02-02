# Welcome to the Sascha wiki!
This is where you'll find any information I can find the time to write up about Sascha.

## What is Sascha?
Sascha is a chess engine. It accepts positions or moves from a client, and calculates a move for the opponent to play.

## Tell me more
* Sascha communicates with a chess client using the [Universal Chess Interface](https://www.chessprogramming.org/UCI) ([UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html)) protocol.
* Sascha has two basic modes of play:
  * Random -- the engine will select a random move from all the legal moves
  * Minimax -- the engine will select a move that maximizes the advantage of the player represented by the engine
* Sascha contains these modules:
  * Main - runs the program (not really a module)
  * Input Handler - controls input from the chess client
  * Output Handler - sends messages to the chess client
  * Engine - selects moves to play, testing them out and evaluating them by using the Gameplay module; also handles messages from/to the input and output handlers
  * Gameplay - handles all aspects of chess: the board, pieces, performing and undoing moves, etc. The engine uses this module to do the actual work.
* Sascha was developed by Eli Haber in C++ using Visual Studio Code. It was compiled using MINGW64.

## Can I get more details about the bullet points?
Yeah. I hope. Try clicking the links in that section. They might take you to some more detailed pages.

## Who are you?

I am Eli Haber, a developer born and raised in the US and currently living in Israel. You can reach me via [LinkedIn](www.linkedin.com/in/elihaber).