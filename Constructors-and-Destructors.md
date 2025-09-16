
---

## **Constructors and Destructors**


## Definition
- A **constructor** is a method that is automatically called when an object of a class is created. It also initializes that newly created object.
- A **destructor**  is a special method that is called automatically when an object goes out of scope or when we delete the object with the delete expression.

A constructor usually has the same name as the class and can also be used to set values of the members of the class either to default or user-defined values. A constructor also doesn't have a return type (not even **void**) , so it is not a proper method.

In C++, a destructor has the same name as that of the class, and it does not have a return type. ~ precedes the identifier to indicate destructor.

## 💻 Example (C++)
```cpp
#include <iostream>
using namespace std;

class Person {
public:
    string name;

    // Constructor
    Person(string n) {
        name = n;
        cout << "Created: " << name << endl;
    }

    // Destructor
    ~Person() {
        cout << "Destroyed: " << name << endl;
    }
};

int main() {
    Person p1("Nicole");  // constructor runs
} // destructor runs automatically here
