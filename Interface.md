
---

# **Interface**

## Definition
C++ does not have a separate `interface` keyword like Java.  
Instead, an interface is created using an **abstract class with only pure virtual methods**.

## Example (C++)
```cpp
class Printable {
public:
    virtual void print() = 0;
};
```
**Key Points:**
- Describes behaviors a class must implement
- Contains no data or method implementations
- Promotes loose coupling and flexible design
