A **method** is a function that is defined inside a class and operates on the objects of that class. Methods can manipulate the object's data (attributes) and define the behavior of the class.

![9679ceaf-0c2a-4209-8ed5-4b107ab1c634_class](https://github.com/user-attachments/assets/26e55962-14d8-4d7d-b349-767e01dc31e9)

1. **Instance Methods**: These work with specific instances of a class and can access the instance’s attributes.
2. **Static Methods**: These belong to the class itself, not any specific object, and can be called without creating an instance.
3. **Virtual Methods**: Used in inheritance to allow a derived class to override a method of the base class.

### Example:
```
#include <iostream>
using namespace std;

class MyClass {
private:
    int data;

public:
    // Constructor
    MyClass(int value) : data(value) {}

    // Instance Method
    void displayData() {
        cout << "Data: " << data << endl;
    }

    // Static Method
    static void staticMethod() {
        cout << "This is a static method." << endl;
    }
};

int main() {
    MyClass obj(42);    // Creating an object
    obj.displayData();   // Calling instance method

    MyClass::staticMethod();  // Calling static method
    return 0;
}
```
- `displayData()`: An **instance method** that accesses and prints the object's `data`.
- `staticMethod()`: A **static method** that can be called without an object, directly through the class.

![C++_OOPs_Example2](https://github.com/user-attachments/assets/a88b5ca1-b322-4001-a60e-82c34451d299)

### Summary:
- **Methods** define the behavior of a class.
- Instance methods operate on an object's data, while static methods belong to the class itself.
- Methods can be customized using inheritance and polymorphism (virtual methods).