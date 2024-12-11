An **instance variable** is a variable that belongs to a specific instance (object) of a class. Each object of a class has its own copy of instance variables, allowing different objects to store their own state independently.

![VariablesinC-660x330](https://github.com/user-attachments/assets/1eec2780-95f0-4c1b-9d22-29310167864d)


- Instance variables are declared within a class but outside any methods.
- They represent the properties or state of an object.
- Every object created from the class has its own set of instance variables, which may hold different values for each object.

### Example:

```
#include <iostream>
using namespace std;

class Car {
public:
    int speed;     // Instance variable
    int fuel;      // Instance variable

    // Constructor to initialize instance variables
    Car(int spd, int f) : speed(spd), fuel(f) {}

    // Method to display car details
    void display() {
        cout << "Speed: " << speed << " km/h, Fuel: " << fuel << " liters" << endl;
    }
};

int main() {
    // Create two objects of Car class
    Car car1(100, 50);  // car1 instance with speed 100 and fuel 50
    Car car2(120, 40);  // car2 instance with speed 120 and fuel 40

    car1.display();  // Output: Speed: 100 km/h, Fuel: 50 liters
    car2.display();  // Output: Speed: 120 km/h, Fuel: 40 liters

    return 0;
}
```

### Summary:
- **Instance variables** hold the state of an object and are specific to each instance of the class.
- Each object of a class has its own independent copy of instance variables, allowing different objects to store different values.