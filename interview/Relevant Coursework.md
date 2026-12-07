# DBMS 

**1. DBMS vs File System?**  
DBMS provides security, querying, concurrency and backup, while file systems mainly store data in files.  
_Example:_ Managing student records using PostgreSQL vs storing them in Excel files.

**2. DBMS vs RDBMS?**  
DBMS manages data in different forms, while RDBMS stores data in related tables using keys and SQL.  
_Example:_ MongoDB is a DBMS (NoSQL), while MySQL and PostgreSQL are RDBMS.

**3. Types of Keys?**

- **Super Key:** Uniquely identifies a row. Example: `{Student_ID, Name}`.
- **Candidate Key:** Minimal super key. Example: `Student_ID`.
- **Primary Key:** Selected candidate key. Example: `Student_ID`.
- **Foreign Key:** References another table's key. Example: `Department_ID`.
- **Unique Key:** Prevents duplicate values. Example: `Email`.

**4. Can a table have two primary keys?**  
No, a table can have only one primary key, but it can consist of multiple columns.  
_Example:_ `(Student_ID, Course_ID)` together form a composite primary key in an Enrolment table.

**5. What is Normalisation and Why?**  
Normalisation organises data into multiple tables to reduce redundancy and prevent insertion, deletion and update anomalies.  
_Example:_ Instead of repeating department details for every student, store them in a separate Department table.

**6. Explain 1NF, 2NF, 3NF.**

- **1NF:** Each cell contains a single value. Example: Store phone numbers separately instead of `9876, 8765` in one cell.
- **2NF:** 1NF + no partial dependency. Example: Course_Name should depend on Course_ID, not Student_ID in a composite-key table.
- **3NF:** 2NF + no transitive dependency. Example: Student_ID → Department_ID → Department_Name; store department details separately.

**7. What is BCNF?**  
BCNF is a stricter version of 3NF where every determinant must be a super key.  
_Example:_ If `Teacher → Subject`, Teacher must be a super key in that relation.

**8. When do you Denormalise?**  
Denormalisation combines or duplicates data to improve read performance when joins become expensive.  
_Example:_ Storing customer name directly in an Orders table for faster reporting.

**9. What is ACID?**

- **Atomicity:** All operations happen or none. Example: Money debit and credit both succeed.
- **Consistency:** Database remains valid. Example: Account balance cannot violate defined constraints.
- **Isolation:** Transactions don't interfere. Example: Two users booking the same seat safely.
- **Durability:** Committed data survives crashes. Example: A completed bank transfer remains saved.

**10. What is a Transaction? COMMIT, ROLLBACK, SAVEPOINT?**  
A transaction is a group of SQL operations treated as one unit.  
_Example:_ Transfer ₹500 between accounts: COMMIT saves changes, ROLLBACK cancels them, and SAVEPOINT allows partial rollback.

**11. What are Isolation Levels?**

- **Read Uncommitted:** Can read uncommitted data.
- **Read Committed:** Reads only committed data.
- **Repeatable Read:** Repeated reads of the same row remain consistent.
- **Serializable:** Transactions behave as if executed one by one.  
    _Example:_ PostgreSQL uses Read Committed by default.

**12. Dirty Read, Non-repeatable Read, Phantom Read?**

- **Dirty Read:** Transaction A reads uncommitted data from B. Example: Reading a balance that B later rolls back.
- **Non-repeatable Read:** Same row gives different values. Example: Account balance changes between two reads.
- **Phantom Read:** New rows appear in repeated queries. Example: A second transaction inserts another employee with salary above ₹50,000.

**13. What is a Deadlock?**  
A deadlock occurs when two transactions wait for resources locked by each other.  
_Example:_ T1 locks Account A and waits for B, while T2 locks B and waits for A.

**14. Shared vs Exclusive Locks? Optimistic vs Pessimistic Locking?**

- **Shared Lock:** Multiple transactions can read. Example: Multiple users viewing a record.
- **Exclusive Lock:** Prevents conflicting access. Example: Updating an account balance.
- **Pessimistic:** Locks data before modifying it.
- **Optimistic:** Checks for conflicts before saving, often using a version column.

