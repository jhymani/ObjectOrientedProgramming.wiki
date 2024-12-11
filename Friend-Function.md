A **friend function** is a non-member function that has access to the private and protected members of a class. It is declared inside the class with the `friend` keyword.

![FriendFunctioninC-660x328](https://github.com/user-attachments/assets/4a210774-334f-4b08-a044-5c70defbc107)

**Key Points**:
- It can access private and protected members of a class.
- It is not a member of the class but can still operate on its internals.
- Cannot access the `this` pointer, as it’s not a member function.

**When to Use**:
- When external functions or operator overloads need access to a class’s private data without being a member.

---

**Example**:

```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double length;

public:
    Box(double l) : length(l) {}
    friend double getLength(Box& b);  // Friend function declaration
};

double getLength(Box& b) {
    return b.length;  // Accesses private member 'length'
}

int main() {
    Box box(10.5);
    cout << "Box length: " << getLength(box) << endl;
    return 0;
}
```
- `getLength` is a **friend function** of `Box`, allowing it to access the private `length` member.

---

### **Advantages**:
- Provides controlled access to private data.
- Useful for operator overloading.

### **Disadvantages**:
- Can break encapsulation if overused.
- Increases coupling between classes.

A **friend class** can also be granted access to another class's private members.