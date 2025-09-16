
---

# **Constructors and Destructors**


## Definition
- A **constructor** is a method that is automatically called when an object of a class is created. It also initializes that newly created object.
- A **destructor**  is a special method that is called automatically when an object goes out of scope or when we delete the object with the delete expression.

A constructor usually has the same name as the class and can also be used to set values of the members of the class either to default or user-defined values. A constructor also doesn't have a return type (not even **void**) , so it is not a proper method.

In C++, a destructor has the same name as that of the class, and it does not have a return type. ~ precedes the identifier to indicate destructor.

## Example: 

```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    // Default constructor
    Point() {
        x = 0;
        y = 0;
        cout << "Default constructor called. Point at (" << x << ", " << y << ")" << endl;
    }

    // Parameterized constructor
    Point(int a, int b) {
        x = a;
        y = b;
        cout << "Parameterized constructor called. Point at (" << x << ", " << y << ")" << endl;
    }

   // Destructor
    ~Point() {
        cout << "Destructor called for Point at (" << x << ", " << y << ")" << endl;
    }

    void display() {
        cout << "(" << x << ", " << y << ")" << endl;
    }
};

int main() {
    Point p1;         // Calls default constructor
    Point p2(3, 4);   // Calls parameterized constructor

    p1.display();
    p2.display();
} // destructors for p1 and p2 are called automatically here

 /*
    Sample Output:
    Default constructor called. Point at (0, 0)
    Parameterized constructor called. Point at (3, 4)
    (0, 0)
    (3, 4)
    Destructor called for Point at (3, 4)
    Destructor called for Point at (0, 0)
    */
```
