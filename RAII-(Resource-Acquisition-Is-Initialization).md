**RAII** is a programming idiom in C++ where resources (such as memory, file handles, etc.) are acquired during object initialization and released during object destruction. The idea is to tie resource management to the lifetime of objects, ensuring resources are properly cleaned up when an object goes out of scope.

- **Resource Acquisition**: Resources are acquired during the construction of an object.
- **Initialization**: Initialization of resources happens through the constructor.
- **Release**: The resource is automatically released when the object is destroyed (in the destructor).

This principle is commonly used in C++ to avoid memory leaks and ensure proper cleanup of resources like dynamic memory, file handles, or network connections.

---
**Example**:

```
#include <iostream>
#include <fstream>
using namespace std;

class FileHandler {
private:
    ifstream file;

public:
    // Constructor: Resource acquisition (open file)
    FileHandler(const string& filename) {
        file.open(filename);
        if (!file) {
            throw runtime_error("File could not be opened");
        }
    }

    // Destructor: Resource release (close file)
    ~FileHandler() {
        if (file.is_open()) {
            file.close();
        }
    }

    void readFile() {
        string line;
        while (getline(file, line)) {
            cout << line << endl;
        }
    }
};

int main() {
    try {
        FileHandler fileHandler("example.txt");  // File opened here
        fileHandler.readFile();
        // File will be closed automatically when fileHandler goes out of scope
    } catch (const runtime_error& e) {
        cout << e.what() << endl;
    }

    return 0;
}
```
![1_sMhY9dDDYP0FRisYTkqPcw](https://github.com/user-attachments/assets/422edf48-bb7b-49c2-9d70-f60f47765150)

### **Advantages**:
1. **Automatic Resource Management**: Resources are automatically freed when objects go out of scope, reducing the risk of memory leaks.
2. **Exception Safety**: RAII guarantees proper cleanup even in the case of exceptions.
3. **Simpler Code**: No need for explicit cleanup or `finally` blocks; destruction happens automatically.

### **Disadvantages**:
- **Not Suitable for All Resources**: RAII works best for resources with clear ownership (like memory or file handles), but not always for those requiring shared ownership.
