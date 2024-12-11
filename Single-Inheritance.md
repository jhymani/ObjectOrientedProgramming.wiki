A **single derived class** inherits from **one base class**. Simplest form of inheritance where one class extends another.

![Single](https://github.com/user-attachments/assets/e4595245-836d-4b9b-bf9f-398f145cd53e)


   **Example:**
   ```
   class Vehicle {
   public:
       void start() { cout << "Vehicle started" << endl; }
   };

   class Car : public Vehicle {
   public:
       void drive() { cout << "Car is driving" << endl; }
   };
   ```
   - In this example, `Car` inherits from `Vehicle`.