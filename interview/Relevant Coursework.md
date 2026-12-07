# Relevant Coursework Quick Reference

## 1. DBMS

### 1. DBMS vs. File System
A DBMS provides structured querying, concurrency control, security, integrity constraints, and crash recovery, whereas a file system mainly manages raw files on storage.  
**Example:** Managing student records in PostgreSQL versus storing them in CSV or Excel files.

### 2. DBMS vs. RDBMS
A DBMS manages data in various formats (document, key-value, hierarchical), while an RDBMS stores data in structured tables connected via keys and queried using SQL.  
**Example:** MongoDB is a NoSQL DBMS; PostgreSQL and MySQL are RDBMSs.

### 3. Types of Keys
* **Super Key:** Any attribute set that uniquely identifies a tuple (e.g., `{Student_ID, Name}`).
* **Candidate Key:** A minimal super key with no redundant attributes (e.g., `Student_ID`).
* **Primary Key:** The chosen candidate key used to uniquely identify rows; cannot be `NULL` (e.g., `Student_ID`).
* **Alternate Key:** Any candidate key not selected as the primary key (e.g., `Email`).
* **Foreign Key:** An attribute referencing a primary or unique key in another table to enforce referential integrity (e.g., `Department_ID`).
* **Unique Key:** Ensures distinct values in a column while typically allowing `NULL`s (e.g., `Phone`).

### 4. Can a table have two primary keys?
No. A table can have at most one primary key, though that primary key can be a **composite key** spanning multiple columns.  
**Example:** `(Student_ID, Course_ID)` forming a composite primary key in an `Enrollments` table.

### 5. What is Normalization and why is it used?
Normalization decomposes tables to eliminate data redundancy and prevent **insertion, update, and deletion anomalies**.  
**Example:** Storing department metadata once in a `Departments` table rather than repeating it on every row of `Students`.

### 6. Explain 1NF, 2NF, and 3NF
* **1NF (First Normal Form):** Every attribute holds atomic (indivisible) values with no repeating groups (e.g., separate rows for phone numbers instead of `'9876, 8765'`).
* **2NF (Second Normal Form):** In 1NF and contains no **partial dependency**—every non-prime attribute depends on the entire composite primary key (e.g., `Course_Name` depends only on `Course_ID`, not `(Student_ID, Course_ID)`).
* **3NF (Third Normal Form):** In 2NF and contains no **transitive dependency**—non-prime attributes depend only on candidate keys (e.g., avoiding `Student_ID -> Dept_ID -> Dept_Name`).

### 7. What is BCNF (Boyce-Codd Normal Form)?
A stricter version of 3NF where for every non-trivial functional dependency $X \rightarrow Y$, $X$ must be a **super key**.  
**Example:** If `Teacher -> Subject` holds in a table where `Teacher` is not a candidate key, decompose the table so `Teacher` becomes a key.

### 8. When do you Denormalize?
Denormalization intentionally introduces controlled redundancy to reduce expensive multi-table joins and speed up read-heavy analytical workloads.  
**Example:** Storing `customer_name` directly on an `orders` reporting table.

### 9. What are ACID Properties?
* **Atomicity:** All operations in a transaction succeed or none take effect ("all or nothing").
* **Consistency:** A transaction moves the database from one valid state to another, preserving all constraints.
* **Isolation:** Concurrent transactions execute without interfering with each other's intermediate states.
* **Durability:** Once committed, changes persist even after a power failure or system crash (via write-ahead logging).

### 10. What is a Transaction? (`COMMIT`, `ROLLBACK`, `SAVEPOINT`)
A transaction is a logical unit of work consisting of one or more SQL operations.  
**Example:** In a fund transfer, `COMMIT` persists changes, `ROLLBACK` undoes the entire transaction, and `SAVEPOINT` creates a checkpoint for partial rollback.

