A **method** is a function that is defined inside a class and operates on the objects of that class. Methods can manipulate the object's data (attributes) and define the behavior of the class.

![9679ceaf-0c2a-4209-8ed5-4b107ab1c634_class](https://github.com/user-attachments/assets/26e55962-14d8-4d7d-b349-767e01dc31e9)

1. **Instance Methods**: These work with specific instances of a class and can access the instance’s attributes.
2. **Static Methods**: These belong to the class itself, not any specific object, and can be called without creating an instance.
3. **Virtual Methods**: Used in inheritance to allow a derived class to override a method of the base class.

### Example:
```
#include <iostream>
using namespace std;

class Car {
private:
    int fuel;           // Attribute: current fuel level
    int maxSpeed;       // Attribute: maximum speed of the car
    int speed;          // Attribute: current speed of the car
    int mileage;        // Attribute: car mileage (total distance driven)

public:
    int wheels;         // Data member: number of wheels
    int bumper;         // Data member: number of bumpers
    int exhaust;        // Data member: number of exhausts

    // Constructor to initialize attributes and data members
    Car(int f, int maxSpd, int w, int b, int e) : fuel(f), maxSpeed(maxSpd), speed(0), mileage(0), wheels(w), bumper(b), exhaust(e) {}

    // Method to set the car's speed
    void setSpeed(int spd) {
        if (spd <= maxSpeed) {
            speed = spd;
        } else {
            cout << "Speed exceeds max speed of " << maxSpeed << " km/h!" << endl;
        }
    }

    // Method to get the current speed of the car
    int getSpeed() const {
        return speed;
    }

    // Method to refuel the car
    void refuel(int fuelAmount) {
        fuel += fuelAmount;
        cout << "Refueled! Current fuel: " << fuel << " liters." << endl;
    }

    // Method to get the current fuel level
    int getFuel() const {
        return fuel;
    }

    // Method to simulate driving the car and reduce fuel
    void drive(int distance) {
        if (fuel > 0) {
            mileage += distance;
            fuel -= distance / 10;  // Assume 10 km per liter of fuel
            if (fuel < 0) fuel = 0;
            cout << "Driven " << distance << " km. Fuel remaining: " << fuel << " liters." << endl;
        } else {
            cout << "Not enough fuel to drive!" << endl;
        }
    }

    // Method to check the car's mileage
    int getMileage() const {
        return mileage;
    }

    // Method representing the engine status
    void engine() const {
        if (fuel > 0) {
            cout << "Engine is running." << endl;
        } else {
            cout << "Engine is off due to no fuel." << endl;
        }
    }
};

int main() {
    // Creating a car object
    Car myCar(50, 180, 4, 2, 1);  // Initial fuel 50 liters, maxSpeed 180 km/h, 4 wheels, 2 bumpers, 1 exhaust

    // Using member functions
    myCar.setSpeed(120);
    cout << "Current Speed: " << myCar.getSpeed() << " km/h" << endl;

    myCar.refuel(20);  // Refuel the car
    myCar.engine();    // Check engine status

    myCar.drive(100);  // Drive the car for 100 km
    cout << "Mileage: " << myCar.getMileage() << " km" << endl;

    return 0;
}
```

![C++_OOPs_Example2](https://github.com/user-attachments/assets/a88b5ca1-b322-4001-a60e-82c34451d299)

### Summary:
- **Methods** define the behavior of a class.
- Instance methods operate on an object's data, while static methods belong to the class itself.
- Methods can be customized using inheritance and polymorphism (virtual methods).