**15. What is an Index and its Trade-off?**  
An index speeds up searching but requires additional storage and slows down writes.  
_Example:_ An index on `email` makes `SELECT * FROM users WHERE email = 'a@gmail.com'` faster.

**16. Clustered vs Non-clustered Index?**  
A clustered index determines the organisation of table data, while a non-clustered index stores a separate lookup structure.  
_Example:_ A book's pages arranged by roll number vs an index at the back pointing to page numbers.

**17. B-tree Index vs Hash Index?**  
B-tree supports equality, range and sorting queries, while Hash mainly supports equality searches.  
_Example:_ B-tree supports `salary > 50000`; Hash is useful for `id = 101`.

**18. Types of Joins?**

- **INNER JOIN:** Only matching rows. Example: Students with departments.
- **LEFT JOIN:** All left-table rows. Example: All students, even without departments.
- **RIGHT JOIN:** All right-table rows.
- **FULL JOIN:** All rows from both tables.
- **CROSS JOIN:** Every possible combination.
- **SELF JOIN:** Table joined with itself. Example: Employees and their managers.

**19. WHERE vs HAVING?**  
WHERE filters rows before grouping, while HAVING filters groups after aggregation.  
_Example:_ `WHERE salary > 30000` filters employees; `HAVING COUNT(*) > 5` filters departments with more than five employees.

**20. DELETE vs TRUNCATE vs DROP?**

- **DELETE:** Removes selected rows. Example: `DELETE FROM students WHERE id = 5;`
- **TRUNCATE:** Removes all rows. Example: `TRUNCATE TABLE students;`
- **DROP:** Removes the entire table. Example: `DROP TABLE students;`

**21. DDL, DML, DCL, TCL?**

- **DDL:** Defines structure. Example: `CREATE TABLE`.
- **DML:** Manipulates data. Example: `INSERT INTO`.
- **DCL:** Controls permissions. Example: `GRANT SELECT`.
- **TCL:** Controls transactions. Example: `COMMIT`.

**22. View vs Materialized View?**  
A view stores a query, while a materialized view stores its result physically and requires refreshing.  
_Example:_ A view calculates employee salaries whenever queried; a materialized view stores the calculated salary summary.

**23. Stored Procedure vs Function vs Trigger?**

- **Procedure:** Executes stored logic. Example: Procedure to transfer money.
- **Function:** Returns a value. Example: Function to calculate annual salary.
- **Trigger:** Runs automatically on an event. Example: Automatically recording deleted employees in an audit table.

**24. How does SQL Treat NULL?**  
NULL represents missing or unknown data. Use `IS NULL` instead of `= NULL`.  
_Example:_ `SELECT * FROM students WHERE phone IS NULL;`

**25. GROUP BY and Aggregate Functions?**  
GROUP BY groups rows with common values, while aggregate functions calculate results for each group.  
_Example:_ `SELECT department, AVG(salary) FROM employees GROUP BY department;`

**26. Subquery vs Join; What is a Correlated Subquery?**  
A subquery is a query inside another query, while JOIN combines rows from tables. A correlated subquery refers to the outer query.  
_Example:_ Find employees earning more than their department's average salary using a correlated subquery.

**27. UNION vs UNION ALL?**  
UNION combines query results and removes duplicates, whereas UNION ALL keeps duplicates.  
_Example:_ Combining student lists from two colleges using `UNION ALL` retains students appearing in both lists.

**28. ER Model and Cardinality?**  
An ER model represents entities, attributes and relationships. Cardinality defines how entities are related.  
_Example:_ One department has many employees (1:M); one student can enrol in many courses (M:N).

**29. OLTP vs OLAP?**  
OLTP handles daily transactions, while OLAP handles analytical queries and reporting.  
_Example:_ Banking transactions are OLTP; analysing yearly bank transactions is OLAP.

**30. SQL vs NoSQL, CAP, Sharding vs Replication?**

