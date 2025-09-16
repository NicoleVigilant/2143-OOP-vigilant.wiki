# Access Modifiers: Public, Private, and Protected  

## Definition  
Access modifiers in Object-Oriented Programming (OOP) control the **visibility** and **accessibility** of class members (variables and methods). They help enforce **encapsulation** by restricting how data and functions are accessed outside the class.  

---

## Public  
- Members declared as **public** can be accessed from **anywhere** in the program (inside the class, derived classes, or outside the class).  
- Often used for **interface methods** and constants that must be universally available.  

**Example (C++):**  
```cpp
#include <iostream>
using namespace std;

class Person {
public:
    string name;        // public member
    void introduce() {  // public method
        cout << "Hi, my name is " << name << endl;
    }
};

int main() {
    Person p;
    p.name = "Nicole";     // direct access (allowed)
    p.introduce();         // allowed
    return 0;
}
```
## Private

## Definition  
The **private** access modifier restricts access to class members (variables and methods) so that they can only be accessed **inside the class**.  

- Outside code **cannot** directly access private members.  
- Derived (child) classes also **cannot** access private members.  
- Private is commonly used to **protect data** and enforce encapsulation.  
- Access to private data is usually provided through **public methods** (getters and setters).  

---

## Example (C++)  

```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;   // private member (hidden from outside)

public:
    BankAccount(double b) : balance(b) {}

    void deposit(double amount) { balance += amount; }
    double getBalance() { return balance; }
};

int main() {
    BankAccount account(100);
    // account.balance = 500; ERROR: balance is private
    account.deposit(50);          //  Allowed
    cout << account.getBalance(); //  150
    return 0;
}
```
## Protected 

## Definition  
The **protected** access modifier allows class members to be accessed:  
- **Inside the class itself**  
- **By derived (child) classes**  
- **NOT by outside code** 

Protected is useful when designing **base classes** where you want child classes to reuse certain variables or methods, but you don’t want them directly exposed to the outside world.  

---

## Example (C++)  

```cpp
#include <iostream>
using namespace std;

class Animal {
protected:
    string species;  // accessible in derived class, hidden from outside
public:
    Animal(string s) : species(s) {}
};

class Dog : public Animal {
public:
    Dog(string s) : Animal(s) {}
    void showSpecies() {
        cout << "I am a " << species << endl;  // Allowed (inside derived class)
    }
};

int main() {
    Dog d("Golden Retriever");
    d.showSpecies();   //  Works
    // cout << d.species; ERROR: species is protected, not accessible outside
    return 0;
}
```
## **References**
- [CPP Reference – Access Specifiers](https://en.cppreference.com/w/cpp/language/access)  
- [GeeksforGeeks – Access Modifiers in C++](https://www.geeksforgeeks.org/access-modifiers-in-c/)  
