**Composition** is a design principle where one class contains objects of another class as its member. It represents a "has-a" relationship between objects. Composition is a strong form of association, where the contained objects (parts) cannot exist independently of the container object (whole).


1. **"Has-a" Relationship**: Composition describes that an object contains or is composed of other objects. For example, a library has books, a house has rooms.
2. **Strong Ownership**: The lifetime of the contained objects depends on the lifetime of the container object. When the containing object is destroyed, its components are also destroyed.
3. **Encapsulation**: The contained objects are typically hidden (private) inside the container class and are only accessed through methods of the container.

![49714479-f2daa500-fc87-11e8-8a32-4e372ef36295](https://github.com/user-attachments/assets/6a1e1343-d2ae-4e9e-ad84-85f35127b5e8)


Example:

```
#include <iostream>
#include <vector>
using namespace std;

// Class representing a Book
class Book {
public:
    string title;
    Book(string t) : title(t) {}
    void showTitle() const {
        cout << "Book: " << title << endl;
    }
};

// Class representing a Library (composition of books)
class Library {
private:
    vector<Book> books;  // Composition: Library contains a collection of Books

public:
    void addBook(const Book& book) {
        books.push_back(book);  // Add a book to the library
    }

    void showBooks() const {
        for (const auto& book : books) {
            book.showTitle();
        }
    }
};

int main() {
    // Create a library
    Library myLibrary;

    // Add books to the library
    myLibrary.addBook(Book("The Great Gatsby"));
    myLibrary.addBook(Book("1984"));
    myLibrary.addBook(Book("Moby Dick"));

    // Show the books in the library
    myLibrary.showBooks();

    return 0;
}
```

### Breakdown:
- **Composition**: The `Library` class *has* `Book` objects. Books are created and managed by the `Library`. The `Library` contains and controls the collection of `Book` objects.
- **Ownership**: If the `Library` object is destroyed, the `Book` objects are destroyed with it, showing strong ownership.