### 11. What are Transaction Isolation Levels?
* **Read Uncommitted:** Allows dirty reads, non-repeatable reads, and phantom reads.
* **Read Committed:** Prevents dirty reads; only committed rows are visible (default in PostgreSQL).
* **Repeatable Read:** Prevents dirty and non-repeatable reads by keeping a consistent snapshot of read rows.
* **Serializable:** Highest isolation; concurrent transactions behave as if executed serially.

### 12. Dirty Read, Non-Repeatable Read, and Phantom Read
* **Dirty Read:** Reading uncommitted data modified by another transaction that later rolls back.
* **Non-Repeatable Read:** Re-reading the same row within a transaction yields different values because another transaction updated and committed it.
* **Phantom Read:** Re-running a range query returns newly inserted or deleted rows committed by another transaction.

### 13. What is a Deadlock in DBMS?
A deadlock occurs when two or more transactions hold locks and wait cyclically for locks held by each other.  
**Example:** $T_1$ locks Account A and waits for Account B, while $T_2$ locks Account B and waits for Account A. The DBMS resolves this by aborting one victim transaction.

### 14. Shared vs. Exclusive Locks & Optimistic vs. Pessimistic Locking
* **Shared Lock (S-Lock):** Allows multiple transactions to read a resource concurrently but blocks writes.
* **Exclusive Lock (X-Lock):** Grants sole read/write access to one transaction, blocking all others.
* **Pessimistic Locking:** Acquires locks upfront assuming conflicts are likely (`SELECT ... FOR UPDATE`).
* **Optimistic Locking:** Proceeds without locks and verifies at commit time (e.g., via a `version` column) that no concurrent modification occurred.

### 15. What is an Index and what are its trade-offs?
An index is an auxiliary data structure (commonly a B+ tree) that accelerates data retrieval (`SELECT`, `WHERE`, `JOIN`) at the cost of extra disk space and slower `INSERT`, `UPDATE`, and `DELETE` operations.

### 16. Clustered vs. Non-Clustered Index
* **Clustered Index:** Dictates the physical storage order of table rows on disk; a table can have only **one** clustered index.
* **Non-Clustered Index:** Maintains a separate sorted structure containing index keys and pointers (row locators) to the actual data rows; a table can have **many**.

### 17. B-Tree / B+ Tree Index vs. Hash Index
* **B+ Tree Index:** Keeps keys sorted and links leaf nodes, supporting equality (`=`), range queries (`<`, `>`, `BETWEEN`), prefix matching, and `ORDER BY`.
* **Hash Index:** Maps keys through a hash function for $O(1)$ equality lookups (`=`), but cannot accelerate range queries or sorting.

### 18. Types of SQL Joins
* **INNER JOIN:** Returns only rows with matching keys in both tables.
* **LEFT JOIN:** Returns all rows from the left table and matched rows from the right (`NULL` if unmatched).
* **RIGHT JOIN:** Returns all rows from the right table and matched rows from the left.
* **FULL OUTER JOIN:** Returns all rows from both tables, filling unmatched sides with `NULL`.
* **CROSS JOIN:** Produces the Cartesian product of both tables.
* **SELF JOIN:** Joins a table to itself (e.g., matching employees to their managers).

### 19. `WHERE` vs. `HAVING`
`WHERE` filters individual rows **before** grouping and cannot reference aggregate functions; `HAVING` filters aggregated groups **after** `GROUP BY`.

### 20. `DELETE` vs. `TRUNCATE` vs. `DROP`
* **`DELETE` (DML):** Removes specific rows matching a `WHERE` clause, fires row triggers, logs each deletion, and can be rolled back.
* **`TRUNCATE` (DDL):** Rapidly removes all rows by deallocating data pages and resets identity counters; minimal logging.
* **`DROP` (DDL):** Removes the entire table definition, data, indexes, and constraints from the database.

### 21. DDL, DML, DCL, and TCL
* **DDL (Data Definition Language):** Defines schema objects (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`).
* **DML (Data Manipulation Language):** Queries and modifies data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
* **DCL (Data Control Language):** Manages permissions (`GRANT`, `REVOKE`).
* **TCL (Transaction Control Language):** Manages transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`).

