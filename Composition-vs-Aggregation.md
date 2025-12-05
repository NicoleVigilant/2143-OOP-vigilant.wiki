# Composition vs Aggregation

In Object-Oriented Programming, **composition** and **aggregation** describe “has-a” relationships between objects.  
They differ in **ownership** and **lifecycle dependency**.

---

## Aggregation (Weak Has-A Relationship)

Aggregation means:

- The whole **does not own** the part  
- The part can exist **independently**  
- Their lifecycles are **not tied together**

### Example: Teacher–Students  
If a `Teacher` object is destroyed, the `Student` objects still exist.

### C++ Example (Aggregation)
```cpp
#include <iostream>
#include <vector>
using namespace std;

class Student {
public:
    string name;
    Student(string n) : name(n) {}
};

class Teacher {
private:
    vector<Student*> students;   // Teacher does NOT own the students
public:
    void addStudent(Student* s) {
        students.push_back(s);
    }

    void listStudents() {
        for (auto s : students)
            cout << s->name << endl;
    }
};

int main() {
    Student s1("Alice");
    Student s2("Bob");

    Teacher t;
    t.addStudent(&s1);
    t.addStudent(&s2);

    t.listStudents();
}
```
## Composition (Strong Has-A Relationship)

Composition means:

- The whole **owns** the part  
- The part **cannot** exist independently  
- If the whole is destroyed, the part is destroyed too  

### Example: Car–Engine  
An engine does not meaningfully exist without the car.

### C++ Example (Composition)

```cpp
#include <iostream>
using namespace std;

class Engine {
public:
    void start() {
        cout << "Engine started!" << endl;
    }
};

class Car {
private:
    Engine engine;   // Car owns the Engine
public:
    void startCar() {
        engine.start();
    }
};

int main() {
    Car c;
    c.startCar();
}
```
## Comparison: Aggregation vs Composition

| Feature                           | **Aggregation**                     | **Composition**                          |
|----------------------------------|-------------------------------------|-------------------------------------------|
| **Ownership**                    | Whole does **not** own the part     | Whole **owns** the part                   |
| **Object Lifecycle**             | Part has an **independent** life     | Part's life is **dependent** on the whole |
| **If the whole is destroyed…**   | The part **continues to exist**      | The part is **destroyed with it**         |
| **Relationship Strength**        | **Weak** “has-a”                     | **Strong** “has-a”                        |
| **Common Example**  | Teacher → Students                   | Car → Engine                 |

---