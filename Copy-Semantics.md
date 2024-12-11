**Copy semantics** in C++ defines how objects are copied. By default, when you assign one object to another, or pass it to a function by value, the compiler uses a **copy constructor** and **copy assignment operator** to create a new copy of the object. However, copying can be inefficient for large objects. C++ allows you to define custom copy constructors and assignment operators to optimize copying behavior.

1. **Copy Constructor**: A special constructor used to create a new object as a copy of an existing object.
2. **Copy Assignment Operator**: A special operator used to assign one object to another.
3. **Deep Copy vs. Shallow Copy**: A deep copy copies all dynamically allocated resources, while a shallow copy copies only the values, which can lead to issues like double-free errors.


Copy Constructor: Creates a new object by copying data from an existing object. It’s used when passing objects by value or returning objects by value.

```
class MyClass {
private:
    int* data;
public:
    MyClass(int value) : data(new int(value)) {}
    MyClass(const MyClass& other) : data(new int(*other.data)) {}  // Copy Constructor
    ~MyClass() { delete data; }
};
```
---

Copy Assignment Operator: Used when assigning one object to another. It’s typically used after an object has already been created.

```
class MyClass {
private:
    int* data;
public:
    MyClass(int value) : data(new int(value)) {}
    MyClass& operator=(const MyClass& other) { 
        if (this != &other) {  // Check for self-assignment
            delete data;
            data = new int(*other.data);
        }
        return *this;
    }
    ~MyClass() { delete data; }
};
```
---


- **Shallow Copy**: Copies only the pointer/reference, leading to shared memory.
  
```
MyClass(const MyClass& other) : data(other.data) {}  // Shallow Copy
```

- **Deep Copy**: Allocates new memory and copies data, ensuring independent objects.

```
MyClass(const MyClass& other) : data(new int(*other.data)) {}  // Deep Copy
```
![1_IZo3a9aR9ElV1WyQtFxJsQ](https://github.com/user-attachments/assets/9fe116f2-f02a-4994-ae92-95d82929379c)

---

### **Summary**:
- **Copy Constructor**: Creates a copy of an object.
- **Copy Assignment**: Assigns one object’s value to another.
- **Shallow Copy**: Copies only the pointer (shared memory).
- **Deep Copy**: Copies the data, ensuring independent memory.