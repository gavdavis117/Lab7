/*
Gavin Davis
Computer Science
Lab 7: Battle Ship
12/15/26

For this lab you will make a simple battleship game. If you’re not familiar
with the game, some quick internet searches should help. For this lab, you will need four
10 x 10 grids (two for the user and two for the computer). The program will begin with
setup. The program will need to randomly place the computers 5 ships, making sure the
ships do not overlap or go off board. Here are the ships for your reference:
For placing the user’s ships, the user should be able to choose a xy coordinate and a
direction to place the ship. Again, the program should check to make sure the ship
placement is valid. The grid and coordinate system should be setup with x in the
horizontal direction and y in the vertical direction as follows:
For each turn of the game the computer should randomly choose locations to fire, and
the results should be shared and tracked on the screen. An example output on the
computer’s turn would show the computer firing and giving the coordinates, display the
result of “HIT!” and display an updated grid with ships and the locations of all the
computer’s hits and misses. When displaying the grid, you must have the gridla
You should give the user the option during each turn to fire, view user’s ship grid, or
surrender. When the fire function is called, display the user’s guess grid for reference.
The program must ensure the computer and user only fire at valid locations that have
not been checked. When one of the fleets is destroyed, the program should recognize it,
communicate the results to the users, give an update on wins and losses, and give them
the option to play again or quit. 
*/



#include <iostream>
#include <iomanip>
#include <cstdlib>
#include <ctime>

using namespace std;

// Function prototypes
void initializeBoard(char board[10][10]);
void displayBoard(char board[10][10]);
int checkPlacement(char board[10][10], int x, int y, int size, char direction);
void placeShip(char board[10][10], int x, int y, int size, char direction);
void placePlayerShips(char board[10][10], int shipSizes[5]);
void placeCPUShips(char board[10][10], int shipSizes[5]);
bool playerTurn(char cpuBoard[10][10], char playerGuessBoard[10][10]);
void cpuTurn(char playerBoard[10][10], char cpuGuessBoard[10][10]);
int countShips(char board[10][10]);
int playGame(char playerBoard[10][10], char cpuBoard[10][10],
    char playerGuessBoard[10][10], char cpuGuessBoard[10][10],

    int shipSizes[5]);

int main()

{

    // Create the four game boards
    char playerBoard[10][10];
    char cpuBoard[10][10];
    char playerGuessBoard[10][10];
    char cpuGuessBoard[10][10];

    // Ship sizes
    int shipSizes[5] = { 5, 4, 3, 3, 2 };

    // Track wins and losses

    int wins = 0;
    int losses = 0;

    //controls is player wants to play again
    int playAgain = 1;

    // Start random number generator

    srand(time(0));

    cout << "======================" << endl;

    cout << "     BATTLESHIP" << endl;

    cout << "======================" << endl;

    // Keep playing while the user wants another game

    while (playAgain == 1)

    {

        // Reset all four boards
        initializeBoard(playerBoard);
        initializeBoard(cpuBoard);
        initializeBoard(playerGuessBoard);
        initializeBoard(cpuGuessBoard);

        cout << "\nPlace your ships." << endl;

        // Player places ships
        placePlayerShips(playerBoard, shipSizes);

        // Computer randomly places ships
        cout << "\nComputer is placing its ships..." << endl;

        placeCPUShips(cpuBoard, shipSizes);

        cout << "\nBoth fleets are ready!" << endl;

        // Starts game and gets the result
        int result = playGame(playerBoard, cpuBoard,

            playerGuessBoard, cpuGuessBoard,

            shipSizes);

        // Update wins and losses after game
        if (result == 1)

        {

            wins++;

            cout << "\nYOU WIN!" << endl;

        }

        else

        {

            losses++;

            if (result == 0)

            {

                cout << "\nTHE COMPUTER WINS!" << endl;

            }

            else

            {

                cout << "\nYou surrendered. The computer wins." << endl;

            }

        }

        // Display current record

        cout << "\nGAME RECORD" << endl;

        cout << "Wins: " << wins << endl;

        cout << "Losses: " << losses << endl;

        // Ask whether the player wants another game

        cout << "\nPlay again? (1 = Yes, 0 = No): ";

        cin >> playAgain;

    }

    cout << "\nThanks for playing Battleship!" << endl;

    return 0;

}

