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
# QUESTION 3:
<img width="453" height="584" alt="image" src="https://github.com/user-attachments/assets/8773b5c2-b5a4-4836-b60c-6bd80ec078c2" />





#include <iostream>

#include <fstream>

#include <vector>

using namespace std;

class Employee {
private:
    int employee_id;
    string name;
    float salary;

public:
    // Constructor
    
    Employee() {
        employee_id = 0;
        name = "";
        salary = 0;
    }

    // Parameterized Constructor
    Employee(int id, string n, float s) {
        employee_id = id;
        name = n;
        salary = s;
    }

    // Calculate Salary (Bonus - Deduction Logic)
    void calculateSalary() {
        float bonus = salary * 0.10;      // 10% bonus
        float deduction = salary * 0.05;  // 5% deduction
        salary = salary + bonus - deduction;
    }

    // Read from file
    void readFromFile(ifstream &inFile) {
        inFile >> employee_id >> name >> salary;
    }

    // Write to file
    void writeToFile(ofstream &outFile) {
        outFile << employee_id << " " << name << " " << salary << endl;
    }

    // Display (optional)
    void display() {
        cout << employee_id << " " << name << " " << salary << endl;
    }
};

int main() {

    ifstream inFile("employees.txt");
    ofstream outFile("updated_employees.txt");

    // Exception Handling (File check)
    if (!inFile) {
        cout << "Error: Input file not found!" << endl;
        return 1;
    }

    if (!outFile) {
        cout << "Error: Cannot create output file!" << endl;
        return 1;
    }

    vector<Employee> employees;

    // Read data from file
    while (!inFile.eof()) {
        Employee emp;
        emp.readFromFile(inFile);

        if (inFile) { // ensure valid read
            employees.push_back(emp);
        }
    }

    // Process salary
    for (auto &emp : employees) {
        emp.calculateSalary();
    }

    // Write updated data to file
    for (auto &emp : employees) {
        emp.writeToFile(outFile);
    }

    // Optional display
    cout << "\nUpdated Employee Records:\n";
    for (auto &emp : employees) {
        emp.display();
    }

    inFile.close();
    outFile.close();

    return 0;
}

# OUTPUT

<img width="394" height="184" alt="image" src="https://github.com/user-attachments/assets/1e628817-734b-4042-9bfe-d8897b222da4" />
