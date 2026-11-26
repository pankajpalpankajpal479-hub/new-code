# new-code
by bby

#include <iostream>
using namespace std;

char board[3][3];

void initializeBoard() {
    char number = '1';

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            board[i][j] = number++;
        }
    }
}

void displayBoard() {
    cout << "\n";

    for (int i = 0; i < 3; i++) {
        cout << " ";

        for (int j = 0; j < 3; j++) {
            cout << board[i][j];

            if (j < 2)
                cout << " | ";
        }

        cout << "\n";

        if (i < 2)
            cout << "---+---+---\n";
    }

    cout << "\n";
}

bool checkWinner(char player) {
    // Check rows
    for (int i = 0; i < 3; i++) {
        if (board[i][0] == player &&
            board[i][1] == player &&
            board[i][2] == player)
            return true;
    }

    // Check columns
    for (int j = 0; j < 3; j++) {
        if (board[0][j] == player &&
            board[1][j] == player &&
            board[2][j] == player)
            return true;
    }

    // Check diagonals
    if (board[0][0] == player &&
        board[1][1] == player &&
        board[2][2] == player)
        return true;

    if (board[0][2] == player &&
        board[1][1] == player &&
        board[2][0] == player)
        return true;

    return false;
}

bool checkDraw() {
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (board[i][j] >= '1' &&
                board[i][j] <= '9')
                return false;
        }
    }

    return true;
}

bool makeMove(char player) {
    int position;

    cout << "Player " << player
         << ", enter position (1-9): ";

    if (!(cin >> position)) {
        cin.clear();
        cin.ignore(10000, '\n');
        cout << "Invalid input! Enter a number.\n";
        return false;
    }

    if (position < 1 || position > 9) {
        cout << "Invalid position! Choose 1-9.\n";
        return false;
    }

    int row = (position - 1) / 3;
    int col = (position - 1) % 3;

    if (board[row][col] == 'X' ||
        board[row][col] == 'O') {
        cout << "Position already occupied!\n";
        return false;
    }

    board[row][col] = player;
    return true;
}

void playGame() {
    initializeBoard();

    char player = 'X';

    while (true) {
        displayBoard();

        if (!makeMove(player))
            continue;

        if (checkWinner(player)) {
            displayBoard();
            cout << "Congratulations! Player "
                 << player << " wins!\n";
            break;
        }

        if (checkDraw()) {
            displayBoard();
            cout << "Game Draw!\n";
            break;
        }

        player = (player == 'X') ? 'O' : 'X';
    }
}

int main() {
    char replay;

    cout << "===== TIC TAC TOE GAME =====\n";

    do {
        playGame();

        cout << "\nDo you want to play again? (Y/N): ";
        cin >> replay;

    } while (replay == 'Y' || replay == 'y');

    cout << "Thank you for playing!\n";

    return 0;
}
