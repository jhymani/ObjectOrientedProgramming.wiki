**Multithreading** allows a program to execute multiple tasks concurrently, improving performance. In C++, this is achieved using the **`<thread>`** library.

**Example**:

```
#include <iostream>
#include <thread>

class MyClass {
public:
    void printMessage1() { std::cout << "Hello from Thread 1!" << std::endl; }
    void printMessage2() { std::cout << "Hello from Thread 2!" << std::endl; }
};

int main() {
    MyClass obj;
    std::thread t1(&MyClass::printMessage1, &obj);
    std::thread t2(&MyClass::printMessage2, &obj);

    t1.join();  // Wait for thread t1 to finish
    t2.join();  // Wait for thread t2 to finish

    return 0;
}
```

**Explanation**:
- Two threads `t1` and `t2` run `printMessage1` and `printMessage2` concurrently.
- The `join()` method ensures the main thread waits for both threads to finish.

---

### **Mutex for Synchronization**:

```
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx;

void printMessage(const std::string& msg) {
    mtx.lock();
    std::cout << msg << std::endl;
    mtx.unlock();
}

int main() {
    std::thread t1(printMessage, "Hello from Thread 1!");
    std::thread t2(printMessage, "Hello from Thread 2!");
    
    t1.join();
    t2.join();

    return 0;
}
```

**Explanation**:
- **Mutex** prevents multiple threads from accessing the same resource at the same time, avoiding data corruption.

---