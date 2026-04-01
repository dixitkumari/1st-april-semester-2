# 1st-april-semester-2
QUESTION 1:
<img width="470" height="591" alt="image" src="https://github.com/user-attachments/assets/205fbe1b-e7bb-47c3-a6e0-58f6977437a2" />
<img width="774" height="825" alt="image" src="https://github.com/user-attachments/assets/d6289a00-84c0-4355-a8ce-c368d8f818a0" />
<img width="789" height="827" alt="image" src="https://github.com/user-attachments/assets/37a17be8-c713-4487-b895-652a9a7e6ce6" />
<img width="820" height="838" alt="image" src="https://github.com/user-attachments/assets/b88112e7-6361-4570-8e61-ab5635b9be91" />
# OUTPUT
<img width="553" height="813" alt="image" src="https://github.com/user-attachments/assets/fb123cd1-d3cc-4ee4-a101-c865c3d3576f" />

# QUESTION 2:
<img width="459" height="562" alt="image" src="https://github.com/user-attachments/assets/f3276f5a-a38d-4613-aaa3-84f328a8a0cf" />


 #include <iostream>
 using namespace std;

class Game {
private:
    char board[3][3];
    char turn;
    char winner;

public:
    // Constructor
    Game() {
        resetGame();
    }

    // Reset Game
    void resetGame() {
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                board[i][j] = ' ';
            }
        }
        turn = 'X';
        winner = ' ';
    }

    // Print Board
    void printBoard() {
        cout << "\n";
        for (int i = 0; i < 3; i++) {
            cout << " ";
            for (int j = 0; j < 3; j++) {
                cout << board[i][j];
                if (j < 2) cout << " | ";
            }
            cout << "\n";
            if (i < 2) cout << "---|---|---\n";
        }
        cout << "\n";
    }

    // Make Move
    bool makeMove(int row, int col) {
        if (row < 0 || row > 2 || col < 0 || col > 2) {
            cout << "Invalid position!\n";
            return false;
        }

        if (board[row][col] != ' ') {
            cout << "Cell already occupied!\n";
            return false;
        }

        board[row][col] = turn;
        return true;
    }

    // Check Winner
    void checkWinner() {
        // Rows & Columns
        for (int i = 0; i < 3; i++) {
            if (board[i][0] == turn && board[i][1] == turn && board[i][2] == turn)
                winner = turn;

            if (board[0][i] == turn && board[1][i] == turn && board[2][i] == turn)
                winner = turn;
        }

        // Diagonals
        if (board[0][0] == turn && board[1][1] == turn && board[2][2] == turn)
            winner = turn;

        if (board[0][2] == turn && board[1][1] == turn && board[2][0] == turn)
            winner = turn;
    }

    // Switch Turn
    void switchTurn() {
        turn = (turn == 'X') ? 'O' : 'X';
    }

    // Check Draw
    bool isDraw() {
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                if (board[i][j] == ' ')
                    return false;
        return true;
    }

    // Getter
    char getWinner() {
        return winner;
    }

    char getTurn() {
        return turn;
    }
};

int main() {
    Game game;
    int row, col;

    cout << "Tic-Tac-Toe Game\n";

    while (true) {
        game.printBoard();

        cout << "Player " << game.getTurn() << ", enter row and column (0-2): ";
        cin >> row >> col;

        if (!game.makeMove(row, col)) {
            continue;
        }

        game.checkWinner();

        if (game.getWinner() != ' ') {
            game.printBoard();
            cout << "Player " << game.getWinner() << " wins!\n";
            break;
        }

        if (game.isDraw()) {
            game.printBoard();
            cout << "It's a draw!\n";
            break;
        }

        game.switchTurn();
    }

    return 0;
}

# OUTPUT
<img width="702" height="831" alt="image" src="https://github.com/user-attachments/assets/6d5e5f73-e41a-4da1-b395-80f414cf2a2f" />

