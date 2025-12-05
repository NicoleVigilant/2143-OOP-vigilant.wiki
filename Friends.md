# Friends (C++ Specific)

## What Is a Friend in C++?

A **friend** is a function or another class that is allowed to access the **private** and **protected** members of a class.

Normally, private data is hidden but `friend` is a controlled exception to encapsulation.

C++ allows three kinds of friends:

1. **Friend function**
2. **Friend class**
3. **Friend method** (a method inside another class declared as a friend)

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/aedd8a55-bf3f-48f9-b574-d14ce1cc969c" />


---

## Why Use Friends?

Use friends when:

- Two classes must work very closely together  
- A function needs low-level access to the class data  
- Operator overloading requires access to private members (very common)

Avoid friends when:

- It breaks encapsulation without real need  
- You can solve the problem with public getters/setters

---

## Friend Function Example

```cpp
class Box {
private:
    int width;

public:
    Box(int w) : width(w) {}

    // Declare a friend function
    friend void printWidth(const Box& b);
};

// Friend function definition
void printWidth(const Box& b) {
    // Allowed to access private variable!
    cout << "Width = " << b.width << endl;
}
```
Here, printWidth() is not a member of the class,
but it can access private data because it is declared as a friend.

## Friend Class Example
```cpp
class Engine {
private:
    int horsepower = 300;

    // Car is allowed to see private members of Engine
    friend class Car;
};

class Car {
public:
    void showHP(const Engine& e) {
        cout << "Horsepower: " << e.horsepower << endl;
    }
};
```
Car can access Engine's private data because they are declared as friends.

### **Pros & Cons**
 **Advantages:**
* Allows tightly connected classes to collaborate
* Needed for operator overloads like <<
* Useful in helper/debugging functions

 **Disadvantages**
* Breaks strict encapsulation
* Can create code that is harder to maintain if overused

## Summary of Friend Types in C++

| Friend Type       | What It Does                                      |
|-------------------|---------------------------------------------------|
| **Friend function** | Gives one specific non-member function access to private members |
| **Friend class**    | Gives another entire class full access to private and protected members |
| **Friend method**   | Gives only one specific method of another class access |


