
# Inheritance  

## Definition  
The mechanism where a new class called a **subclass** or **derived class** is created based on an existing class called the **parent class** or **base class**. The derived class acquires all the properties of the base class.  

- Promotes **code reuse**.  
- Supports **hierarchical classification**.  

**Types of Inheritance:**
1. Single inheritance
2. Multilevel inheritance
3. Multiple inheritance
4. Hierarchical inheritance
5. Hybrid inheritance

**Example:** Dog inherits from animal class

<img width="500" height="460" alt="image" src="https://github.com/user-attachments/assets/a25639c7-9655-46c5-8500-4c713e24e950" />


---

## Coded Example (C++)  

```cpp
#include <iostream>
using namespace std;

class Vehicle {
public:
    void start() { cout << "Vehicle starting..." << endl; }
};

class Car : public Vehicle {
public:
    void drive() { cout << "Car driving..." << endl; }
};

int main() {
    Car myCar;
    myCar.start();  // inherited from Vehicle
    myCar.drive();  // defined in Car
    return 0;
}
