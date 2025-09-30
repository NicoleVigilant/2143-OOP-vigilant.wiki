
---

##  Inheritance  

```markdown
# Inheritance  

## Definition  
The mechanism where a new class called a subclass or derived class is created based on an existing class called the parent class or base class. The derived class acquires all the properties of the base class.

- Promotes **code reuse**.  
- Supports **hierarchical classification**.  
  

---

## Example (C++)  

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
