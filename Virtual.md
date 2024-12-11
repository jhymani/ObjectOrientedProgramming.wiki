In Object-Oriented Programming (OOP), **virtual** is a keyword used to enable **dynamic polymorphism**. It allows a method in a base class to be overridden in a derived class, ensuring the correct method is called at runtime, depending on the object type.

- **Virtual Functions**: Functions in a base class marked with the `virtual` keyword can be overridden in derived classes.
- **Purpose**: This supports runtime polymorphism, allowing different behaviors based on the object type.

### **Example**:

```
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {  // Virtual function
        cout << "Some animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {  // Overriding the virtual function
        cout << "Bark" << endl;
    }
};

int main() {
    Animal* animal = new Dog();  // Base pointer, derived object
    animal->sound();  // Calls Dog's sound() due to virtual
    delete animal;
    return 0;
}
```

### **Explanation**:
- `sound()` is a virtual function in the base class `Animal`.
- Even though the pointer is of type `Animal`, it calls the `Dog`'s overridden `sound()` method because of the **virtual** keyword.

### **Key Points**:
- **Virtual functions** enable dynamic polymorphism.
- When a base class pointer or reference points to a derived class object, the **overridden method** in the derived class is called.