### 22. View vs. Materialized View
A **View** is a virtual table defined by a saved SQL query executed dynamically on each access. A **Materialized View** physically stores the precomputed query result on disk for fast reads and must be refreshed when underlying data changes.

### 23. Stored Procedure vs. Function vs. Trigger
* **Stored Procedure:** Precompiled block of SQL statements invoked explicitly (`CALL`); may or may not return values and can manage transactions.
* **Function:** Must return a scalar value or table and can be embedded inside `SELECT` or `WHERE` expressions.
* **Trigger:** Executes automatically in response to data events (`BEFORE` or `AFTER` `INSERT`, `UPDATE`, `DELETE`) for auditing or validation.

### 24. How does SQL treat `NULL`?
`NULL` represents missing or unknown data, not zero or an empty string. Comparisons using `= NULL` or `!= NULL` evaluate to `UNKNOWN`; always use `IS NULL` or `IS NOT NULL`.

### 25. `GROUP BY` and Aggregate Functions
`GROUP BY` partitions rows sharing identical grouping keys into summary rows, while aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) compute a single value per group.

### 26. Subquery vs. Join & Correlated Subquery
A **Subquery** is nested inside another query, whereas a **Join** combines columns across tables horizontally. A **Correlated Subquery** references columns from the outer query and executes once per candidate outer row.

### 27. `UNION` vs. `UNION ALL`
`UNION` merges result sets from two compatible queries and removes duplicate rows (requiring sorting/hashing). `UNION ALL` concatenates all rows including duplicates, making it faster.

### 28. ER Model and Cardinality
An Entity-Relationship (ER) model visually designs database schemas using entities, attributes, and relationships. **Cardinality** specifies numerical mapping constraints: One-to-One ($1:1$), One-to-Many ($1:N$), and Many-to-Many ($M:N$, resolved via a junction table).

### 29. OLTP vs. OLAP
* **OLTP (Online Transaction Processing):** Optimized for high-concurrency, low-latency reads/writes of individual records using normalized schemas (e.g., banking apps).
* **OLAP (Online Analytical Processing):** Optimized for complex aggregations over large historical datasets using star/snowflake schemas (e.g., data warehouses).

### 30. SQL vs. NoSQL, CAP Theorem, Sharding vs. Replication
* **SQL vs. NoSQL:** SQL databases enforce rigid schemas and strong ACID transactions; NoSQL databases offer flexible schemas (document, key-value, wide-column, graph) and horizontal scalability.
* **CAP Theorem:** In the presence of a network **Partition (P)**, a distributed datastore must trade off between **Consistency (C)** (every read receives the most recent write) and **Availability (A)** (every request receives a non-error response).
* **Sharding:** Horizontal partitioning that splits rows across multiple independent database nodes.
* **Replication:** Copying the same dataset across primary and replica nodes to improve read throughput and fault tolerance.

### 31. What is Query Execution Plan and `EXPLAIN ANALYZE`?
A query optimizer generates an execution plan detailing how tables are scanned (Sequential Scan vs. Index Scan) and joined (Nested Loop, Hash Join, Merge Join). `EXPLAIN ANALYZE` executes the query and displays estimated versus actual row counts and execution times to diagnose bottlenecks.

### 32. What is Write-Ahead Logging (WAL) and Checkpointing?
**WAL** guarantees durability and atomicity by writing all changes to an append-only log on disk *before* modifying actual data pages. During crash recovery, the database replays committed WAL entries (Redo) and reverts uncommitted ones (Undo). **Checkpoints** periodically flush dirty memory pages to disk to bound recovery time.

### 33. What is Partitioning (Horizontal vs. Vertical)?
* **Horizontal Partitioning:** Splits a large table's rows into smaller physical partitions (e.g., by date range or region) so queries skip irrelevant partitions (**partition pruning**).
* **Vertical Partitioning:** Splits a table's columns across separate tables to isolate frequently accessed columns from wide or rarely used ones.

