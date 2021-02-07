# Program Flow

[[https://github.com/elihaber/sascha/blob/main/docs/program_flow_img.png|Program Flow]]

## UCI Client

This can be any chess client that supports the UCI protocol. I have been using Tarrasch.

## Input Handler

The InputHandler class is responsible for reading input from stdin and translating it into Message object. There is a separate Message class for each
message defined in the UCI Protocol. The class then pushes the Message object to the end of a message queue, which is implemented by a MesasageQueue object.

This work is done in a thread loop, which is initiated from main.

## Output Handler

This class is works in the opposite manner from the input handler. It holds a message queue, and checks it for new Message object every loop. New Message objects can be added to the queue from anywhere, theoretically. But practically, only the Engine class writes to this outgoing message queue. Once the output handler finds a message in the message queue, it formats it to a string and sends it to stdout, where the UCI Client will read it.

As with the Input Handler, this work is done in a thread loop, which is initiated from main.

## Engine

The engine handles all the logic of how to deal with input and output. Some examples:
* Upon receiving a "uci" message, the engine creates the required "id", "option", and "uciok" return messages and adds them to the output handler's message queue.
* Upon receiving a "position" message, the engine calls functions of the Board class to set up the chess board according to the input received.
* Upon receiving a "go" message, the engine creates an Evaluator, and calls it to calculate the next move to be played.

When the engine handles a go message, it needs to do this asynchronously since it might take some time, and the engine always has to be ready to respond to other incoming messages, such as "isready". Therefore, the engine runs a thread loop which is initiated from main, just like the I/O handlers.

## Board

The Board object holds all the data structures that make up the game, and contains functions for manipulating them by performing moves on the board and also undoing moves.

## Evaluator

The Evaluator is responsible for calculating a move to be made at the current board position. There are a number of Evaluate concrete classes:
* Random - this evaluator selects a random legal move.
* Minimax - this evaluator uses a simple Minimax algorithm to select a move.
* Parallel Minimax - same as Minimax, but attempts to parallelize the work to be more efficient -- work in progress.