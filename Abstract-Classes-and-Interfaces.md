Abstract classes and interfaces allow you to define the blueprint for other classes. They provide a way to implement polymorphism, where derived classes implement the functions defined by the abstract class or interface.

![1690398618551](https://github.com/user-attachments/assets/b214596e-d57a-4a5e-a8c1-3262796488d4)

1. **Abstract Classes**
An abstract class in C++ is a class that contains at least one pure virtual function. You cannot instantiate abstract classes directly, and they are meant to be inherited by other classes.

Key Features:
- Contains one or more pure virtual functions.
- Derived classes must implement the pure virtual functions to be instantiated.

#### Example of an Abstract Class:

```
#include <iostream>
using namespace std;

// Abstract base class
class Animal {
public:
    // Pure virtual function (makes the class abstract)
    virtual void makeSound() const = 0;

    // Regular method
    void sleep() const {
        cout << "The animal is sleeping." << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    // Implement the pure virtual function
    void makeSound() const override {
        cout << "Woof! Woof!" << endl;
    }
};

// Derived class
class Cat : public Animal {
public:
    // Implement the pure virtual function
    void makeSound() const override {
        cout << "Meow! Meow!" << endl;
    }
};

int main() {
    Animal* dog = new Dog();
    Animal* cat = new Cat();

    dog->makeSound();  // Output: Woof! Woof!
    cat->makeSound();  // Output: Meow! Meow!

    dog->sleep();      // Output: The animal is sleeping.
    cat->sleep();      // Output: The animal is sleeping.

    delete dog;
    delete cat;

    return 0;
}
```

In this example, `Animal` is an abstract class because it has a pure virtual function `makeSound()`. Both `Dog` and `Cat` are derived classes that provide their own implementation of `makeSound()'.

2. **Interfaces**
In C++, there is no distinct keyword for "interface" like in some other languages (e.g., Java), but you can simulate interfaces using abstract classes. An interface is essentially an abstract class where:
- All functions are pure virtual.
- No member variables or regular methods exist.

#### Key Features:
- All methods are pure virtual.
- Derived classes must implement all methods of the interface.

#### Example of an Interface in C++:

```
#include <iostream>
using namespace std;

// Interface (Abstract class with only pure virtual functions)
class IShape {
public:
    virtual void draw() const = 0;    // Pure virtual function
    virtual double area() const = 0;  // Pure virtual function
};

// Derived class implementing the interface
class Circle : public IShape {
private:
    double radius;

public:
    Circle(double r) : radius(r) {}

    void draw() const override {
        cout << "Drawing a circle" << endl;
    }

    double area() const override {
        return 3.1415 * radius * radius;
    }
};

// Derived class implementing the interface
class Rectangle : public IShape {
private:
    double width, height;

public:
    Rectangle(double w, double h) : width(w), height(h) {}

    void draw() const override {
        cout << "Drawing a rectangle" << endl;
    }

    double area() const override {
        return width * height;
    }
};

int main() {
    IShape* circle = new Circle(5.0);
    IShape* rectangle = new Rectangle(4.0, 6.0);

    circle->draw();           // Output: Drawing a circle
    cout << "Area: " << circle->area() << endl;  // Output: Area: 78.5375

    rectangle->draw();        // Output: Drawing a rectangle
    cout << "Area: " << rectangle->area() << endl;  // Output: Area: 24

    delete circle;
    delete rectangle;

    return 0;
}

```

In this example, `IShape` acts as an interface with two pure virtual functions: `draw()` and `area()`. Both `Circle` and `Rectangle` classes must implement these functions.

### Differences Between Abstract Classes and Interfaces:
1. **Abstract Classes**:
   - Can have both regular and pure virtual functions.
   - Can have member variables.
   - Supports partial implementation (some functions can be defined in the abstract class).

2. **Interfaces**:
   - All functions are pure virtual (abstract).
   - No member variables.
   - Derived classes must provide full implementation of all methods.


![1630821952261](https://github.com/user-attachments/assets/3fc2a4a3-ce15-4e64-a668-20475305a3f7)
