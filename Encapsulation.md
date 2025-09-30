# Encapsulation  

## Definition  
Encapsulation is the process of **bundling data (variables)** and the **methods (functions)** that operate on that data into a single unit (a class), while restricting direct access to some components.  

- Helps maintain **data integrity**.  
- Enforced using **access modifiers** (public, private, protected).  
- Only specific methods (getters/setters) provide controlled access.  

---

## Example (C++)  

```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;  // hidden from outside

public:
    BankAccount(double b) : balance(b) {}

    void deposit(double amount) { balance += amount; }
    double getBalance() { return balance; }
};

int main() {
    BankAccount account(100);
    account.deposit(50);
    cout << account.getBalance();  //  150
    // account.balance = 1000;  ERROR: balance is private
    return 0;
}
