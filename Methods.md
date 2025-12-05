# Methods

## Definition
Methods are functions that belong to a class.  
They define what actions an object can perform and often work with the object's data (instance variables).

Methods describe the *behavior* of a class.

## Example (C++)
```cpp
class Dog {
public:
    void bark() {                 // method
        cout << "Woof!\n";
    }

    void setName(string n) {      // method with parameter
        name = n;
    }

private:
    string name;
};
```
**Key Points**

- Methods operate on an object’s data
- Can return values or modify state
- Access levels: public, private, protected
- Methods support overloading and overriding