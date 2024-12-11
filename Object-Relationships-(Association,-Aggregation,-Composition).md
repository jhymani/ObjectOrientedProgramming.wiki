In Object-Oriented Programming (OOP), relationships between objects are important for structuring a system. The three main types of object relationships are **Association**, **Aggregation**, and **Composition**. They define how objects interact and relate to each other.

---
![bfBSY](https://github.com/user-attachments/assets/27ec5ce6-7e6f-4482-803d-67f3cb3046a2)


### **1. Association**:
**Association** is a general relationship between two objects where one object "uses" or "knows" about the other. This can be either one-way or two-way.

- **Example**: A `Student` can be associated with a `Teacher` because a student might have a teacher. However, they are independent objects.

- **Types of Association**:
  - **One-to-One**: One object is related to exactly one other object.
  - **One-to-Many**: One object is related to multiple objects.
  - **Many-to-Many**: Multiple objects are related to multiple objects.

Example:
```
class Teacher;
class Student {
public:
    void assignTeacher(Teacher* t);  // Association (Student knows about Teacher)
};
class Teacher {
public:
    void teachStudent(Student* s);  // Association (Teacher knows about Student)
};
```

---

### **2. Aggregation**:
**Aggregation** is a specialized form of association where one object is a "whole" and another object is a "part". The part can exist independently of the whole, meaning that when the whole object is destroyed, the part may still exist.

- **Example**: A `Department` can aggregate `Teacher` objects. Even if the department is removed, the teachers can exist independently.

Example:
```
class Teacher {
public:
    void teach() { cout << "Teaching" << endl; }
};

class Department {
    vector<Teacher*> teachers;  // Aggregation: Department contains Teachers
public:
    void addTeacher(Teacher* t) { teachers.push_back(t); }
};
```

---

### **3. Composition**:
**Composition** is a stronger form of aggregation. It implies a "whole-part" relationship where the part cannot exist without the whole. If the whole object is destroyed, the part is also destroyed.

- **Example**: A `House` has `Rooms`, and if the house is destroyed, the rooms are also destroyed. The rooms cannot exist independently.

Example:
```
class Room {
public:
    Room() { cout << "Room Created" << endl; }
    ~Room() { cout << "Room Destroyed" << endl; }
};

class House {
    Room room;  // Composition: House contains Room (Room can't exist without House)
public:
    House() { cout << "House Created" << endl; }
    ~House() { cout << "House Destroyed" << endl; }
};

int main() {
    House h;  // Room will be destroyed when House is destroyed
    return 0;
}
```

These relationships help to model real-world interactions between objects and define the structure of a system.