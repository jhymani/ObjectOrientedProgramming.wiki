Design patterns in Object-Oriented Programming (OOP) are general, reusable solutions to common problems in software programming. It is a software infrastructure made up of a small number of classes that is used to solve a technical problem. 

![1679742454813](https://github.com/user-attachments/assets/f5ae3e95-fc69-4673-b7e7-9c507e9b5016)


1. **Creational Design Patterns**: deal with object creation mechanisms. They abstract the instantiation process to make a system independent of how objects are created, composed, and represented.

Example:

**Singleton Pattern**
The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance.

Code Example:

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

2. **Structural Design Patterns** : focus on class and object composition. They define ways to compose objects to form larger structures while keeping these structures flexible and efficient.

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


3. **Behavioral Design Patterns**
Behavioral patterns deal with communication between objects and focus on how objects interact and perform tasks together. They abstract communication patterns between objects to increase flexibility.

Example

The Observer pattern defines a one-to-many dependency between objects, so when one object (subject) changes state, all its dependents (observers) are notified and updated automatically.

Code Example:

```
#include <iostream>
#include <vector>
using namespace std;

// Observer interface
class Observer {
public:
    virtual void update(int value) = 0;
};

// Subject class
class Subject {
private:
    vector<Observer*> observers;
    int state;

public:
    void addObserver(Observer* observer) {
        observers.push_back(observer);
    }

    void setState(int value) {
        state = value;
        notifyAllObservers();
    }

    void notifyAllObservers() {
        for (Observer* observer : observers) {
            observer->update(state);
        }
    }
};

// Concrete Observers
class ConcreteObserver1 : public Observer {
public:
    void update(int value) override {
        cout << "ConcreteObserver1: New State is " << value << endl;
    }
};

class ConcreteObserver2 : public Observer {
public:
    void update(int value) override {
        cout << "ConcreteObserver2: New State is " << value << endl;
    }
};

int main() {
    Subject subject;

    // Create observers
    ConcreteObserver1 observer1;
    ConcreteObserver2 observer2;

    // Register observers with the subject
    subject.addObserver(&observer1);
    subject.addObserver(&observer2);

    // Change subject state and notify observers
    subject.setState(10);
    subject.setState(20);

    return 0;
}

```