// Initialize every position on a board to water
// Precondition: A 10 by 10 board exists
// Postcondition: Every position contains '~'
void initializeBoard(char board[10][10])

{

    for (int row = 0; row < 10; row++)

    {

        for (int col = 0; col < 10; col++)

        {

            board[row][col] = '~';

        }

    }

}

// Display a board with coordinate numbers

void displayBoard(char board[10][10])

{

    cout << "    ";

    for (int col = 1; col <= 10; col++)

    {

        cout << setw(3) << col;

    }

    cout << endl;

    for (int row = 0; row < 10; row++)

    {

        cout << setw(3) << row + 1 << " ";

        for (int col = 0; col < 10; col++)

        {

            cout << setw(3) << board[row][col];

        }

        cout << endl;

    }

}

// Returns 1 if placement is valid and 0 if it is invalid

// Check if a ship can be placed at the selected coordinates
int checkPlacement(char board[10][10], int x, int y,

    int size, char direction)

{

    // Check horizontal placement
    if (direction == 'H')

    {
        //makes sure ship does not go off right sidez
        if (x + size - 1 > 10)

        {

            return 0;

        }

        for (int i = 0; i < size; i++)

        {

            if (board[y - 1][x - 1 + i] != '~')

            {

                return 0;

            }

        }

    }

    // Check vertical placement
    else if (direction == 'V')

    {

        if (y + size - 1 > 10)

        {

            return 0;

        }

        for (int i = 0; i < size; i++)

        {

            if (board[y - 1 + i][x - 1] != '~')

            {

                return 0;

            }

        }

    }

    else

    {

        return 0;

    }

    return 1;

}

// Place a ship on the board
// Precondition: The placement has already been checked
// Postcondition: The ship's positions contain '#'

void placeShip(char board[10][10], int x, int y,

    int size, char direction)

{

    for (int i = 0; i < size; i++)

    {

        if (direction == 'H')

        {

            board[y - 1][x - 1 + i] = '#';

        }

        else

        {

            board[y - 1 + i][x - 1] = '#';

        }

    }

}

// Let the player place all five ships
void placePlayerShips(char board[10][10], int shipSizes[5])

{

    int x, y;

    char direction;

    for (int ship = 0; ship < 5; ship++)

    {

        bool valid = false;

        while (valid == false)

        {

            cout << "\nShip size: " << shipSizes[ship] << endl;

            cout << "Enter X coordinate (1-10): ";

            cin >> x;

            cout << "Enter Y coordinate (1-10): ";

            cin >> y;

            cout << "Enter direction (H or V): ";

            cin >> direction;

            // Accept lowercase directions

            if (direction == 'h')

            {

                direction = 'H';

            }

            if (direction == 'v')

            {

                direction = 'V';

            }

            // Check that coordinates are on the board

            if (x < 1 || x > 10 || y < 1 || y > 10)

            {

                cout << "Coordinates are outside the board." << endl;

            }

            // Check whether the ship fits

            else if (checkPlacement(board, x, y,

                shipSizes[ship], direction) == 1)

            {

                placeShip(board, x, y, shipSizes[ship], direction);

                valid = true;

                cout << "\nYour board:" << endl;

                displayBoard(board);

            }

            else

            {

                cout << "Invalid placement. Try again." << endl;

            }

        }

    }

}

// Randomly place all five computer ships

void placeCPUShips(char board[10][10], int shipSizes[5])

{

    for (int ship = 0; ship < 5; ship++)

    {

        bool valid = false;

        while (valid == false)

        {

            // Random starting coordinates

            int x = rand() % 10 + 1;

            int y = rand() % 10 + 1;

            char direction;

            // Randomly choose horizontal or vertical

            if (rand() % 2 == 0)

            {

                direction = 'H';

            }

            else

            {

                direction = 'V';

            }

            // Check placement before placing the ship

            if (checkPlacement(board, x, y,

                shipSizes[ship], direction) == 1)

            {

                placeShip(board, x, y, shipSizes[ship], direction);

                valid = true;

            }

        }

    }

}

// Let the player fire at the computer

// Returns true if a valid shot was taken

bool playerTurn(char cpuBoard[10][10],

    char playerGuessBoard[10][10])

