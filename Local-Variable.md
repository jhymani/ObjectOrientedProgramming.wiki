A **local variable** is a variable that is declared and used within a function or block of code. Its scope is limited to the function or block in which it is defined, meaning it cannot be accessed outside that function or block.

![VariablesinC-660x330](https://github.com/user-attachments/assets/85ab3afb-b990-47d0-87fb-a29b25386fed)


### **Key Points**:
- **Scope**: A local variable can only be accessed within the function or block where it is declared.
- **Lifetime**: It is created when the function is called and destroyed when the function exits.
- **Memory**: It is stored on the stack, and its memory is automatically reclaimed once it goes out of scope.

### **Example**:

```
#include <iostream>
using namespace std;

void myFunction() {
    int localVar = 10;  // Local variable
    cout << "Local variable value: " << localVar << endl;
}

int main() {
    myFunction();  // Local variable 'localVar' is used inside this function
    // cout << localVar;  // Error: 'localVar' is not accessible here
    return 0;
}
```

### **Explanation**:
- `localVar` is a **local variable** declared inside `myFunction()`.
- It is only accessible within `myFunction()` and cannot be used in `main()` or outside the function.
- Once `myFunction()` finishes execution, `localVar` is destroyed.

### **Advantages of Local Variables**:
- **Encapsulation**: They help encapsulate temporary data within a function, preventing conflicts with other functions.
- **Memory Efficiency**: They are created and destroyed dynamically, ensuring that memory is used efficiently.