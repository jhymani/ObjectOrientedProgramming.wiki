
### **Collections**:
A collection is a container that holds multiple items, typically of the same type, in a single object. Collections allow you to group related data together and perform operations on the entire group, such as adding, removing, or iterating through the items. Examples of collections in C++ include arrays, vectors, lists, sets, and maps.

### **Iterators**:
An iterator is an object that points to elements in a collection, allowing you to step through the items one by one. Iterators provide a standardized way to traverse collections (like arrays or STL containers) without needing to know the internal structure of the collection. They function like pointers, but offer more flexibility for working with different container types.


![iterators](https://github.com/user-attachments/assets/7f923e88-fa63-4f12-a758-1da1650f3fed)

---

### Example of a Different Collection and Iterator:
a **`set`** (a collection of unique values) and iterate over it using an iterator:

```
#include <iostream>
#include <set>
using namespace std;

int main() {
    // Collection: set of integers (stores unique elements)
    set<int> numbers = {10, 20, 30, 40, 50};

    // Iterator to traverse the set
    set<int>::iterator it;

    // Using iterator to access elements in the set
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " ";  // Dereferencing the iterator to get the value
    }
    // Output: 10 20 30 40 50

    return 0;
}
```