---

## 2. OOPS

### 1. What is Object-Oriented Programming (OOP)?
OOP is a programming paradigm organized around **objects** that bundle state (attributes) and behavior (methods), promoting modularity, abstraction, code reuse, and maintainability.

### 2. What is Encapsulation?
Encapsulation binds data and the methods operating on that data inside a single class while restricting direct external access via access specifiers (`private`, `protected`, `public`).

```cpp
class BankAccount {
private:
    double balance = 1000.0;

public:
    double getBalance() const {
        return balance;
    }
};
```

### 3. What is Abstraction?
Abstraction exposes only essential interfaces to the caller while hiding internal implementation complexity.  
**Example:** Calling `car.start()` without needing to know fuel injection or ignition internals.

### 4. Abstraction vs. Encapsulation
* **Abstraction** focuses on *design*—hiding complexity by exposing a clean interface.
* **Encapsulation** focuses on *implementation*—hiding internal state and enforcing invariants via access control.

### 5. What is Inheritance?
Inheritance allows a derived (child) class to acquire attributes and methods from a base (parent) class, modeling an **IS-A** relationship and enabling reuse.

```cpp
class Animal {
public:
    void eat() { std::cout << "Eating\n"; }
};

class Dog : public Animal {};
```

### 6. What is Polymorphism?
Polymorphism allows a single interface to exhibit different behaviors depending on argument types (**compile-time**) or the runtime type of the object (**runtime**).

### 7. Class vs. Object
* **Class:** A user-defined blueprint specifying data members and member functions; occupies no runtime object memory on its own.
* **Object:** A concrete instance of a class allocated in memory with its own state.

### 8. Types of Constructors in C++
A constructor initializes an object automatically upon creation:
* **Default Constructor:** Takes no parameters.
* **Parameterized Constructor:** Accepts arguments to initialize fields.
* **Copy Constructor:** Initializes a new object as a copy of an existing object of the same class.
* **Move Constructor:** Transfers ownership of resources from a temporary (rvalue) object without deep copying.

```cpp
class Student {
public:
    int age;
    Student() : age(18) {}
    Student(int a) : age(a) {}
    Student(const Student& s) : age(s.age) {}
};
```

### 9. What is a Destructor?
A destructor (`~ClassName()`) runs automatically when an object goes out of scope or is explicitly deleted, releasing acquired resources such as heap memory, file handles, or sockets.

### 10. Why do we need a Virtual Destructor in a Base Class?
If a derived object is deleted through a base-class pointer and the base destructor is non-virtual, only the base destructor executes, causing undefined behavior and resource leaks.

```cpp
class Base {
public:
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    ~Derived() override { std::cout << "Derived cleaned up\n"; }
};
```

### 11. Function Overloading vs. Function Overriding
* **Overloading:** Multiple functions in the same scope share a name but differ in parameter count or types (resolved at compile time).
* **Overriding:** A derived class redefines a base class `virtual` function with the exact same signature (resolved at runtime).

### 12. Compile-Time vs. Runtime Polymorphism
* **Compile-Time (Static Binding):** Achieved via function overloading, operator overloading, and templates; target call is resolved during compilation.
* **Runtime (Dynamic Binding):** Achieved via inheritance and `virtual` functions; target call is resolved dynamically via the object's actual type.

### 13. What is a Virtual Function and Vtable?
A `virtual` function enables dynamic dispatch. The compiler generates a **vtable** (table of function pointers) for every class with virtual functions, and embeds a hidden **`vptr`** inside each object pointing to its class's vtable.

### 14. Pure Virtual Function and Abstract Class
A pure virtual function (`virtual void draw() = 0;`) has no base implementation. A class with at least one pure virtual function is an **abstract class**—it cannot be instantiated directly and forces derived classes to implement the method.

### 15. Abstract Class vs. Interface
* **Abstract Class:** Can contain state (data members), constructors, concrete helper methods, and pure virtual methods.
* **Interface:** Defines a pure behavioral contract with no state (modeled in C++ as a class with only pure virtual methods and a virtual destructor).

