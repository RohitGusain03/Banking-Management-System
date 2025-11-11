#include <iostream>
#include <fstream>
#include <iomanip>
#include <cstring>
using namespace std;

class BankAccount {
    int accountNumber;
    char name[50];
    double balance;

public:
    void createAccount() {
        cout << "\nEnter Account Number: ";
        cin >> accountNumber;
        cin.ignore();
        cout << "Enter Account Holder Name: ";
        cin.getline(name, 50);
        cout << "Enter Initial Deposit: ";
        cin >> balance;
        cout << "\nAccount Created Successfully!\n";
    }

    void showAccount() const {
        cout << "\nAccount Number: " << accountNumber;
        cout << "\nAccount Holder: " << name;
        cout << "\nBalance: ₹" << fixed << setprecision(2) << balance << endl;
    }

    void deposit(double amount) {
        balance += amount;
    }

    void withdraw(double amount) {
        if (balance >= amount)
            balance -= amount;
        else
            cout << "Insufficient balance!\n";
    }

    int getAccountNumber() const { return accountNumber; }
    double getBalance() const { return balance; }
};

// Function declarations
void writeAccount();
void displayAccount(int);
void depositWithdraw(int, int);

int main() {
    int choice, num;
    do {
        cout << "\n===== BANK MANAGEMENT SYSTEM =====";
        cout << "\n1. Create New Account";
        cout << "\n2. Deposit Amount";
        cout << "\n3. Withdraw Amount";
        cout << "\n4. Display Account";
        cout << "\n5. Exit";
        cout << "\nChoose an option: ";
        cin >> choice;

        switch (choice) {
        case 1:
            writeAccount();
            break;
        case 2:
            cout << "\nEnter Account No: ";
            cin >> num;
            depositWithdraw(num, 1);
            break;
        case 3:
            cout << "\nEnter Account No: ";
            cin >> num;
            depositWithdraw(num, 2);
            break;
        case 4:
            cout << "\nEnter Account No: ";
            cin >> num;
            displayAccount(num);
            break;
        case 5:
            cout << "\nThank you for using the system!\n";
            break;
        default:
            cout << "\nInvalid option!\n";
        }
    } while (choice != 5);

    return 0;
}

void writeAccount() {
    BankAccount acc;
    ofstream outFile("bankdata.txt", ios::binary | ios::app);
    acc.createAccount();
    outFile.write(reinterpret_cast<char*>(&acc), sizeof(BankAccount));
    outFile.close();
}

void displayAccount(int n) {
    BankAccount acc;
    ifstream inFile("bankdata.txt", ios::binary);
    bool found = false;
    while (inFile.read(reinterpret_cast<char*>(&acc), sizeof(BankAccount))) {
        if (acc.getAccountNumber() == n) {
            acc.showAccount();
            found = true;
        }
    }
    inFile.close();
    if (!found) cout << "\nAccount not found.\n";
}

void depositWithdraw(int n, int option) {
    fstream file("bankdata.txt", ios::binary | ios::in | ios::out);
    BankAccount acc;
    bool found = false;
    while (!file.eof() && file.read(reinterpret_cast<char*>(&acc), sizeof(BankAccount))) {
        if (acc.getAccountNumber() == n) {
            acc.showAccount();
            double amt;
            if (option == 1) {
                cout << "\nEnter amount to deposit: ";
                cin >> amt;
                acc.deposit(amt);
            } else if (option == 2) {
                cout << "\nEnter amount to withdraw: ";
                cin >> amt;
                acc.withdraw(amt);
            }
            int pos = (-1) * static_cast<int>(sizeof(BankAccount));
            file.seekp(pos, ios::cur);
            file.write(reinterpret_cast<char*>(&acc), sizeof(BankAccount));
            cout << "\nRecord Updated.\n";
            found = true;
            break;
        }
    }
    file.close();
    if (!found) cout << "\nAccount not found.\n";
}
