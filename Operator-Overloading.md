# Operator Overloading

## Definition
Operator overloading allows a class to redefine how operators (such as `+`, `-`, `==`, etc.) behave when used with objects of that class.  
This makes user-defined types behave more like built-in types, improving readability and usability.

Operator overloading does **not** change how operators work for built-in types, it only defines behavior for your own classes.

---

## Example (C++)

```cpp
class Point {
public:
    int x, y;

    // overload the + operator
    Point operator+(const Point& other) {
        Point result;
        result.x = x + other.x;
        result.y = y + other.y;
        return result;
    }
};
```
Usage:
```cpp
Point a{2, 3};
Point b{4, 1};

Point c = a + b;   // calls overloaded operator+
cout << c.x << ", " << c.y;   // Output: 6, 4
```
Why Use Operator Overloading?
- Makes objects easier to work with
- Allows intuitive operations like a + b or a == b
- Makes code cleaner and more readable
- Useful for math classes, strings, custom containers, etc.
