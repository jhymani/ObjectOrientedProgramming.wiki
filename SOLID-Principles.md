The **SOLID** principles are a set of five design principles intended to make object-oriented software more understandable, flexible, and maintainable. They were introduced by **Robert C. Martin** (Uncle Bob) and are widely used in software engineering to guide object-oriented design.

![1_OzwARbvHUg1RlZ7LYyLCrg](https://github.com/user-attachments/assets/7441d0c7-063c-4110-85e0-bd63b9247652)

---

### **1. Single Responsibility Principle (SRP)**

- **Definition**: A class should have only one reason to change, meaning it should have only one job or responsibility.
- **Benefit**: This makes the class easier to maintain and understand, as all changes related to a single responsibility are confined to one place.

**Example**:
```
class Employee {
public:
    void calculateSalary() {
        // Logic for calculating salary
    }
    void saveToDatabase() {
        // Logic for saving employee to database
    }
};

// After SRP: Separate concerns into different classes
class SalaryCalculator {
public:
    void calculateSalary(Employee& emp) {
        // Logic for calculating salary
    }
};

class EmployeeDatabase {
public:
    void saveToDatabase(Employee& emp) {
        // Logic for saving employee to database
    }
};
```

### **2. Open/Closed Principle (OCP)**

- **Definition**: Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means that you should be able to add new functionality without modifying existing code.
- **Benefit**: This allows the system to grow and adapt to new requirements without risking breaking existing functionality.

**Example**:
```
// Before OCP: Modifying existing class to add new behavior
class Shape {
public:
    virtual void draw() {
        // Drawing logic
    }
};

class Circle : public Shape {
public:
    void draw() override {
        // Draw circle
    }
};

class Square : public Shape {
public:
    void draw() override {
        // Draw square
    }
};

// After OCP: Extend without modifying existing code
class Shape {
public:
    virtual void draw() = 0;
};

class Circle : public Shape {
public:
    void draw() override {
        // Draw circle
    }
};

class Square : public Shape {
public:
    void draw() override {
        // Draw square
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        // Draw rectangle
    }
};
```

---

### **3. Liskov Substitution Principle (LSP)**

- **Definition**: Objects of a superclass should be replaceable with objects of its subclasses without affecting the functionality of the program.
- **Benefit**: Ensures that subclasses can stand in for their base classes without altering the desirable properties of the program (e.g., correctness).

**Example**:
```
class Bird {
public:
    virtual void fly() = 0;
};

class Sparrow : public Bird {
public:
    void fly() override {
        // Flying logic for sparrow
    }
};

class Ostrich : public Bird {
public:
    void fly() override {
        // Ostrich can't fly, so we don't violate LSP if we don't implement flying.
    }
};
```

To follow LSP, if `Ostrich` cannot fly, it might make sense to make `fly()` behavior conditional or to separate the flying behavior into another interface (for animals that can fly).

---

### **4. Interface Segregation Principle (ISP)**

- **Definition**: A client should not be forced to depend on interfaces it does not use. It's better to have several small, specific interfaces than a large, general-purpose one.
- **Benefit**: This prevents "fat" interfaces and reduces the number of methods that a class or client must implement or use.

**Example**:
```
// Before ISP: Large interface
class Worker {
public:
    virtual void work() = 0;
    virtual void eat() = 0;
};

class Robot : public Worker {
public:
    void work() override {
        // Robot working logic
    }
    void eat() override {
        // Robots don't eat, but still must implement this.
    }
};

// After ISP: Split into separate interfaces
class Workable {
public:
    virtual void work() = 0;
};

class Eatable {
public:
    virtual void eat() = 0;
};

class Robot : public Workable {
public:
    void work() override {
        // Robot working logic
    }
};
```

---

### **5. Dependency Inversion Principle (DIP)**

- **Definition**: High-level modules should not depend on low-level modules. Both should depend on abstractions. Furthermore, abstractions should not depend on details. Details should depend on abstractions.
- **Benefit**: This makes the system more flexible and easier to refactor, as changes to low-level modules don’t require changes to high-level modules.

**Example**:
```
// Before DIP: High-level module directly depends on low-level module
class LightBulb {
public:
    void turnOn() {
        // Turn the light on
    }
    void turnOff() {
        // Turn the light off
    }
};

class Switch {
private:
    LightBulb bulb;  // Direct dependency on a specific bulb

public:
    void operate() {
        // Turn the light on or off
    }
};

// After DIP: Dependency on abstraction
class Switchable {
public:
    virtual void turnOn() = 0;
    virtual void turnOff() = 0;
};

class LightBulb : public Switchable {
public:
    void turnOn() override {
        // Turn the light on
    }
    void turnOff() override {
        // Turn the light off
    }
};

class Switch {
private:
    Switchable* device;  // Depend on abstraction instead of concrete class

public:
    Switch(Switchable* dev) : device(dev) {}
    void operate() {
        // Use the device's methods
        device->turnOn();
    }
};
```

---

### **Summary of SOLID Principles**:

1. **Single Responsibility Principle (SRP)**: A class should have one job.
2. **Open/Closed Principle (OCP)**: A class should be open for extension, but closed for modification.
3. **Liskov Substitution Principle (LSP)**: Subtypes must be substitutable for their base types.
4. **Interface Segregation Principle (ISP)**: Clients should not be forced to implement interfaces they don't use.
5. **Dependency Inversion Principle (DIP)**: High-level modules should depend on abstractions, not on concrete details.