# Instance Variables vs Member Variables vs Class Variables

## Instance Variables
Instance variables are variables that **belong to each object** created from a class.  
Each object gets its **own copy** of the variable.

They are usually declared **inside the class but outside any method**.

### Example
```cpp
class Student {
public:
    string name;
    int age;        // instance variables
};
```
If you create two Student objects, each student has its own name and age.
```cpp
Student a, b;
a.age = 20;
b.age = 25;   // different object, different value
```
Instance variables = stored per object.

## Member Variables
Member variables is a more general term in C++.
It simply means any variable inside a class.

This includes:
* Instance variables
* Static (class) variables

So:
- All instance variables are member variables
- Not all member variables are instance variables

Example showing both:

```cpp
class Car {
public:
    string model;        // instance member variable
    static int count;    // static member variable
};
```
## Class Variables (Static Variables)

A **class variable** is a variable shared by **all objects** of a class.  
In C++, this is created using the `static` keyword.

There is **only one copy** of a static variable, no matter how many objects you create.

---

### Example
```cpp
class Car {
public:
    static int carCount;   // class variable (shared)
    string model;          // instance variable (per object)
};

// definition outside the class
int Car::carCount = 0;
```
Every constructor might increase the count:
```cpp
Car() {
    carCount++;   // updates the shared class variable
}
```
## Summary Table

| Type of Variable      | Belongs To        | How Many Copies?   | Keyword     | Example                |
|-----------------------|-------------------|---------------------|-------------|------------------------|
| **Instance Variable** | Each object       | One per object      | *(none)*    | `string name;`         |
| **Member Variable**   | The class (general term) | Depends | none / static | Any variable inside a class |
| **Class Variable**    | The class itself  | One total           | `static`    | `static int count;`    |




