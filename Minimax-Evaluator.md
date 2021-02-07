# Summary of the Minimax Evaluator

## Purpose

The purpose of the Minimax evaluator (and any evaluator) is to select a move to make based on a position on the board.

## General Method

The evaluator looks at all the legal moves for the current player. For each of these moves it performs the move on the board and gives it a score.  The move with the best score is selected and returned to the engine.

The score is an evaluation of the board position. A positive evaluation means that the white player has an advantage and a negative score means that the black player has an advantage. Because of this, the "best" score is the highest value found for white, and the lowest value found for black.

The function works recursively. After performing each move for the current player at the current position on the board, the evaluator calculates the score of that move by testing every possible response move by the other player, and evaluating that move. But in order to do that, it must check each response move from the original player to the opponent's original response move, and so on. Clearly, the number of possibilities to check grows exponentially the deeper you go. To limit the search to a reasonable length, a cut-off search depth is specified in the options.

## Some Ugly Stuff

Now, one more thing. I lied a little in my explanation. In order to save some time, I don't want to test every single move. I'd like to filter the moves if I can. So instead of testing every move, what I do is this:
* Perform every move
* Evaluate the board immediately, without yet performing any response moves
* Select the best X moves from all the legal moves according to this immediate evaluation

This is actually a pretty bad idea, and should not be used for a real chess engine, because it will quickly lead to terrible moves. Therefore I have set it up so that it can easily be disabled by setting the options correctly. The reason I am leaving it in the code for now is that I want to be able to see that the other issues in the code are working, such as the recursion and the min/max logic.

There is one more modification to the evaluator. Since I am only selecting the best X moves to evaluate, instead of all of them, I added logic to handle the case where all X moves lead to an evaluation that is worse for the current player than the current board evaluation. If this happens, I choose another batch of X moves to test out. I do this repeatedly until I find a move that improves the current evaluation, or until I've finally tested all the legal moves (which is really what I should do to begin with). Note that I only do this extra move testing for the current player. Below level zero in the recursion I do not check if the best move evaluation is worse than the "current" board position at that level -- I just accept whichever of the X moves is best, regardless of how its evaluation compares to the current position.

I want to emphasize that everything in the last three paragraphs can be ignored if you set the options so that the evaluator will analyze every legal move, and not try to filter them so that only the X best moves are analyzed. In fact, this is how the evaluator should be run, but it does make it quite slow.

## Room for Improvement

There are a couple of enhancements I'd like to make to the evaluator, but to be honest they are simply not my top priority right now. My purpose here was to create a simple chess engine and I am keeping that goal in mind when I prioritize changes that I need to make. Still, here are a couple of the most obvious improvements that could be made:
* Alpha-beta pruning. This is a method of reducing the amount of work that the minimax algorithm has to do, and it shouldn't be too hard to implement a simple version of it. If you want more information, google it.
* Hash table. Having a hash table of board positions and their evaluations could really speed up the algorithm.
* Multi-threading the search. I have actually begun to do this. My results so far are disappointing. When I have time, this is actually the first improvement I will implement.