### 16. Access Specifiers in C++
* **`public`:** Accessible from anywhere.
* **`protected`:** Accessible inside the class, derived classes, and `friend`s.
* **`private`:** Accessible only inside the declaring class and its `friend`s.

### 17. `struct` vs. `class` in C++
In C++, `struct` and `class` are functionally identical except for default visibility: `struct` defaults to `public` members and `public` inheritance, whereas `class` defaults to `private` members and `private` inheritance.

### 18. What are Static Members?
`static` data members are shared across all instances of a class (stored once in static memory). `static` member functions belong to the class itself, have no `this` pointer, and can only access static members.

### 19. What is the `this` Pointer?
`this` is an implicit constant pointer passed to every non-static member function, pointing to the invoking object instance.

### 20. What is a Friend Function?
A `friend` function is a non-member function granted access to a class's `private` and `protected` members (commonly used for symmetric operator overloading like `operator<<`).

### 21. Shallow Copy vs. Deep Copy
* **Shallow Copy:** Copies member values bitwise, duplicating pointer addresses so both objects share the same underlying heap memory (risking double-free bugs).
* **Deep Copy:** Allocates independent heap memory and duplicates the underlying pointed-to data.

### 22. Copy Constructor and the Rule of Three / Five
* **Rule of Three:** If a class explicitly defines a destructor, copy constructor, or copy assignment operator, it almost certainly needs all three.
* **Rule of Five (Modern C++):** Extends this to include the **move constructor** and **move assignment operator** for efficient resource transfer.

### 23. Types of Inheritance
1. **Single:** One derived class inherits from one base class.
2. **Multilevel:** Class `C` inherits from `B`, which inherits from `A`.
3. **Multiple:** One class inherits from multiple base classes.
4. **Hierarchical:** Multiple classes inherit from a single base class.
5. **Hybrid:** Combination of two or more inheritance forms.

### 24. What is the Diamond Problem and how is it solved?
When class `D` inherits from both `B` and `C`, and both `B` and `C` inherit from `A`, `D` receives two duplicate subobjects of `A`, causing ambiguity. **Virtual inheritance** (`class B : virtual public A`) ensures `D` shares a single instance of `A`.

### 25. Composition vs. Inheritance
* **Inheritance (`IS-A`):** Tight coupling; subclass depends on parent internals.
* **Composition (`HAS-A`):** A class holds instances of other classes as members. Favor composition over inheritance for flexibility and loose coupling.

### 26. What is Operator Overloading?
Operator overloading gives custom meanings to standard C++ operators (`+`, `==`, `<<`) for user-defined types, improving readability while preserving natural semantics.

### 27. `new`/`delete` vs. `malloc`/`free`
* **`new` / `delete`:** Type-safe C++ operators that allocate/deallocate memory **and** invoke constructors/destructors.
* **`malloc` / `free`:** C library functions that allocate/free raw uninitialized bytes without calling constructors or destructors.

### 28. What are the SOLID Principles?
1. **S — Single Responsibility:** A class should have only one reason to change.
2. **O — Open/Closed:** Open for extension, closed for modification.
3. **L — Liskov Substitution:** Subtypes must be safely substitutable for their base types without breaking correctness.
4. **I — Interface Segregation:** Prefer small, focused interfaces over monolithic ones.
5. **D — Dependency Inversion:** Depend on abstractions rather than concrete implementations.

### 29. OOP in Python (`__init__`, `self`, `@property`, MRO, Duck Typing)
* **`__init__`:** Instance initializer called after object creation.
* **`self`:** Explicit reference to the current instance.
* **`@property`:** Exposes getter/setter methods with clean attribute-access syntax.
* **MRO (Method Resolution Order):** Uses C3 linearization to determine attribute lookup order in multiple inheritance.
* **Duck Typing:** Objects are validated by the methods/attributes they support rather than explicit inheritance.

