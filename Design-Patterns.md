Design patterns in Object-Oriented Programming (OOP) are general, reusable solutions to common problems in software programming. It is a software infrastructure made up of a small number of classes that is used to solve a technical problem. 

![1679742454813](https://github.com/user-attachments/assets/f5ae3e95-fc69-4673-b7e7-9c507e9b5016)


3 Examples:

1.**Creational Design Patterns**

Creational patterns deal with object creation mechanisms. They abstract the instantiation process to make a system independent of how objects are created, composed, and represented.

Example:
**Singleton Pattern**
The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance.

**Example (C++ Singleton):**

```
#include <iostream>
using namespace std;

class Singleton {
private:
    // Private constructor
    Singleton() {}

    // Static pointer to the single instance
    static Singleton* instance;

public:
    // Public method to access the single instance
    static Singleton* getInstance() {
        if (!instance) {
            instance = new Singleton();
        }
        return instance;
    }

    void showMessage() {
        cout << "Singleton instance!" << endl;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();

    s1->showMessage();  // Output: Singleton instance!

    // Both pointers refer to the same instance
    cout << (s1 == s2) << endl;  // Output: 1 (true)

    return 0;
}
```

2. **Structural Design Patterns**
Structural patterns focus on class and object composition. They define ways to compose objects to form larger structures while keeping these structures flexible and efficient.

Example

**Adapter Pattern**
The Adapter pattern allows incompatible interfaces to work together by acting as a bridge between two interfaces that otherwise wouldn't be able to communicate.

Code Example:


```
#include <iostream>
using namespace std;

// Target interface (what the client expects)
class Target {
public:
    virtual void request() {
        cout << "Target request called" << endl;
    }
};

// Adaptee (has an incompatible interface)
class Adaptee {
public:
    void specificRequest() {
        cout << "Adaptee specific request" << endl;
    }
};

// Adapter class (adapts Adaptee to Target)
class Adapter : public Target {
private:
    Adaptee* adaptee;

public:
    Adapter(Adaptee* a) : adaptee(a) {}

    void request() override {
        // Translate request to the Adaptee's specificRequest
        adaptee->specificRequest();
    }
};

int main() {
    Adaptee* adaptee = new Adaptee();
    Target* target = new Adapter(adaptee);
    
    target->request();  // Output: Adaptee specific request

    delete adaptee;
    delete target;
    return 0;
}

```

Explanation:

The Adapter class translates the interface of Adaptee (which has a different method name) to what Target expects.
This allows Adaptee to be used where Target is required without modifying existing code.


3. **Observer Pattern**
The Observer pattern defines a one-to-many relationship, where changes in one object (the **subject**) trigger updates in other dependent objects (the **observers**).

**Example (C++ Observer):**


```
#include <iostream>
#include <vector>
using namespace std;

// Forward declaration
class Observer;

// Subject class
class Subject {
private:
    vector<Observer*> observers;
    int state;

public:
    void attach(Observer* observer);
    void notify();
    void setState(int newState) {
        state = newState;
        notify();
    }
    int getState() const {
        return state;
    }
};

// Observer class
class Observer {
public:
    virtual void update() = 0;
};

// Concrete Observer
class ConcreteObserver : public Observer {
private:
    Subject& subject;

public:
    ConcreteObserver(Subject& subj) : subject(subj) {
        subject.attach(this);
    }
    void update() override {
        cout << "Observer updated with state: " << subject.getState() << endl;
    }
};

// Subject methods
void Subject::attach(Observer* observer) {
    observers.push_back(observer);
}

void Subject::notify() {
    for (Observer* obs : observers) {
        obs->update();
    }
}

int main() {
    Subject subject;
    ConcreteObserver observer1(subject);
    ConcreteObserver observer2(subject);

    subject.setState(10);  // Output: Observer updated with state: 10 (for both observers)
    subject.setState(20);  // Output: Observer updated with state: 20 (for both observers)

    return 0;
}
```

- **Singleton**: Ensures a class has only one instance.
- **Factory**: Defines an interface for creating objects, allowing subclasses to decide which class to instantiate.
- **Observer**: Establishes a dependency between objects where one object changes and notifies all its dependents.