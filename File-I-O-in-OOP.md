### **File I/O in OOP (Object-Oriented Programming)**:
File Input/Output (I/O) allows a program to read from or write to files. In OOP, file operations are often encapsulated in classes to make the code reusable and organized.



### Code Example of File I/O in OOP (C++):

```
#include <iostream>
#include <fstream>
using namespace std;

class FileManager {
public:
    void writeToFile(const string& filename, const string& data) {
        ofstream outFile(filename);  // Create output file stream
        if (outFile.is_open()) {
            outFile << data;         // Write data to file
            outFile.close();         // Close the file
        }
    }

    void readFromFile(const string& filename) {
        ifstream inFile(filename);   // Create input file stream
        string line;
        if (inFile.is_open()) {
            while (getline(inFile, line)) {  // Read file line by line
                cout << line << endl;        // Print each line
            }
            inFile.close();                  // Close the file
        }
    }
};

int main() {
    FileManager fileManager;
    string filename = "example.txt";
    
    // Writing to file
    fileManager.writeToFile(filename, "Hello, OOP File I/O!");

    // Reading from file
    fileManager.readFromFile(filename);

    return 0;
}
```

### Explanation:
- **`writeToFile()`**: Writes data to the specified file.
- **`readFromFile()`**: Reads and displays content from the file.