```python
class Student:
    def __init__(self, age: int):
        self._age = age

    @property
    def age(self) -> int:
        return self._age

s = Student(20)
print(s.age)
```

### 30. Singleton Design Pattern and When to Avoid It
The **Singleton** pattern restricts a class to a single global instance. Avoid it when it introduces hidden global state, tight coupling, thread-safety complexity, or hinders unit testing (prefer dependency injection).

### 31. What is RAII (Resource Acquisition Is Initialization)?
**RAII** is a core C++ idiom where resource lifetimes (memory, mutex locks, file descriptors) are tied to stack-allocated object lifetimes: acquired in the constructor and deterministically released in the destructor, guaranteeing exception safety (e.g., `std::unique_ptr`, `std::lock_guard`).

### 32. Smart Pointers in C++ (`unique_ptr`, `shared_ptr`, `weak_ptr`)
* **`std::unique_ptr`:** Exclusive ownership of a heap object; zero overhead, movable but non-copyable.
* **`std::shared_ptr`:** Shared ownership managed via an atomic reference count; deletes the object when the count hits zero.
* **`std::weak_ptr`:** Non-owning observer of a `shared_ptr` used to break circular reference cycles.

### 33. Association, Aggregation, and Composition
* **Association:** General relationship where two independent classes interact (e.g., `Doctor` and `Patient`).
* **Aggregation:** Weak `HAS-A` relationship where child objects can outlive the parent container (e.g., `Department` and `Professor`).
* **Composition:** Strong `HAS-A` ownership where child lifecycle is bound to the parent (e.g., `House` and `Room`).

---

## 3. OS

### 1. What is an Operating System (OS)?
An OS is system software acting as an intermediary between applications and computer hardware, managing CPU scheduling, memory, storage/file systems, I/O devices, and security.

### 2. What is a Kernel?
The kernel is the privileged core of the OS that stays resident in memory and directly manages hardware resources, processes, memory, and system calls.

### 3. User Mode vs. Kernel Mode
* **User Mode:** Unprivileged execution mode for applications; restricted from direct hardware or kernel-memory access.
* **Kernel Mode:** Privileged mode with unrestricted hardware access. Transitions occur via hardware interrupts, exceptions, or system calls.

### 4. What is a System Call?
A system call is the controlled programmatic interface through which user-space processes request privileged services from the kernel (e.g., `open()`, `read()`, `write()`, `fork()`, `mmap()`).

### 5. Program vs. Process
A **Program** is a passive executable binary stored on disk. A **Process** is an active instance of a program in execution, complete with its own virtual address space, registers, and OS resources.

### 6. Process vs. Thread
* **Process:** Heavyweight execution unit with an isolated virtual address space and OS resources.
* **Thread:** Lightweight execution unit inside a process. Threads within the same process share code, global data, heap, and open files, while maintaining private stacks, program counters, and registers.

### 7. Process States
1. **New:** Process is being created.
2. **Ready:** Loaded in memory and waiting in the ready queue for CPU assignment.
3. **Running:** Instructions are actively executing on a CPU core.
4. **Waiting / Blocked:** Suspended until an I/O operation or event completes.
5. **Terminated:** Execution finished and resources are being reclaimed.

### 8. What is a Process Control Block (PCB)?
A **PCB** is the kernel data structure representing a process, storing its PID, process state, CPU registers, program counter, memory page tables, scheduling priority, and open file descriptors.

### 9. Context Switch and Why It Is Costly
A context switch saves the state of a running process/thread into its PCB/TCB and loads the saved state of the next scheduled task. It incurs pure overhead (no useful user work), flushes/pollutes CPU caches and TLB entries, and triggers kernel-mode transitions.

