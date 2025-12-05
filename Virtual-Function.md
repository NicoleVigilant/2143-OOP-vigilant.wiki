# Virtual Functions

## Definition
A virtual function is a function in a base class that is meant to be **overridden** in derived classes.  
It allows C++ to choose the correct function **at runtime**, based on the *actual object type*.

This enables **runtime polymorphism**.

---

## Why Virtual Functions Are Important
Normally, when calling a function through a base class pointer, C++ uses the base class version.  
With virtual functions, C++ instead uses the **derived class version** if one exists.

This allows flexible and reusable designs.

---

## Example (C++)

```cpp
class Animal {
public:
    virtual void speak() {   // virtual function
        cout << "Animal sound\n";
    }
};

class Dog : public Animal {
public:
    void speak() override {  // overriding the base version
        cout << "Bark!\n";
    }
};

int main() {
    Animal* a = new Dog();
    a->speak();               // Output: Bark!
}
```
**Explanation:**
* a is an Animal*, but it actually points to a Dog
* Because speak() is virtual, the Dog version runs
* This is runtime polymorphism

## The `override` Keyword

The `override` keyword is optional but recommended.

```cpp
void speak() override;
```
**It tells the compiler:**
* This function is meant to override a base class function
* If it does not match the base class signature correctly, the compiler will give an error
* This helps prevent mistakes when inheriting and overriding functions

**When to Use Virtual Functions:**
* Use virtual functions when:
* You want polymorphism
* You want base class pointers to call derived class versions
* You are designing a base class meant to be extended

**Avoid using virtual functions when:**
* You do not need overriding
* The class is not intended to be inherited

