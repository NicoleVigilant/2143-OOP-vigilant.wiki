---

# **Abstract Classes and Methods**

## Definition
An abstract class is a class that cannot be instantiated.  
It exists to be inherited from, and usually contains **one or more pure virtual functions**.

A pure virtual function has **no implementation** in the base class.

## Example (C++)
```cpp
class Shape {
public:
    virtual void draw() = 0;  // pure virtual method
};
```
**Key Points**
- Abstract classes provide a blueprint
- Derived classes must implement pure virtual methods
- Helps enforce consistent behavior