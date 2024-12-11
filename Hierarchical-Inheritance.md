Hierarchical inheritance happens when multiple derived classes inherit from a single base class. This form of inheritance is common when several classes share a common feature (e.g., a base class) but also have unique behaviors of their own. Each subclass will inherit the properties and methods of the base class while implementing additional functionality.

![hierarchical-inheritance-in-cpp2](https://github.com/user-attachments/assets/bffec7e4-a17f-4b9c-8b1b-fc2d5e5860f7)

- The base class defines common functionality shared across multiple derived classes.
- Derived classes extend or modify the base class's behavior independently.
- Useful for scenarios where several different objects have a shared common behavior but are still distinct.

**Example**:
```
#include <iostream>
using namespace std;

class Shape {
public:
    void draw() { cout << "Drawing a shape." << endl; }
};

class Circle : public Shape {
public:
    void drawCircle() { cout << "Drawing a circle." << endl; }
};

class Square : public Shape {
public:
    void drawSquare() { cout << "Drawing a square." << endl; }
};

int main() {
    Circle myCircle;
    Square mySquare;

    myCircle.draw();        // Inherited from Shape
    myCircle.drawCircle();  // Circle-specific behavior

    mySquare.draw();        // Inherited from Shape
    mySquare.drawSquare();  // Square-specific behavior

    return 0;
}
```

- `Circle` and `Square` both inherit from `Shape`, so they share the common `draw()` method defined in `Shape`.
- Each derived class (`Circle`, `Square`) adds its own unique behavior, such as `drawCircle()` and `drawSquare()`.
- This allows for creating different types of shapes that share common behavior but can also have specific characteristics.