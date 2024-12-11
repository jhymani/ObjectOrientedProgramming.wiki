### **Polymorphism**:

Polymorphism allows objects of different classes to be treated as objects of a common superclass. It enables a single function, method, or operator to work in different ways based on the object it is acting upon.

1. **Compile-time Polymorphism (Static)**: Achieved using method overloading or operator overloading.
2. **Run-time Polymorphism (Dynamic)**: Achieved using inheritance and virtual functions, where the method to be invoked is determined at runtime based on the object's type.

![types-of-polymorphism](https://github.com/user-attachments/assets/5e108665-3d19-4570-b07a-58f18f83e87a)

---

**Example of Compile Time Polymorphism in C++:**

```
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded function to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded function to add two doubles
    double add(double a, double b) {
        return a + b;
    }

    // Overloaded function to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;

    cout << "Sum of two integers: " << calc.add(5, 3) << endl;       // Calls add(int, int)
    cout << "Sum of two doubles: " << calc.add(2.5, 3.5) << endl;    // Calls add(double, double)
    cout << "Sum of three integers: " << calc.add(1, 2, 3) << endl;  // Calls add(int, int, int)

    return 0;
}

```

**Example of Run-time Polymorphism in C++:**

```
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    virtual void sound() {  // Virtual function for runtime polymorphism
        cout << "Animal makes a sound" << endl;
    }
};

// Derived class 1
class Dog : public Animal {
public:
    void sound() override {  // Override base class method
        cout << "Dog barks" << endl;
    }
};

// Derived class 2
class Cat : public Animal {
public:
    void sound() override {  // Override base class method
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animal1 = new Dog();  // Dog object, but treated as Animal
    Animal* animal2 = new Cat();  // Cat object, but treated as Animal

    // Run-time polymorphism: calls the appropriate overridden function
    animal1->sound();  // Output: Dog barks
    animal2->sound();  // Output: Cat meows

    // Cleanup
    delete animal1;
    delete animal2;

    return 0;
}
```

