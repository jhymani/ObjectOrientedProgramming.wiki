- **Static Variables**: A **static variable** in a class is shared by all instances of that class. It means that all objects of the class have access to the same variable, rather than each object having its own copy.

- **Static Methods**: A **static method** belongs to the class itself rather than any instance of the class. This means that a static method can be called without creating an object of the class. Static methods can only access other static members (variables or methods) of the class.

- **Static variables** are initialized only once and retain their value across function calls.
- **Static methods** do not require an object to be called, and they can only access static members of the class.

![2023_01_MicrosoftTeams-image-257](https://github.com/user-attachments/assets/5aafb3e4-7cb9-466a-bdef-7846b54e22e8)

**Example**:

```
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;  // Static variable

    // Static method
    static void increment() {
        count++;
    }

    static void display() {
        cout << "Count: " << count << endl;
    }
};

// Initialize the static variable
int Counter::count = 0;

int main() {
    Counter::increment();  // Call static method without creating an object
    Counter::increment();
    
    Counter::display();  // Display count using static method

    // You can also create objects, but they share the same static variable
    Counter obj1;
    Counter obj2;
    
    obj1.increment();
    obj2.increment();

    obj1.display();  // Count will be shared across objects
    return 0;
}
```