- **SQL:** Stores structured relational data. Example: PostgreSQL.
- **NoSQL:** Supports flexible data models. Example: MongoDB.
- **CAP:** During a network partition, a distributed system chooses between consistency and availability. Example: A distributed database may reject some requests to maintain consistency.
- **Sharding:** Splits data across servers. Example: Users with IDs 1–1000 on Server 1.
- **Replication:** Copies data across servers. Example: Maintaining the same database on primary and replica servers.

# OOPS 

### **1. What is OOP?**

Object-Oriented Programming is a programming approach based on classes and objects that combine data and functions. It improves code reusability, modularity and maintainability.

**Example:** A `Car` class can contain data like `speed` and functions like `start()` and `stop()`.

### **2. What is Encapsulation?**

Encapsulation means wrapping data and the methods that operate on it into a single unit (class) and restricting direct access to data using access specifiers.

**Example:**

```
class Bank {
private:
    int balance = 1000;

public:
    int getBalance() {
        return balance;
    }
};
```

Here, `balance` cannot be accessed directly outside the class.

### **3. What is Abstraction?**

Abstraction means hiding implementation details and showing only essential functionality to the user.

**Example:** When we call `car.start()`, we don't need to know how the engine works internally.

### **4. Abstraction vs Encapsulation?**

- **Abstraction:** Hides implementation complexity and shows only essential features.
    
- **Encapsulation:** Protects data by restricting direct access and keeping it inside a class.
    

**Example:** A car's `start()` function provides abstraction, while making its internal engine data private provides encapsulation.

### **5. What is Inheritance?**

Inheritance allows a child class to acquire the properties and functions of a parent class. It promotes code reusability.

**Example:**

```
class Animal {
public:
    void eat() {
        cout << "Eating";
    }
};

class Dog : public Animal {
};
```

Dog can use the `eat()` function inherited from Animal.

### **6. What is Polymorphism?**

Polymorphism means one interface can have multiple behaviours depending on the object or arguments.

Two types:

- Compile-time polymorphism: Function and operator overloading.
- Runtime polymorphism: Function overriding using virtual functions.

**Example:** A `draw()` function can behave differently for Circle and Rectangle objects.

### **7. Class vs Object?**

- **Class:** A blueprint that defines data members and member functions.
- **Object:** An instance of a class that occupies memory.

**Example:**

```
class Student {
public:
    int age;
};

Student s1;
```

`Student` is the class, and `s1` is its object.

### **8. What are the Types of Constructors in C++?**

A constructor is a special member function that automatically executes when an object is created.

- **Default Constructor:** Takes no arguments.
- **Parameterized Constructor:** Accepts arguments.
- **Copy Constructor:** Creates an object from another object.

**Example:**

```
class Student {
public:
    int age;

    Student() { age = 18; }                  // Default
    Student(int a) { age = a; }              // Parameterized
    Student(const Student &s) { age = s.age; } // Copy
};
```

### **9. What is a Destructor?**

A destructor is a special member function that automatically executes when an object is destroyed. It is used to release resources.

**Example:**

```
class Demo {
public:
    ~Demo() {
        cout << "Object destroyed";
    }
};
```

Its name is the class name preceded by `~`.

### **10. Why do we need a Virtual Destructor in a Base Class?**

A virtual destructor ensures that when a derived object is deleted through a base-class pointer, both the derived and base destructors execute correctly.

**Example:**

```
class Base {
public:
    virtual ~Base() {}
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived destroyed";
    }
};

Base* p = new Derived();
delete p;
```

Without a virtual destructor, deleting through the base pointer causes undefined behaviour.

### **11. Function Overloading vs Function Overriding?**

- **Overloading:** Same function name but different parameter lists, usually within the same class.
- **Overriding:** A derived class provides its own implementation of a base-class virtual function with a matching signature.

**Example:**

```P
// Overloading
void add(int a, int b);
void add(int a, int b, int c);

// Overriding
class Base {
public:
    virtual void show() {}
};

class Derived : public Base {
public:
    void show() override {}
};
```

### **12. Compile-time vs Runtime Polymorphism?**

- **Compile-time:** Function overloading and operator overloading; the compiler decides which function to call.
    
- **Runtime:** Function overriding using virtual functions; the actual object type determines which function executes.
    

