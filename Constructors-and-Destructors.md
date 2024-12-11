#### **Constructors**:
A **constructor** is a special member function automatically called when an object is created. It initializes the object.

- **Types**:
  - **Default Constructor**: No parameters. Initializes with default values.
  - **Parameterized Constructor**: Takes arguments to initialize with specific values.
  - **Copy Constructor**: Creates a new object as a copy of an existing one.

**Example**:

```
class Car {
public:
    string brand;
    int year;

    // Parameterized constructor
    Car(string b, int y) : brand(b), year(y) {}

    void display() { cout << brand << " " << year << endl; }
};

int main() {
    Car car1("Tesla", 2023);  // Calls parameterized constructor
    car1.display();
    return 0;
}
```

#### **Destructors**:
A **destructor** is a special member function automatically called when an object is destroyed. It cleans up resources like memory or files.

- **Key Points**: 
  - No parameters, no return type.
  - Called automatically when an object goes out of scope or is deleted.

**Example**:

```
class Car {
public:
    string brand;
    int year;

    Car(string b, int y) : brand(b), year(y) {}
    
    // Destructor
    ~Car() { cout << brand << " is destroyed!" << endl; }
};

int main() {
    Car car1("Tesla", 2023);
    return 0;  // Destructor is called here
}
```

#### **Copy Constructor**:
Used when an object is copied, it creates a new object as a copy of another.

**Example**:

```
class Car {
public:
    string brand;
    int year;

    Car(string b, int y) : brand(b), year(y) {}

    // Copy constructor
    Car(const Car &other) : brand(other.brand), year(other.year) {}
};

int main() {
    Car car1("Tesla", 2023);
    Car car2 = car1;  // Calls copy constructor
    return 0;
}
```
![download](https://github.com/user-attachments/assets/b261b370-b74f-408f-8c58-ea06c35b5d06)

### **Summary**:
- **Constructor**: Initializes objects, can be default, parameterized, or copied.
- **Destructor**: Cleans up when the object is destroyed.
- **Copy Constructor**: Copies an object’s state to a new object.