### 10. CPU Scheduling Algorithms
* **FCFS (First-Come, First-Served):** Non-preemptive; suffers from the convoy effect behind long CPU bursts.
* **SJF / SRTF (Shortest Job / Remaining Time First):** Minimizes average waiting time, but requires knowing burst lengths and risks starvation.
* **Priority Scheduling:** Runs highest-priority tasks first.
* **Round Robin (RR):** Preemptive; assigns each task a fixed time quantum, ideal for interactive time-sharing systems.
* **Multilevel Feedback Queue (MLFQ):** Dynamically adjusts process priorities across queues based on observed CPU vs. I/O behavior.

### 11. Preemptive vs. Non-Preemptive Scheduling
* **Preemptive:** The OS can interrupt a running process (via timer interrupts) to allocate the CPU to another process (e.g., Round Robin, Linux CFS).
* **Non-Preemptive:** A process holds the CPU until it voluntarily yields, blocks on I/O, or terminates (e.g., FCFS).

### 12. Starvation and Aging
* **Starvation:** Low-priority processes wait indefinitely because higher-priority processes continually arrive.
* **Aging:** Gradually increases the priority of waiting processes over time to guarantee eventual execution.

### 13. Inter-Process Communication (IPC) Methods
* **Pipes / Named Pipes (FIFOs):** Unidirectional byte streams between processes.
* **Message Queues:** Structured message passing managed by the kernel.
* **Shared Memory:** Fastest IPC; maps a common physical memory region into multiple processes' address spaces (requires explicit synchronization).
* **Sockets:** Bidirectional communication locally (Unix domain sockets) or across networks (TCP/UDP).
* **Signals:** Asynchronous notifications sent to a process (e.g., `SIGINT`, `SIGKILL`).

### 14. What is a Race Condition?
A race condition occurs when multiple threads or processes access and mutate shared state concurrently without synchronization, making the outcome depend on unpredictable scheduling order.

### 15. What is a Critical Section?
A critical section is a code segment accessing shared resources that must be executed atomically by at most one thread at a time, satisfying **Mutual Exclusion**, **Progress**, and **Bounded Waiting**.

### 16. Mutex vs. Semaphore
* **Mutex:** A binary locking primitive with strict ownership—only the thread that locked the mutex can unlock it.
* **Semaphore:** A signaling counter (`wait`/`P` and `signal`/`V`) without thread ownership; a counting semaphore controls access to $N$ identical resource instances, while a binary semaphore can signal between threads.

### 17. Four Necessary Conditions for Deadlock (Coffman Conditions)
1. **Mutual Exclusion:** Resources cannot be shared simultaneously.
2. **Hold and Wait:** A process holds at least one resource while waiting for additional resources.
3. **No Preemption:** Held resources cannot be forcibly reclaimed.
4. **Circular Wait:** A closed chain of processes exists where each waits for a resource held by the next.

