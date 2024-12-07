In C++, **access modifiers** control the visibility and accessibility of members (variables and functions) in a class. They determine whether other classes or code outside the class can access or modify these members. There are three main access modifiers: **public**, **private**, and **protected**.

### 1. **Public**
- Members declared as `public` are accessible from anywhere in the program.
- This means both inside the class and outside (in other classes or functions), the members can be accessed directly.

```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string model;
    void showModel() {
        cout << "Car model: " << model << endl;
    }
};

int main() {
    Car car;
    car.model = "Tesla";  // Directly accessing public member
    car.showModel();      // Output: Car model: Tesla
    return 0;
}
```

### 2. **Private**
- Members declared as `private` are only accessible from within the same class.
- They cannot be accessed or modified from outside the class, even by derived classes.

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;
    
public:
    void setModel(string m) {
        model = m;
    }

    void showModel() {
        cout << "Car model: " << model << endl;
    }
};

int main() {
    Car car;
    // car.model = "Tesla";  // Error: 'model' is private within this context
    car.setModel("Tesla");   // Use public method to modify private member
    car.showModel();         // Output: Car model: Tesla
    return 0;
}
```

In this example, the `model` variable is private, so it can only be modified or accessed through the public setter `setModel()` and the public method `showModel()`.

### 3. **Protected**
- Members declared as `protected` are accessible within the same class and by derived classes (inheritance), but not from outside of these classes.
- `protected` members are useful when you want derived classes to have access to the base class members, but not other parts of the program.

```cpp
#include <iostream>
using namespace std;

class Vehicle {
protected:
    int speed;
    
public:
    void setSpeed(int s) {
        speed = s;
    }
};

class Car : public Vehicle {
public:
    void showSpeed() {
        cout << "Car speed: " << speed << " km/h" << endl;  // Can access protected member
    }
};

int main() {
    Car car;
    car.setSpeed(120);   // Setting speed using public function
    car.showSpeed();     // Output: Car speed: 120 km/h
    // car.speed = 150;  // Error: 'speed' is protected within this context
    return 0;
}
```

In this example, the `speed` member is `protected`, so it's accessible in the derived `Car` class but not directly in `main()`.

### Summary of Access Modifiers:
1. **Public**:
   - Accessible from anywhere in the program (both within the class and outside).
2. **Private**:
   - Accessible only from within the class where they are declared.
   - Not accessible by derived classes or external code.
3. **Protected**:
   - Accessible from within the class and by derived classes.
   - Not accessible from outside the class or non-derived classes.

#### Access Control in Inheritance:

In C++, the access level of inherited members can be changed depending on how the class is inherited:

- **Public Inheritance**:
  - Public members of the base class remain public in the derived class.
  - Protected members of the base class remain protected in the derived class.
  - Private members of the base class are not directly accessible in the derived class.

- **Protected Inheritance**:
  - Public and protected members of the base class become protected in the derived class.

- **Private Inheritance**:
  - Public and protected members of the base class become private in the derived class. 

Here's an example demonstrating access control during inheritance:

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    int publicVar;
protected:
    int protectedVar;
private:
    int privateVar;
};

class DerivedPublic : public Base {
public:
    void show() {
        publicVar = 1;        // Accessible (public in derived)
        protectedVar = 2;     // Accessible (protected in derived)
        // privateVar = 3;    // Error: privateVar is not accessible
    }
};

class DerivedPrivate : private Base {
public:
    void show() {
        publicVar = 1;        // Accessible (private in derived)
        protectedVar = 2;     // Accessible (private in derived)
        // privateVar = 3;    // Error: privateVar is not accessible
    }
};

int main() {
    DerivedPublic objPublic;
    objPublic.publicVar = 10;  // Works (still public in DerivedPublic)
    
    DerivedPrivate objPrivate;
    // objPrivate.publicVar = 10;  // Error: publicVar is now private in DerivedPrivate

    return 0;
}
```

In this example:
- `DerivedPublic` inherits publicly, so `publicVar` remains public and can be accessed in `main()`.
- `DerivedPrivate` inherits privately, so `publicVar` becomes private and is not accessible from outside the class.