{

    int x, y;

    cout << "\nYOUR GUESSING BOARD" << endl;

    displayBoard(playerGuessBoard);

    cout << "\nEnter X coordinate to fire: ";

    cin >> x;

    cout << "Enter Y coordinate to fire: ";

    cin >> y;

    // Check coordinates

    if (x < 1 || x > 10 || y < 1 || y > 10)

    {

        cout << "Invalid coordinates. Try again." << endl;

        return false;

    }

    // Prevent firing at a location already checked

    if (playerGuessBoard[y - 1][x - 1] != '~')

    {

        cout << "You already fired there. Try again." << endl;

        return false;

    }

    // Check whether the shot hits a ship

    if (cpuBoard[y - 1][x - 1] == '#')

    {

        cout << "\nHIT!" << endl;

        cpuBoard[y - 1][x - 1] = 'H';

        playerGuessBoard[y - 1][x - 1] = 'H';

    }

    else

    {

        cout << "\nMISS!" << endl;

        cpuBoard[y - 1][x - 1] = 'M';

        playerGuessBoard[y - 1][x - 1] = 'M';

    }

    cout << "\nUPDATED GUESSING BOARD" << endl;

    displayBoard(playerGuessBoard);

    return true;

}

// Computer randomly fires at the player's board

void cpuTurn(char playerBoard[10][10],

    char cpuGuessBoard[10][10])

{

    int x, y;

    bool valid = false;

    // Keep choosing coordinates until an unchecked location is found

    while (valid == false)

    {

        x = rand() % 10 + 1;

        y = rand() % 10 + 1;

        if (cpuGuessBoard[y - 1][x - 1] == '~')

        {

            valid = true;

        }

    }

    cout << "\nCOMPUTER'S TURN" << endl;

    cout << "Computer fires at X: " << x

        << " Y: " << y << endl;

    // Check whether the computer hit a ship

    if (playerBoard[y - 1][x - 1] == '#')

    {

        cout << "HIT!" << endl;

        playerBoard[y - 1][x - 1] = 'H';

        cpuGuessBoard[y - 1][x - 1] = 'H';

    }

    else

    {

        cout << "MISS!" << endl;

        playerBoard[y - 1][x - 1] = 'M';

        cpuGuessBoard[y - 1][x - 1] = 'M';

    }

    // Display the player's board with computer hits and misses

    cout << "\nYOUR UPDATED SHIP BOARD" << endl;

    displayBoard(playerBoard);

    // Display the computer's shot record

    cout << "\nCOMPUTER GUESSING BOARD" << endl;

    displayBoard(cpuGuessBoard);

}

// Count how many unhit ship spaces remain

int countShips(char board[10][10])

{

    int total = 0;

    for (int row = 0; row < 10; row++)

    {

        for (int col = 0; col < 10; col++)

        {

            if (board[row][col] == '#')

            {

                total++;

            }

        }

    }

    return total;

}

// Run the main game

// Returns 1 for player win, 0 for computer win, -1 for surrender

int playGame(char playerBoard[10][10],

    char cpuBoard[10][10],

    char playerGuessBoard[10][10],

    char cpuGuessBoard[10][10],

    int shipSizes[5])

{

    int choice;

    bool gameOver = false;

    while (gameOver == false)

    {

        cout << "\n========== MAIN MENU ==========" << endl;

        cout << "1. Fire at computer" << endl;

        cout << "2. View your ship grid" << endl;

        cout << "3. Surrender" << endl;

        cout << "Enter choice: ";

        cin >> choice;

        if (choice == 1)

        {

            // Only let the computer take a turn after a valid shot

            if (playerTurn(cpuBoard, playerGuessBoard) == true)

            {

                // Check if the computer fleet is destroyed

                if (countShips(cpuBoard) == 0)

                {

                    gameOver = true;

                    return 1;

                }

                // Computer takes its turn

                cpuTurn(playerBoard, cpuGuessBoard);

                // Check if the player's fleet is destroyed

                if (countShips(playerBoard) == 0)

                {

                    gameOver = true;

                    return 0;

                }

            }

        }

        else if (choice == 2)

        {

            cout << "\nYOUR SHIP GRID" << endl;

            displayBoard(playerBoard);

        }

        else if (choice == 3)

        {

            return -1;

        }

        else

        {

            cout << "Invalid choice. Try again." << endl;

        }

    }

    return 0;
}
