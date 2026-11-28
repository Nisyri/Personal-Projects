# ATM Machine Simulator

## Guide

What to build: A console menu where a user enters a PIN (with a maximum of 3 attempts) and can check their balance, deposit money, withdraw money (preventing overdrafts), or exit.

Selection focus: switch statement for menu navigation; if-else for validating PIN attempts and checking sufficient balance.

Repetition focus: A do-while loop to keep returning to the main menu until the user selects "Exit," plus a for or while loop to count failed PIN attempts.

### 1st iteration code
```cpp
#include <iostream>

using namespace std;


int main ()
{
    int balance = 1000;
    int pinNo = 123456;
    int userinput;
    int attempt = 3;
    int business;
    int moneyIn;
    int moneyOut;

    cout << "Welcome to Bank A Berhad. Please Enter Your Pin Number (6 PIN) : ";
    cin >> userinput;

    if ( userinput == pinNo)
    {
        cout << "Correct PIN. Welcome User. Please choose your business today: ";
        cout << "Press 1 = Outstanding balance \n2 = Deposit money\n3 = Withdraw money ";

        switch(business) {
        case 1:
            cout << "Outstanding balance\n";
            cout << "Your balance is RM" << balance << ".\n";
            break;
        case 2:
            cout << "Deposit money\n";
            cout << "Enter amount of money you want to deposit (RM): ";
            cin >> moneyIn;
            balance += moneyIn;
            break;
        case 3:
            cout << "Withdraw money\n";
            cout << "Enter amount of money you want to withdraw (RM): ";
            cin >> moneyOut;
            balance += moneyOut;
            break;
        default: "Exit.\n";
            break;
        }
    }
    else
    {
        cout << "Wrong PIN. You have " << attempt << " attempt left.\n";
        while (attempt > 0)
        {
            cout << "Enter PIN again :" << endl;
            cin >> userinput;

            if (userinput == pinNo)
                break;
            else
                attempt--;
        }
    cout << "Maximum attempt used. Please wait 24 hours to try again.";
}
cout << "Thank you for using our services.";
return 0;
}
```

### 2nd iteration code
```cpp
#include <iostream>
#include <iomanip>

using namespace std;

int main ()
{
    cout << fixed << setprecision(2);
    
    double balance = 1000.00;
    int pinNo = 123456;
    int userinput;
    int attempt = 3;
    bool isAuthenticated = false;
    int business;


    cout << "Welcome to Bank A Berhad.\n";

    while (attempt > 0) {
        cout << "Please enter your pin number (6 PIN) : ";
        cin >> userinput;

        if ( userinput == pinNo)
        {
            isAuthenticated = true;
            break;
        }
        else 
        {
            attempt--;
            if (attempt > 0) {
                    cout << "Wrong PIN. You have " << attempt << " attempt left.\n";
                }
        
        }
           
    }
    
    if (!isAuthenticated) {
        cout << "\nMaximum attempts used. Please wait 24 hours to try again.\n";
        return 0; 
    }

    do {
        
        cout << "\n--- Main Menu ---\n"
             << "1 = Outstanding balance\n"
             << "2 = Deposit money\n"
             << "3 = Withdraw money\n"
             << "4 = Exit\n"
             << "Choose your option: ";
        cin >> business;

        switch (business) {
            case 1:
                cout << "Your current balance is RM" << balance << ".\n";
                break;

            case 2: {
                double moneyIn;
                cout << "Enter amount to deposit (RM): ";
                cin >> moneyIn;

                if (moneyIn > 0) {
                    balance += moneyIn;
                    cout << "Successfully deposited RM" << moneyIn 
                         << ". New balance: RM" << balance << "\n";
                } else {
                    cout << "Invalid amount. Deposit must be greater than RM0.\n";
                }
                break;
            }

            case 3: {
                double moneyOut;
                cout << "Enter amount to withdraw (RM): ";
                cin >> moneyOut;

                if (moneyOut <= 0) {
                    cout << "Invalid amount. Withdrawal must be greater than RM0.\n";
                } else if (moneyOut > balance) {
                    cout << "Insufficient funds! Your balance is only RM" << balance << ".\n";
                } else {
                    balance -= moneyOut;
                    cout << "Please collect your cash. New balance: RM" << balance << "\n";
                }
                break;
            }

            case 4:
                cout << "Exiting menu...\n";
                break;

            default:
                cout << "Invalid option. Please enter 1, 2, 3, or 4.\n";
                break;
        }

    } while (business != 4);

    cout << "Thank you for using Bank A Berhad.\n";
    return 0;
}
```

## Output

<img width="527" height="720" alt="Screenshot 2026-11-28 165354" src="https://github.com/user-attachments/assets/5e3eabb2-fadc-4360-b37d-48289ac9ba1d" />