### 18. How are Deadlocks Handled?
* **Prevention:** Negate at least one Coffman condition (e.g., enforce a strict global lock ordering to break circular wait).
* **Avoidance:** Dynamically check resource allocation safety before granting requests (e.g., **Banker's Algorithm**).
* **Detection & Recovery:** Allow deadlocks, detect cycles in the resource-allocation graph, and terminate processes or preempt resources.
* **Ostrich Algorithm:** Ignore rare deadlocks (used by many general-purpose OSs).

### 19. Paging vs. Segmentation
* **Paging:** Splits virtual memory into fixed-size **pages** and physical RAM into equal-sized **frames**, eliminating external fragmentation.
* **Segmentation:** Divides memory into variable-sized logical segments (code, stack, heap) matching program structure, which can suffer from external fragmentation.

### 20. What is Virtual Memory?
Virtual memory abstracts physical RAM by giving every process an isolated, contiguous virtual address space. The MMU and OS translate virtual addresses to physical frames on demand, allowing processes to exceed physical RAM capacity via swap space.

### 21. What is a Page Fault?
A page fault is a hardware trap raised when a process accesses a virtual page not currently mapped in physical RAM. The OS locates the page on disk, loads it into a free RAM frame, updates the page table, and restarts the faulting instruction.

### 22. Page Replacement Algorithms
* **FIFO:** Evicts the oldest loaded page (vulnerable to **Belady's Anomaly**).
* **LRU (Least Recently Used):** Evicts the page unused for the longest duration; approximates temporal locality well.
* **Clock (Second-Chance):** Efficient hardware-assisted approximation of LRU using reference bits.
* **Optimal (OPT):** Evicts the page unused for the longest time in the future (theoretical benchmark).

### 23. What is Thrashing?
Thrashing occurs when a system's working set exceeds physical RAM, causing processes to spend more time servicing page faults (swapping pages to/from disk) than executing instructions. Mitigated by reducing multiprogramming degree or adding RAM.

### 24. Internal vs. External Fragmentation
* **Internal Fragmentation:** Unused memory wasted *inside* an allocated fixed-size block or page.
* **External Fragmentation:** Sufficient total free memory exists, but it is split into small non-contiguous holes unable to satisfy a contiguous allocation request.

### 25. Stack vs. Heap Memory
* **Stack:** LIFO region storing function call frames, parameters, and local variables; fast pointer-bump allocation managed automatically.
* **Heap:** Dynamic memory pool for objects whose lifetime outlives a single function call; managed manually (`new`/`delete`) or via garbage collection.

```cpp
void example() {
    int x = 10;           // Allocated on Stack
    int* p = new int(20); // Allocated on Heap
    delete p;
}
```

### 26. What is a TLB (Translation Lookaside Buffer)?
The **TLB** is a high-speed hardware associative cache inside the CPU's MMU that stores recent virtual-to-physical page table translations, avoiding costly multi-level page table walks on every memory access.

### 27. Zombie vs. Orphan Process
* **Zombie Process:** A terminated process whose exit status has not yet been reaped by its parent via `wait()`/`waitpid()`; occupies a PID entry in the process table.
* **Orphan Process:** A running process whose parent terminated early; automatically adopted and reaped by PID 1 (`init` / `systemd`).

### 28. What does `fork()` do?
`fork()` creates a child process by duplicating the calling process (optimized via **Copy-on-Write** so physical pages are copied only when modified). It returns `0` in the child, the child's PID in the parent, and `-1` on error.

### 29. Multithreading vs. Multiprocessing
* **Multithreading:** Multiple threads run within one process sharing memory; low creation/communication overhead, suited for I/O-bound concurrency.
* **Multiprocessing:** Multiple processes run with isolated address spaces; true parallel execution across CPU cores without shared-state races (essential for CPU-bound Python workloads due to the GIL).

### 30. Monolithic Kernel vs. Microkernel & How Containers Work
* **Monolithic Kernel:** Core OS services (scheduler, memory, VFS, drivers, networking) run together in kernel space for high performance (e.g., Linux).
* **Microkernel:** Keeps only minimal IPC, scheduling, and basic memory primitives in kernel space while running drivers and file systems as isolated user-space servers (e.g., QNX, MINIX).
* **Linux Containers:** Lightweight process isolation sharing the host kernel via **Namespaces** (isolating PID, network, mount, UTS, user views) and **Cgroups** (enforcing CPU, memory, and I/O limits; exceeding memory triggers `OOMKilled`).

### 31. Synchronous vs. Asynchronous I/O & `select` / `poll` / `epoll`
* **Blocking I/O:** Thread sleeps until data arrives.
* **Non-Blocking / Event-Driven I/O:** Enables a single thread to monitor thousands of sockets concurrently. `select` and `poll` scan all file descriptors in $O(N)$ per call, whereas Linux **`epoll`** scales in $O(1)$ by tracking only active ready file descriptors.

### 32. What is Copy-on-Write (CoW)?
**Copy-on-Write** is a memory optimization where parent and child processes initially share identical physical pages marked read-only after `fork()`. Only when either process attempts a write does the kernel trigger a fault and duplicate that specific page.

### 33. What are Inodes in a File System?
An **inode** (index node) is a file-system metadata structure storing a file's permissions, owner, size, timestamps, and pointers to disk data blocks—everything *except* the file name and actual data (directories map filenames to inode numbers).