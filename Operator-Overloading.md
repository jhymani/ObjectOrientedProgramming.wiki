**Operator Overloading** allows you to define custom behavior for operators (like `+`, `-`, `*`, etc.) when they are used with user-defined types (classes or structs). It enables objects of a class to be manipulated using operators, similar to built-in data types.

![1674741519452-Operator Overloading in Cpp1](https://github.com/user-attachments/assets/1dfbad90-f183-407b-9f4b-53dce45f44e8)


### **Key Points**:
- You can overload operators to perform operations between objects of a class.
- Operator overloading makes your class more intuitive and easier to use.

### **Example of Operator Overloading**:

Let's overload the `+` operator to add two `Complex` numbers.

```
#include <iostream>
using namespace std;

class Complex {
public:
    int real, imag;

    Complex(int r, int i) : real(r), imag(i) {}

    // Overload the + operator to add two Complex objects
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(3, 4), c2(1, 2);
    Complex c3 = c1 + c2;  // Uses overloaded + operator
    c3.display();  // Output: 4 + 6i
    return 0;
}
```

### **Explanation**:
- `operator+` is overloaded to define how two `Complex` numbers should be added together.
- When `c1 + c2` is used, the overloaded `operator+` is invoked, adding the real and imaginary parts separately.

### **Key Operators That Can Be Overloaded**:
- Arithmetic operators (`+`, `-`, `*`, `/`)
- Comparison operators (`==`, `!=`, `<`, `>`)
- Assignment operators (`=`, `+=`, `-=`)
- Stream insertion (`<<`) and extraction (`>>`) operators