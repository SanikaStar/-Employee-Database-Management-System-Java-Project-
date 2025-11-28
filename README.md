**Features**
✔ Add new employees
Employee ID
Name
Department
Salary
Age

**✔ View all employees**
Displays complete employee list.

**✔ Search employee by:**
ID
Name

**✔ Update employee details**
Allows editing name, salary, age, etc.

**✔ Delete employee**
Removes an employee from the list/array.

**✔ Count employees**
Shows total employees stored.

**✔ Display employees based on conditions**
Salary greater than X
Age above/below X

Department filter
**Technologies Used**
| Component | Technology                             |
| --------- | -------------------------------------- |
| Language  | Java                                   |
| Concepts  | OOPs, Arrays, ArrayList, Encapsulation |
| Tools     | Eclipse / IntelliJ / VS Code           |


**📁 Project Structure**
EmployeeManagementSystem/
│
├── Employee.java          // POJO class (id, name, age, salary, department)
├── EmployeeDB.java        // Logic for storing & managing employees
├── EmployeeDBDriver.java  // Main class & UI menu
└── README.md


**📘 Class Overview******
**1️⃣ Employee.java**
Contains employee fields and getters/setters.

**2️⃣ EmployeeDB.java**

Handles:
Insert employee
Delete employee
Search
Update
Display all

**Internally uses:**

Employee[] or ArrayList<Employee>

**3️⃣ EmployeeDBDriver.java**

Contains main()
Shows menu and interacts with user.
**▶️ How to Run**
javac Employee.java EmployeeDB.java EmployeeDBDriver.java
java EmployeeDBDriver

**Using IDE**
Create Java project
Add all three Java files
Right Click → Run As → Java Application

 **Sample Output**
1. Add Employee
2. Display All
3. Search Employee
4. Update Employee
5. Delete Employee
6. Exit

Enter your choice: 1
Enter ID: 101
Enter Name: Sanika
Enter Department: IT
Enter Salary: 50000
Employee Added Successfully!
