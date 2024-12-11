Multilevel inheritance occurs when a derived class inherits from another derived class, forming a chain of inheritance across multiple levels. Each class in the chain builds on the functionality of the previous class. This can extend behavior incrementally, but it can also make the class hierarchy more complex.

![multi](https://github.com/user-attachments/assets/982b00e2-573e-460d-a50f-884ca0458516)

- Enables deeper inheritance structures where one class builds upon another.
- Each derived class adds specific functionality while inheriting from its parent classes.
- Can lead to more complex systems, requiring careful design to avoid confusion.

**Example**:

```
#include <iostream>
using namespace std;

class Animal {
public:
    void breathe() { cout << "Animal is breathing." << endl; }
};

class Mammal : public Animal {
public:
    void walk() { cout << "Mammal is walking." << endl; }
};

class Dog : public Mammal {
public:
    void bark() { cout << "Dog is barking." << endl; }
};

int main() {
    Dog myDog;
    myDog.breathe();  // Inherited from Animal
    myDog.walk();     // Inherited from Mammal
    myDog.bark();     // Defined in Dog
    return 0;
}
```

- `Dog` inherits from `Mammal`, which itself inherits from `Animal`.
- `Dog` has access to all the methods of `Mammal` and `Animal`, creating a layered structure of inherited behavior.
- This form of inheritance can be useful in defining general characteristics in a base class (like `Animal`) and making them more specific in derived classes (like `Dog`).