**Example:** Calling overloaded `add()` is compile-time polymorphism, while calling virtual `show()` through a base pointer is runtime polymorphism.

### **13. What is a Virtual Function and Vtable?**

A virtual function is a member function declared with `virtual` in a base class, allowing derived classes to override it.

A **vtable (virtual table)** is a compiler implementation mechanism that stores addresses of virtual functions. Objects typically contain a hidden pointer called `vptr` to locate the appropriate table.

**Example:**

```
class Base {
public:
    virtual void show() {
        cout << "Base";
    }
};
```

If a base pointer points to a derived object, the derived version executes when overridden.

### **14. What is a Pure Virtual Function and Abstract Class?**

A pure virtual function is declared using `= 0`. A class containing at least one pure virtual function is abstract and cannot be instantiated.

**Example:**

```
class Shape {
public:
    virtual void draw() = 0;
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle";
    }
};
```

The derived class must implement the pure virtual function to become concrete.

### **15. Abstract Class vs Interface?**

- **Abstract Class:** Can contain data members, constructors, implemented functions and pure virtual functions.
    
- **Interface:** Defines a contract of operations that derived classes must implement. C++ does not have a separate interface keyword; it can be represented using a pure abstract class.
    

**Example:** A `Shape` abstract class can define `draw()` as a pure virtual function.

### **16. What are Access Specifiers in C++?**

Access specifiers control the visibility of class members.

- **Public:** Accessible from anywhere through an object.
    
- **Private:** Accessible only inside the class and its friends.
    
- **Protected:** Accessible inside the class, its friends and derived classes.
    

### **17. struct vs class in C++?**

Both can contain data members, functions and constructors.

The main difference is their default access:

- `struct`: Members are public by default.
    
- `class`: Members are private by default.
    

Default inheritance is also public for `struct` and private for `class`.

### **18. What are Static Members?**

Static members belong to the class rather than individual objects. All objects share the same static data member.

**Example:**

```
class Student {
public:
    static int count;
};

int Student::count = 0;
```

All Student objects share the same `count` variable.

### **19. What is the** `this` **Pointer?**

`this` is a pointer that refers to the current object inside a non-static member function.

**Example:**

```
class Student {
public:
    int age;

    void setAge(int age) {
        this->age = age;
    }
};
```

`this->age` refers to the object's data member, while `age` refers to the function parameter.

### **20. What is a Friend Function?**

A friend function is a non-member function that is allowed to access the private and protected members of a class using the `friend` keyword.

**Example:**

```
class Demo {
private:
    int x = 10;

    friend void show(Demo);
};

void show(Demo d) {
    cout << d.x;
}
```

### **21. Shallow Copy vs Deep Copy?**

- **Shallow Copy:** Copies member values, including pointer addresses. Both objects may point to the same memory.
    
- **Deep Copy:** Creates separate memory and copies the actual data.
    

**Example:** If two objects share the same dynamically allocated array after copying, it is shallow copying. If each gets its own array with copied values, it is deep copying.

### **22. What is a Copy Constructor and Rule of Three?**

A copy constructor creates a new object by copying an existing object.

**Syntax:**

```
ClassName(const ClassName &obj);
```

The **Rule of Three** states that if a class requires a custom destructor, copy constructor or copy assignment operator, it will generally require all three to manage resources safely.

### **23. What are the Types of Inheritance?**

1. **Single:** One child inherits from one parent.
    
2. **Multiple:** One child inherits from multiple parents.
    
3. **Multilevel:** A class inherits from a derived class.
    
4. **Hierarchical:** Multiple child classes inherit from one parent.
    
5. **Hybrid:** Combination of two or more inheritance types.
    

### **24. What is the Diamond Problem?**

The diamond problem occurs when a class inherits from two classes that both inherit from the same base class, creating ambiguity and potentially duplicate copies of the base.

**Example:**

```
class A {};
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};
```

Virtual inheritance ensures that `D` contains only one shared copy of `A`.

