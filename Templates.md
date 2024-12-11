In C++, **templates** are a powerful feature that allows you to write generic code that works with any data type. Templates enable the creation of functions and classes that can operate on different types without being rewritten for each type.

![C-templates](https://github.com/user-attachments/assets/f6d54748-88d3-4755-920b-7a8779fd0469)

### **Key Concepts**:
- **Function Templates**: A way to write a function that works with any data type.
- **Class Templates**: A way to define a class that can operate on any data type.
- **Type Safety**: Templates allow type-safe operations without needing to cast types explicitly.

### **1. Function Templates**:
A **function template** allows you to define a function that can work with any data type. You specify the type as a placeholder, and the compiler generates the appropriate function when the type is known.

#### **Example of Function Template**:

```
#include <iostream>
using namespace std;

// Function template
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Sum of integers: " << add(5, 10) << endl;           // Works with int
    cout << "Sum of doubles: " << add(5.5, 10.5) << endl;       // Works with double
    return 0;
}
```
---

### **2. Class Templates**:
A **class template** allows you to define a class that can operate with any data type. This is useful when creating containers like arrays, stacks, or linked lists.

**Example of Class Template**:

```
#include <iostream>
using namespace std;

// Class template
template <typename T>
class Box {
private:
    T value;
public:
    void setValue(T v) { value = v; }
    T getValue() { return value; }
};

int main() {
    Box<int> intBox;
    intBox.setValue(5);
    cout << "Box contains: " << intBox.getValue() << endl;

    Box<string> strBox;
    strBox.setValue("Hello");
    cout << "Box contains: " << strBox.getValue() << endl;

    return 0;
}
```
---

### **Template Specialization**:
In some cases, you may want to customize the behavior of a template for a specific data type. This is known as **template specialization**.

**Example of Template Specialization**:

```
#include <iostream>
using namespace std;

// Primary template
template <typename T>
void print(T t) {
    cout << "Generic print: " << t << endl;
}

// Specialized template for int
template <>
void print<int>(int t) {
    cout << "Specialized print for int: " << t << endl;
}

int main() {
    print(5);          // Calls specialized print for int
    print(3.14);       // Calls generic print
    return 0;
}
```

### **Summary**:
- **Templates** in C++ allow you to write generic functions and classes that work with any data type.
- **Function Templates** allow you to define functions for any data type.
- **Class Templates** allow you to create classes that can operate with any data type.
- **Template Specialization** allows for custom behavior for specific types. 

Templates provide type safety and help avoid code duplication while maintaining flexibility in your code.