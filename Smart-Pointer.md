### **Smart Pointers in C++**

**Smart pointers** are automatic memory management tools in C++ that help prevent memory leaks. They wrap regular pointers and ensure memory is freed when no longer needed. The main types are:

1. **`std::unique_ptr`**:
   - **Ownership**: Exclusive ownership.
   - **Memory Management**: Automatically deletes when out of scope.
   - **Cannot be copied**.

   ```
   std::unique_ptr<int> ptr(new int(10));
   ```

2. **`std::shared_ptr`**:
   - **Ownership**: Shared ownership.
   - **Memory Management**: Deletes when the last `shared_ptr` is destroyed.
   
![1_wYw8dYdGd0JabdkBrMiwIQ](https://github.com/user-attachments/assets/a27db934-3ab9-40dd-b07d-f5a9f1dea40f)

   ```
   std::shared_ptr<int> ptr1 = std::make_shared<int>(10);
   std::shared_ptr<int> ptr2 = ptr1;  // Both share ownership
   ```

3. **`std::weak_ptr`**:
   - **Ownership**: No ownership, used to prevent circular references.
   
   ```
   std::weak_ptr<int> weakPtr = ptr1;
   ```

 **Example**:
```
#include <iostream>
#include <memory>

void example() {
    std::unique_ptr<int> uniquePtr = std::make_unique<int>(42);
    std::shared_ptr<int> sharedPtr1 = std::make_shared<int>(100);
    std::shared_ptr<int> sharedPtr2 = sharedPtr1;

    std::cout << *uniquePtr << std::endl;  // 42
    std::cout << *sharedPtr1 << std::endl;  // 100
    std::cout << *sharedPtr2 << std::endl;  // 100
}

int main() {
    example();
    return 0;
}
```

#### **Advantages**:
- **Automatic memory cleanup** reduces memory leaks.
- **Exception safety**: Guarantees cleanup during exceptions.
- **Simpler code** than manual `new`/`delete`.

#### **Disadvantages**:
- **Performance overhead**, especially with `shared_ptr`.
- **Cyclic references** can prevent cleanup, fixed with `weak_ptr`.