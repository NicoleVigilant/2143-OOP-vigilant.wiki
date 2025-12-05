# Classes and Objects

##  Definition
- A **class** is a blueprint that defines attributes (variables) and behaviors (methods).  
- An **object** is an instance of a class, created from the blueprint.  

In Object-Oriented Programming, classes and objects are the foundation of everything else. A class groups **data (variables)** and **functions (methods)** together so they can be treated as one logical unit. An object is the real world instance created from that blueprint. Multiple objects can be created from the same class, each holding its own values but sharing the same structure. Objects use the **dot operator (`.`)** to access attributes and call methods.  

This idea of bundling data and behavior together is what makes OOP powerful. It allows us to model real world things (like a car, bank account, or student) directly in code, making programs easier to understand and maintain.

<img width="748" height="559" alt="image" src="https://github.com/user-attachments/assets/2608c3a5-8916-429d-b3d2-7accc18f0bb2" />


##  Example (C++)
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;
    int year;

    void displayInfo() {
        cout << brand << " (" << year << ")" << endl;
    }
};

int main() {
    Car myCar;              // Object
    myCar.brand = "Toyota"; // Set attributes
    myCar.year = 2020;
    myCar.displayInfo();    // Call method
} 
```

##  References
- [C++ Classes and Objects – w3schools](https://www.w3schools.com/cpp/cpp_classes.asp)  
- [Classes and Objects in C++ – GeeksforGeeks](https://www.geeksforgeeks.org/c-classes-and-objects/)  
- [C++ Classes and Objects – Programiz](https://www.programiz.com/cpp-programming/object-class)





