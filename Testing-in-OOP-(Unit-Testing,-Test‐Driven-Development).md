- **Unit Testing**: Verifying individual units (methods or functions) to ensure they work as expected.
  - **Example**: Testing a method `add()` in a `Calculator` class.

```
class Calculator {
public:
    int add(int a, int b) { return a + b; }
};

void testAdd() {
    Calculator calc;
    if (calc.add(2, 3) == 5) {
        cout << "Test Passed!" << endl;
    }
}

int main() {
    testAdd();
    return 0;
}
```

- **Test-Driven Development (TDD)**: Writing tests before code to ensure functionality is correct from the start.
  - **Example**: Writing a test for a `Rectangle` class before implementing the `area()` method.

![images (1)](https://github.com/user-attachments/assets/f4b76c93-3a8e-4a7c-9def-60ba75ba6185)


```
class Rectangle {
public:
    int area(int width, int height) { return width * height; }
};

void testArea() {
    Rectangle rect;
    if (rect.area(5, 4) == 20) {
        cout << "Test Passed!" << endl;
    }
}

int main() {
    testArea();
    return 0;
}
```

**Key Benefit**: Both practices help ensure reliable, bug-free, and maintainable code.