**Function Overloading** is a feature in C++ where you can define multiple functions with the same name but different parameters. The correct function is chosen based on the number and types of arguments passed when the function is called.

### **Key Points**:
- Function overloading occurs when two or more functions in the same scope have the same name but differ in parameter types or the number of parameters.
- It allows functions to perform similar tasks with different types or numbers of inputs.

![1674741519452-Operator Overloading in Cpp1](https://github.com/user-attachments/assets/b997bba6-e33c-4302-896e-becb7405ad8c)

### **Example of Function Overloading**:

```
#include <iostream>
using namespace std;

class Print {
public:
    // Overloaded function to print an integer
    void display(int i) {
        cout << "Integer: " << i << endl;
    }

    // Overloaded function to print a double
    void display(double d) {
        cout << "Double: " << d << endl;
    }

    // Overloaded function to print a string
    void display(string s) {
        cout << "String: " << s << endl;
    }
};

int main() {
    Print obj;

    obj.display(5);       // Calls the display(int)
    obj.display(3.14);    // Calls the display(double)
    obj.display("Hello"); // Calls the display(string)

    return 0;
}
```

### **Explanation**:
- The `display()` function is overloaded three times: one for an integer, one for a double, and one for a string.
- The compiler selects the correct function based on the argument type when calling `obj.display()`.

### **Rules for Function Overloading**:
1. **Different Parameter Types**: Functions must differ in the type of parameters (e.g., one takes `int`, another takes `double`).
2. **Different Number of Parameters**: You can also overload functions based on the number of parameters.
3. **Return Type Doesn't Matter**: You cannot overload a function based on return type alone.

### **Advantages of Function Overloading**:
- **Improved Readability**: You can use the same function name to perform similar operations with different data types.
- **Code Reusability**: Instead of creating different names for similar functions, you can use overloading to avoid redundancy.