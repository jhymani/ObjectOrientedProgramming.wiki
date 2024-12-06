Definition

Abstraction - Abstraction is a fundamental concept in object-oriented programming (OOP) that involves hiding the internal details of an application from the outside world. It's a way to simplify interactions with objects by only showing the necessary features, which can make programming more efficient and intuitive.

![abstraction](https://github.com/user-attachments/assets/cdfafd3d-4578-45eb-95f9-536a5ef3cc7d)

e.g
```#include <iostream>
using namespace std;

// Abstract class
class Shape {
public:
    virtual void draw() const = 0;  // Pure virtual function
};

// Derived class
class Circle : public Shape {
public:
    void draw() const override {
        cout << "Drawing a circle" << endl;
    }
};

// Derived class
class Rectangle : public Shape {
public:
    void draw() const override {
        cout << "Drawing a rectangle" << endl;
    }
};

int main() {
    Shape* shape1 = new Circle();
    Shape* shape2 = new Rectangle();

    shape1->draw();  // Output: Drawing a circle
    shape2->draw();  // Output: Drawing a rectangle

    delete shape1;
    delete shape2;

    return 0;
}
Key Points:
Shape is an abstract class with a pure virtual method draw().
Circle and Rectangle are concrete classes that implement draw().
This demonstrates abstraction by focusing on the high-level draw() behavior.