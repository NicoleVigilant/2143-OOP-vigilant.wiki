
---

# **Multiple Inheritance**

## Definition
Multiple inheritance occurs when a class inherits from **more than one base class**.  
C++ supports this, but it can introduce complexity such as the “diamond problem.”

<img width="450" height="180" alt="image" src="https://github.com/user-attachments/assets/74bfdac6-613b-406a-afd6-91d10e80513f" />


## Example (C++)
```cpp
// Base class
class MyClass {
  public:
    void myFunction() {
      cout << "Some content in parent class." ;
    }
};

// Another base class
class MyOtherClass {
  public:
    void myOtherFunction() {
      cout << "Some content in another class." ;
    }
};

// Derived class
class MyChildClass: public MyClass, public MyOtherClass {
};

int main() {
  MyChildClass myObj;
  myObj.myFunction();
  myObj.myOtherFunction();
  return 0;
}
```
**Key Points**
- A class can have multiple parent classes
- May require virtual inheritance to solve the diamond problem
- Powerful but should be used carefully