**Multiple inheritance** is a feature in C++ where a class can inherit from more than one base class. This allows a derived class to have characteristics (data members and methods) from multiple parent classes. 

While this can be useful in certain cases, multiple inheritance can also lead to complexities such as the **diamond problem**, which occurs when two base classes inherit from a common ancestor, and the derived class inherits from both of them. This creates ambiguity regarding which version of the ancestor's members the derived class should inherit.

![images](https://github.com/user-attachments/assets/6bae5e91-58cf-4485-995e-9e0454547bb9)


### Example of Multiple Inheritance:

```cpp
#include <iostream>
using namespace std;

// Base class 1
class Person {
public:
    string name;
    void setName(string n) {
        name = n;
    }
};

// Base class 2
class Worker {
public:
    int workerID;
    void setWorkerID(int id) {
        workerID = id;
    }
};

// Derived class (inherits from both Person and Worker)
class Manager : public Person, public Worker {
public:
    void display() {
        cout << "Manager Name: " << name << endl;
        cout << "Worker ID: " << workerID << endl;
    }
};

int main() {
    Manager manager;

    // Setting properties from both base classes
    manager.setName("Jhymani");
    manager.setWorkerID(101);

    // Displaying the properties
    manager.display();

    return 0;
}
```

### Explanation:
- **Class `Manager`**: Inherits both from `Person` and `Worker`. Therefore, it has access to both the `name` and `workerID` properties and methods like `setName()` and `setWorkerID()`.
- **Multiple inheritance**: The `Manager` class inherits properties and methods from more than one base class.

### Output:
```
Manager Name: Jhymani
Worker ID: 101
```
