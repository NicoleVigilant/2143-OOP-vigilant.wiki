
# Polymorphism  

## Definition  
Polymorphism means "many forms" — the ability of a single function, operator, or method to behave differently depending based on the context it is used.  

Polymorphism is achieved in two main ways:  
1. **Overloading**  
2. **Overriding**  

- Allows one interface to represent different underlying behaviors.  

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/5d79da98-2d8d-41bf-9110-f724926c73f8" />


---

## Example (C++) – Runtime Polymorphism  

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() { cout << "Some sound" << endl; }
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof!" << endl; }
};

class Cat : public Animal {
public:
    void speak() override { cout << "Meow!" << endl; }
};

int main() {
    Animal* a1 = new Dog();
    Animal* a2 = new Cat();
    a1->speak();  // Woof!
    a2->speak();  // Meow!
    return 0;
}