[Multiple Inheritance in C++ - Scaler Topics](https://images.openai.com/static-rsc-4/JwchTs5BNamdrDKLWnGrnh7Uf8VJvOGpWiuRc1Vf0GPu0YS5nyF0OzPPQVfy7iJNx2aQT0Bd8VCcHC8QnC2XCquk1TWZ9PEzcVg6Xbi9f34iwo9inWpYajhSCXpQIj3gBWf-6aJ0doALAyj0ysme6NolXYJ3sLiJPa9VkSX5LzA?purpose=inline)

[scaler.com](https://www.scaler.com/topics/cpp/multiple-inheritance-in-cpp/?utm_source=chatgpt.com)

### **25. Composition vs Inheritance?**

- **Inheritance:** Represents an "IS-A" relationship. A child class inherits from a parent.
    
- **Composition:** Represents a "HAS-A" relationship. A class contains an object of another class.
    

**Example:**

- Car IS-A Vehicle → Inheritance.
    
- Car HAS-A Engine → Composition.
    

Composition is often preferred because it provides more flexibility and reduces tight coupling.

### **26. What is Operator Overloading?**

Operator overloading allows existing operators to work with user-defined data types by providing custom implementations.

**Example:**

```
class Number {
public:
    int x;

    Number operator+(Number obj) {
        Number temp;
        temp.x = x + obj.x;
        return temp;
    }
};
```

Now `obj1 + obj2` can add two Number objects.

### **27.** `new/delete` **vs** `malloc/free`**?**

- **new:** Allocates memory and calls the constructor.
    
- **delete:** Calls the destructor and releases memory.
    
- **malloc():** Allocates raw memory without calling constructors.
    
- **free():** Releases memory without calling destructors.
    

**Example:**

```
int* p = new int(10);
delete p;

int* q = (int*)malloc(sizeof(int));
free(q);
```

### **28. What are SOLID Principles?**

SOLID represents five principles of object-oriented design:

1. **S – Single Responsibility:** A class should have one reason to change.
    
2. **O – Open/Closed:** Open for extension, closed for modification.
    
3. **L – Liskov Substitution:** Derived classes should be usable wherever base classes are expected.
    
4. **I – Interface Segregation:** Prefer smaller, specific interfaces over large ones.
    
5. **D – Dependency Inversion:** Depend on abstractions rather than concrete implementations.
    

**Example:** Instead of one class handling employee data, reports and emails, separate these responsibilities into different classes.

### **29. OOP in Python:** `__init__`**,** `self`**,** `@property`**, MRO and Duck Typing?**

- `__init__`**:** Initialises an object's attributes when it is created.
    
- `self`**:** Refers to the current object instance.
    
- `@property`**:** Allows a method to be accessed like an attribute.
    
- **MRO:** Method Resolution Order determines the order in which Python searches classes for methods during inheritance.
    
- **Duck Typing:** An object's behaviour matters more than its actual type.
    

**Example:**

```
class Student:    def __init__(self, age):        self.age = age    @property    def student_age(self):        return self.ages = Student(20)print(s.student_age)
```

### **30. What is the Singleton Design Pattern? When Should You Avoid It?**

Singleton is a design pattern that ensures a class has only one instance and provides a common access point to it.

**Example:** A shared configuration manager or logging service.

**When to avoid it:**

- When it creates unnecessary global state.
    
- When it makes unit testing difficult.
    
- When it introduces hidden dependencies between classes.

# OS

### **1. What is an Operating System (OS) and what does it do?**

An Operating System is system software that acts as an interface between users, applications and hardware. It manages CPU scheduling, memory, files, I/O devices and security.

**Examples:** Windows, Linux, macOS and Android.

### **2. What is a Kernel?**

The kernel is the core part of an operating system that directly interacts with hardware. It manages processes, memory, devices and system resources.

### **3. User Mode vs Kernel Mode?**

- **User Mode:** Restricted access; applications cannot directly access hardware or critical memory.
- **Kernel Mode:** Full access to hardware and system resources.
- Applications switch to kernel mode through system calls when privileged operations are needed.

### **4. What is a System Call?**

A system call is a mechanism through which a user-level program requests services from the OS kernel.

**Examples:** `read()`, `write()`, `open()`, `fork()` and `exec()`.

### **5. Program vs Process?**

- **Program:** A set of instructions stored on disk; it is passive.
- **Process:** A program currently executing, with its own memory, resources and execution state.

**Example:** A Chrome application installed on disk is a program; running Chrome is a process.

### **6. Process vs Thread?**

- **Process:** An independent execution unit with its own address space and resources.
- **Thread:** The smallest unit of CPU execution within a process.
- Threads of the same process share code, data and heap memory but have separate stacks and registers.

Threads are lightweight compared to processes.

### **7. What are Process States?**

A process moves through different states during execution:

- **New:** Process is being created.
- **Ready:** Waiting for CPU allocation.
- **Running:** Currently executing on CPU.
- **Waiting/Blocked:** Waiting for an event or I/O operation.
- **Terminated:** Execution has finished.

### **8. What is PCB (Process Control Block)?**

PCB is a data structure maintained by the OS to store information about a process.

It contains:

- Process ID (PID)
- Process state
- CPU registers
- Program counter
- Scheduling information
- Memory management information
- Open files and I/O status

### **9. What is a Context Switch? Why is it Costly?**

A context switch occurs when the CPU stops executing one process/thread and switches to another.

The OS saves the current execution state and loads the next process's state.

**Why is it costly?**

- Takes CPU time without doing actual application work.
- Can disrupt CPU caches and TLB.
- Requires saving and restoring registers and other state.

### **10. What are CPU Scheduling Algorithms?**

CPU scheduling decides which ready process gets CPU time.

- **FCFS (First Come First Serve):** Executes processes in arrival order.
- **SJF (Shortest Job First):** Executes the process with the shortest CPU burst first.
- **Priority Scheduling:** Executes the highest-priority process first.
- **Round Robin:** Each process gets a fixed time quantum.
- **Multilevel Queue:** Divides processes into different queues based on their type or priority.

Round Robin is commonly suitable for time-sharing systems.

### **11. Preemptive vs Non-preemptive Scheduling?**

- **Preemptive:** OS can interrupt a running process and allocate CPU to another process.
- **Non-preemptive:** A process keeps the CPU until it finishes or enters a waiting state.

**Example:** Round Robin is preemptive, whereas FCFS is generally non-preemptive.

### **12. What are Starvation and Ageing?**

- **Starvation:** A process waits indefinitely because other processes continuously get CPU priority.
- **Ageing:** Gradually increases the priority of waiting processes to prevent starvation.

### **13. What are IPC (Inter-Process Communication) Methods?**

IPC allows processes to communicate and exchange data.

Common methods:

- **Pipes:** Communication between related processes.
- **Message Queues:** Exchange messages through a queue.
- **Shared Memory:** Multiple processes access a common memory region.
- **Sockets:** Communication between processes, even across different machines.
- **Signals:** Notify a process about an event.

### **14. What is a Race Condition?**

A race condition occurs when multiple threads access shared data concurrently and the final result depends on their execution order.

**Example:** Two threads simultaneously increment a shared counter, causing one update to be lost.

It can be prevented using mutexes, locks and atomic operations.

### **15. What is a Critical Section?**

A critical section is the part of a program where shared resources or data are accessed.

Only one thread should execute the critical section at a time when exclusive access is required.

**Example:** Two threads updating the same bank account balance.

### **16. Mutex vs Semaphore?**

- **Mutex:** A locking mechanism that allows only one thread to access a critical section. It has ownership; the locking thread normally unlocks it.
- **Semaphore:** A signalling mechanism that uses a counter to control access to a limited number of resources.

**Example:** Mutex protects one shared file; a counting semaphore allows up to 5 connections to a resource.

### **17. What are the Four Necessary Conditions for Deadlock?**

Deadlock can occur when all four conditions exist simultaneously:

1. **Mutual Exclusion:** Resource can be used by only one process at a time.
2. **Hold and Wait:** Process holds one resource while waiting for another.
3. **No Preemption:** Resources cannot be forcibly taken away.
4. **Circular Wait:** Processes form a circular chain, each waiting for another.

Breaking any one condition prevents deadlock.

### **18. How are Deadlocks Handled?**

There are four major approaches:

- **Prevention:** Design the system so at least one deadlock condition cannot occur.
- **Avoidance:** Allocate resources only when the system remains in a safe state. Example: Banker's Algorithm.
- **Detection and Recovery:** Detect deadlocks and recover by terminating processes or taking resources back where possible.
- **Ignore:** Assume deadlocks are rare and handle them manually if they occur.

### **19. Paging vs Segmentation?**

- **Paging:** Divides memory into fixed-size pages and physical memory into frames.
- **Segmentation:** Divides memory into variable-sized logical sections such as code, stack and data.

Paging avoids external fragmentation, while segmentation can suffer from it.

### **20. What is Virtual Memory?**

Virtual memory is a memory management technique that gives each process its own virtual address space.

The OS maps virtual addresses to physical RAM and can keep inactive pages on disk, allowing programs to use more memory than the available physical RAM.

### **21. What is a Page Fault?**

A page fault occurs when a process accesses a virtual memory page that is not currently present in RAM.

The OS handles the fault and loads the required page from secondary storage if necessary.

**Example:** Accessing a memory page that has been moved to disk.

### **22. What are Page Replacement Algorithms?**

When RAM is full and a new page must be loaded, the OS selects an existing page to remove.

- **FIFO:** Removes the page that entered memory first.
- **LRU:** Removes the page that has not been used for the longest time.
- **Optimal:** Removes the page that will not be used for the longest time in the future

Optimal is theoretical because future memory references are unknown.

### **23. What is Thrashing?**

Thrashing occurs when the system spends more time swapping pages between RAM and disk than executing actual processes.

**Cause:** Too many processes competing for insufficient physical memory.

**Solution:** Reduce the number of active processes or increase available RAM.

### **24. Internal vs External Fragmentation?**

- **Internal Fragmentation:** Wasted memory inside an allocated memory block.
- **External Fragmentation:** Free memory exists but is scattered into small, non-contiguous blocks.

**Example:** Allocating a 10 KB block to a process needing 7 KB creates 3 KB of internal fragmentation.

### **25. Stack vs Heap?**

- **Stack:** Stores function calls, local variables and execution information. Memory is managed automatically.
- **Heap:** Stores dynamically allocated memory. Its lifetime is controlled through manual deallocation or garbage collection.

**Example in C++:**

```
void example() {
    int x = 10;          // Stack
    int* p = new int(20); // Heap

    delete p;
}
```

### **26. What is a TLB (Translation Lookaside Buffer)?**

TLB is a small, fast cache inside the CPU's memory management hardware that stores recently used virtual-to-physical address translations.

It reduces the time required for address translation and improves memory access performance.

### **27. Zombie vs Orphan Process?**

- **Zombie Process:** A process that has finished execution, but its parent has not collected its exit status using `wait()`.
- **Orphan Process:** A process whose parent has terminated before it. It is adopted by an init-like system process.

### **28. What does** `fork()` **do?**

`fork()` is a Unix/Linux system call that creates a new child process by duplicating the calling parent process.

Return values:

- `0` → Returned to the child process.
- Positive value → Child's PID returned to the parent.
- `-1` → Process creation failed.

### **29. Multithreading vs Multiprocessing?**

- **Multithreading:** Multiple threads execute within the same process and share memory. It is lightweight but requires synchronisation.
- **Multiprocessing:** Multiple independent processes execute with separate memory spaces. It provides better isolation but has higher overhead.

**Python:** Due to the standard CPython GIL, multiprocessing is often preferred for CPU-bound parallel work, while threading is useful for I/O-bound tasks.

### **30. Monolithic vs Microkernel, and How Do Containers Relate?**

- **Monolithic Kernel:** Most OS services, including device drivers and file systems, run in kernel space. Example: Linux.
- **Microkernel:** Only essential services run in kernel space; other services run in user space. Example: MINIX 3.
- **Containers:** Lightweight isolated environments that share the host OS kernel.

**How containers work in Linux:**

- **Namespaces:** Isolate processes, network, users and other resources.
- **Cgroups:** Control and limit CPU and memory usage.

**Example:** In Kubernetes, CPU limits can cause throttling when exceeded, while exceeding a container's memory limit can result in an `OOMKilled` status.
