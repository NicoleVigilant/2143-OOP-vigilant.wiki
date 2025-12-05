---

# **Method Overloading**

## Definition
Method overloading occurs when multiple methods in a class have the **same name** but **different parameter lists**.  
The compiler decides which version to call based on the arguments used.

## Example (C++)
```cpp
class Print {
public:
    void show(int x) {
        cout << "Integer: " << x << endl;
    }

    void show(string s) {
        cout << "String: " << s << endl;
    }

    void show(int x, int y) {
        cout << "Sum: " << x + y << endl;
    }
};
```
**Key Points:**
- Same method name
- Different parameter types or quantity
- Improves code readability