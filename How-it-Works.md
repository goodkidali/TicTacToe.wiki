This is a Java program that implements a console-based Tic Tac Toe game. The program includes a main method that uses a while loop to keep the game running until the user decides to exit. It also includes two helper methods for printing the game board and handling player movement.

The game allows for two modes of play: playing against a CPU or playing against a friend. In the CPU mode, the player competes against the computer, which selects moves randomly. In the friend mode, two players take turns inputting moves.

The game board is represented as a 2D char array, and player moves are inputted as integers from 1 to 9, corresponding to the positions on the game board. The program validates each move to ensure that it has not already been made before updating the game board.

After each move, the program checks for a winner by analyzing the game board. The game can end in a win or draw. The program then prints the final game board and restarts the game.