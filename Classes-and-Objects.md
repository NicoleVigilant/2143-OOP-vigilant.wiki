# Classes and Objects

## 📖 Definition
- A **class** is a blueprint that defines attributes (variables) and behaviors (methods).  
- An **object** is an instance of a class, created from the blueprint.  

## 💻 Example (C++)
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


## 📝 Notes
- Classes group **data (variables)** and **functions (methods)** together.  
- Objects are the **real instances** created from a class.  
- Multiple objects can be made from the same class, each with their own data.  
- Objects use the **dot operator (`.`)** to access class members.  
- This is the foundation of **Object-Oriented Programming (OOP)**, and everything else (inheritance, encapsulation, polymorphism) builds on it.  

## 🔗 References
- [C++ Classes and Objects – w3schools](https://www.w3schools.com/cpp/cpp_classes.asp)  
- [Classes and Objects in C++ – GeeksforGeeks](https://www.geeksforgeeks.org/c-classes-and-objects/)  
- [C++ Classes and Objects – Programiz](https://www.programiz.com/cpp-programming/object-class)





