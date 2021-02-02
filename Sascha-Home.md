# Welcome to the Sascha wiki!
This is where you'll find any information I can find the time to write up about Sascha.

## What is Sascha?
Sascha is a chess engine. It accepts positions or moves from a client, and calculates a move for the opponent to play.

## Why did you write a chess engine? Do you really think you can compete against the big boys? Are you insane?
I wrote it for fun and as a programming exercise. I'm not trying to compete with anyone. Some of the programming topics in Sascha are:
* Separate threads for separate modules that are required to run concurrently
* Factory for different chess engines and other items
* Separation of largish program into independent modules, each with its own interface (interfaces not formally defined yet)
* Implementing a communications protocol designed by an external source
* Communicating with an external client that implements the other side of the communications protocol
* Creating a simple minimax algorithm for move selection, and hopefully improving it with multi-threading (not done yet)

## Tell me more about Sascha's design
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
* Sascha was developed by Eli Haber in C++ using Visual Studio Code. It was compiled using MINGW64. It was tested using the [Tarrasch Chess GUI](https://www.triplehappy.com/).

## Lots of bullet points -- how about some details?
Try clicking any links you can find in the previous sections. (I'm adding content slowly.) They might take you to some more detailed pages.

## Who are you?

I am Eli Haber, a developer born and raised in the US and living in Israel. You can reach me via [LinkedIn](www.linkedin.com/in/elihaber).