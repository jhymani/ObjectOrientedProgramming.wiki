### **Method Overloading** in C++:

Method overloading allows a class to have multiple methods with the same name but different parameter lists (number or type of parameters). This enables a function to perform similar tasks with different types or numbers of inputs.

### Key Points:
- Functions must have different **parameter types** or **number of parameters**.
- Overloading is a form of **compile-time polymorphism** (resolved at compile time).

###Example of Method Overloading:

```
#include <iostream>
using namespace std;

class MathOperations {
public:
    // Overloaded method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method to add two floating-point numbers
    double add(double a, double b) {
        return a + b;
    }

    // Overloaded method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    MathOperations math;

    cout << "Sum of two integers: " << math.add(5, 3) << endl;       // Calls add(int, int)
    cout << "Sum of two doubles: " << math.add(2.5, 3.7) << endl;    // Calls add(double, double)
    cout << "Sum of three integers: " << math.add(1, 2, 3) << endl;  // Calls add(int, int, int)

    return 0;
}
```

In this example, the function `add()` is overloaded to handle different types and numbers of parameters, demonstrating method overloading in C++.