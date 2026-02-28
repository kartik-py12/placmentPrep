# 📝 CS Fundamentals — MCQ Practice Bank

> [!tip] How to Use
> Cover the answers. Try each question. Score yourself. **Target: 80%+ before interview.**

---

## Section 1: OOPs (15 Questions)

### Q1. Which OOP concept binds data and methods together?
- A) Inheritance
- B) Polymorphism
- C) Encapsulation ✅
- D) Abstraction

<details><summary>Explanation</summary>
Encapsulation = bundling data (properties) + methods that operate on them into a single unit (class), hiding internal state.
</details>

### Q2. What is method overloading?
- A) Same method name in child class
- B) Same method name, different parameters ✅
- C) Same method name, same parameters, different return type
- D) Running method at runtime

<details><summary>Explanation</summary>
Overloading = compile-time polymorphism. Same name, different parameter list. Note: JS doesn't natively support overloading (uses rest params/defaults instead).
</details>

### Q3. Which is NOT a pillar of OOP?
- A) Encapsulation
- B) Compilation ✅
- C) Inheritance
- D) Polymorphism

### Q4. Diamond problem occurs in:
- A) Single inheritance
- B) Multiple inheritance ✅
- C) Multilevel inheritance
- D) Hierarchical inheritance

<details><summary>Explanation</summary>
Class D inherits from B and C, both inherit from A. Which A's method does D use? Solved in Java via interfaces, C++ via virtual inheritance.
</details>

### Q5. Abstract class vs Interface?
- A) Abstract class can have constructors, interface cannot ✅
- B) Interface supports multiple inheritance, abstract class doesn't ✅
- C) Both A and B ✅
- D) None of the above

<details><summary>Explanation</summary>
Abstract class: partial implementation, constructors, fields. Interface: pure contract (Java 8+ can have default methods). A class can implement multiple interfaces but extend only one abstract class.
</details>

### Q6. SOLID - What does 'L' stand for?
- A) Loose Coupling
- B) Liskov Substitution ✅
- C) Lazy Loading
- D) Linear Dependency

### Q7. In which type of polymorphism is the method resolved at runtime?
- A) Compile-time
- B) Runtime (Dynamic) ✅
- C) Static
- D) None

<details><summary>Explanation</summary>
Runtime/dynamic polymorphism = method overriding. The JVM/engine decides at runtime which method to call based on the actual object type.
</details>

### Q8. Which design pattern ensures only one instance of a class?
- A) Factory
- B) Observer
- C) Singleton ✅
- D) Decorator

### Q9. Composition vs Inheritance — which is preferred?
- A) Inheritance always
- B) Composition (HAS-A) is generally preferred ✅
- C) They are identical
- D) Neither

<details><summary>Explanation</summary>
"Favor composition over inheritance" — GoF. Composition is more flexible, avoids tight coupling, and doesn't break when parent changes.
</details>

### Q10. What is the output?
```java
class Animal { void speak() { System.out.println("Animal"); } }
class Dog extends Animal { void speak() { System.out.println("Dog"); } }
Animal a = new Dog();
a.speak();
```
- A) Animal
- B) Dog ✅
- C) Compile error
- D) Runtime error

<details><summary>Explanation</summary>
Runtime polymorphism. Reference type is Animal, but actual object is Dog. Dog's speak() is called.
</details>

### Q11. Which keyword prevents a class from being inherited?
- A) static
- B) private
- C) final ✅
- D) abstract

### Q12. Can an abstract class have a constructor?
- A) Yes ✅
- B) No

<details><summary>Explanation</summary>
Yes! Called when a subclass is instantiated (super() in constructor chain). Used to initialize common fields.
</details>

### Q13. Tight coupling is:
- A) Desirable in good design
- B) When classes are highly dependent on each other ✅
- C) A feature of interfaces
- D) Related to polymorphism

### Q14. Which SOLID principle says "depend on abstractions, not concretions"?
- A) Single Responsibility
- B) Open/Closed
- C) Interface Segregation
- D) Dependency Inversion ✅

### Q15. What is the Open/Closed Principle?
- A) Classes should be open for modification
- B) Open for extension, closed for modification ✅
- C) Open source principle
- D) Close unused connections

---

## Section 2: Operating Systems (15 Questions)

### Q16. Which scheduling algorithm may cause starvation?
- A) Round Robin
- B) FCFS
- C) Shortest Job First ✅
- D) None

<details><summary>Explanation</summary>
SJF: Long processes may never execute if short ones keep arriving. Solution: Aging — gradually increase priority of waiting processes.
</details>

### Q17. What is a deadlock?
- A) Process waiting for I/O
- B) Two or more processes waiting for each other's resources indefinitely ✅
- C) CPU idle state
- D) Memory overflow

### Q18. Which is NOT a condition for deadlock?
- A) Mutual Exclusion
- B) Hold and Wait
- C) Preemption ✅
- D) Circular Wait

<details><summary>Explanation</summary>
The 4 conditions: Mutual Exclusion, Hold & Wait, **No** Preemption, Circular Wait. Preemption (taking resources forcibly) actually prevents deadlock.
</details>

### Q19. Virtual memory uses:
- A) RAM only
- B) Disk space as extension of RAM ✅
- C) Cache memory
- D) Registers

### Q20. Page fault occurs when:
- A) Page is in memory
- B) Page is NOT in memory and must be loaded from disk ✅
- C) Page table is full
- D) Process terminates

### Q21. Which page replacement is optimal but impractical?
- A) FIFO
- B) LRU
- C) Optimal (OPT) ✅
- D) Clock

<details><summary>Explanation</summary>
Optimal replaces the page that won't be used for the longest time. Requires future knowledge → impractical. Used as benchmark.
</details>

### Q22. Belady's Anomaly occurs in:
- A) LRU
- B) FIFO ✅
- C) Optimal
- D) All

<details><summary>Explanation</summary>
Belady's: More frames → more page faults (counterintuitive). Happens in FIFO. LRU and Optimal are immune.
</details>

### Q23. Semaphore vs Mutex?
- A) Semaphore allows multiple access, mutex allows one ✅
- B) They're identical
- C) Mutex allows multiple access
- D) Semaphore is hardware only

<details><summary>Explanation</summary>
Mutex: Binary lock (0 or 1), ownership-based. Semaphore: Counting (allows N concurrent accesses). Semaphore(1) ≈ Mutex but without ownership.
</details>

### Q24. Process vs Thread?
- A) Thread has its own memory space
- B) Process is lighter than thread
- C) Threads share memory within a process ✅
- D) Process shares memory with other processes

### Q25. What is thrashing?
- A) Fast CPU execution
- B) Excessive paging — more time swapping than executing ✅
- C) Deadlock resolution
- D) Cache miss

<details><summary>Explanation</summary>
When a process doesn't have enough frames, constant page faults → OS spends all time swapping → system grinds to halt. Solution: Reduce degree of multiprogramming.
</details>

### Q26. Context switch involves:
- A) Saving PCB of current process and loading PCB of next process ✅
- B) Deleting current process
- C) Switching CPU cores
- D) Changing OS

### Q27. Which is a preemptive scheduling algorithm?
- A) FCFS
- B) SJF (non-preemptive)
- C) Round Robin ✅
- D) Priority (non-preemptive)

### Q28. Internal vs External Fragmentation?
- A) Internal: allocated memory > needed. External: enough total free memory but not contiguous. ✅
- B) They're the same
- C) External is worse always
- D) None

### Q29. Producer-Consumer problem is solved by:
- A) Mutex only
- B) Semaphore only
- C) Mutex + Semaphore together ✅
- D) None

<details><summary>Explanation</summary>
Mutex: protect shared buffer (mutual exclusion). Counting semaphore: track empty/full slots (synchronization).
</details>

### Q30. RAID 1 provides:
- A) Striping
- B) Mirroring (redundancy) ✅
- C) Both striping and parity
- D) Nothing useful

---

## Section 3: Computer Networks (15 Questions)

### Q31. How many layers in the OSI model?
- A) 4
- B) 5
- C) 7 ✅
- D) 6

### Q32. TCP is:
- A) Connectionless, unreliable
- B) Connection-oriented, reliable ✅
- C) Connectionless, reliable
- D) Connection-oriented, unreliable

### Q33. HTTP uses which transport protocol?
- A) UDP
- B) TCP ✅
- C) Both
- D) Neither

### Q34. DNS resolves:
- A) IP to MAC
- B) Domain name to IP address ✅
- C) Port to IP
- D) MAC to IP

### Q35. ARP resolves:
- A) Domain name to IP
- B) IP to MAC address ✅
- C) MAC to IP
- D) Port to MAC

### Q36. Default port for HTTPS?
- A) 80
- B) 8080
- C) 443 ✅
- D) 22

### Q37. Which HTTP method is NOT idempotent?
- A) GET
- B) PUT
- C) POST ✅
- D) DELETE

<details><summary>Explanation</summary>
POST creates a new resource each time. GET/PUT/DELETE produce same result regardless of how many times called.
</details>

### Q38. Hub vs Switch?
- A) Hub is smarter
- B) Switch forwards to specific port using MAC, Hub broadcasts to all ✅
- C) They're identical
- D) Hub operates at Layer 3

### Q39. Which layer handles routing?
- A) Data Link (2)
- B) Network (3) ✅
- C) Transport (4)
- D) Application (7)

### Q40. In the CAP theorem, you can have at most:
- A) 1 of 3
- B) 2 of 3 ✅
- C) All 3
- D) Depends on database

### Q41. WebSocket provides:
- A) Half-duplex communication
- B) Full-duplex communication ✅
- C) No communication
- D) Request-response only

### Q42. REST is:
- A) A protocol
- B) An architectural style ✅
- C) A database
- D) A programming language

### Q43. 401 vs 403?
- A) 401 = not authenticated, 403 = authenticated but not authorized ✅
- B) They're the same
- C) 403 = not found
- D) 401 = server error

### Q44. Subnet mask 255.255.255.0 means:
- A) 8 host bits, 24 network bits ✅
- B) 24 host bits, 8 network bits
- C) No subnetting
- D) 16 network bits

### Q45. Which protocol is connectionless?
- A) TCP
- B) UDP ✅
- C) HTTP
- D) FTP

---

## Section 4: DBMS (15 Questions)

### Q46. Which normal form removes partial dependency?
- A) 1NF
- B) 2NF ✅
- C) 3NF
- D) BCNF

### Q47. ACID — 'I' stands for?
- A) Integrity
- B) Isolation ✅
- C) Independence
- D) Integration

### Q48. Primary Key is:
- A) Can be NULL
- B) Unique but nullable
- C) NOT NULL + Unique ✅
- D) Neither unique nor NOT NULL

### Q49. Foreign Key references:
- A) Same table's primary key only
- B) Another table's primary key ✅
- C) Any column
- D) Index

### Q50. DELETE vs TRUNCATE?
- A) DELETE is faster
- B) TRUNCATE can have WHERE clause
- C) TRUNCATE is faster, can't use WHERE, minimal logging ✅
- D) They're identical

### Q51. Which join returns ALL rows from both tables?
- A) INNER JOIN
- B) LEFT JOIN
- C) RIGHT JOIN
- D) FULL OUTER JOIN ✅

### Q52. B+ Tree index is best for:
- A) Exact match only
- B) Range queries ✅
- C) Neither
- D) Hash lookups

<details><summary>Explanation</summary>
B+ Tree: All data at leaf nodes (linked list) → efficient range scans. Hash index is O(1) for exact match but useless for ranges.
</details>

### Q53. 3NF removes:
- A) Partial dependency
- B) Transitive dependency ✅
- C) Multi-valued dependency
- D) All dependencies

### Q54. How many clustered indexes per table?
- A) Unlimited
- B) 1 ✅
- C) 2
- D) Depends on DBMS

<details><summary>Explanation</summary>
Clustered index determines physical order of data on disk. You can only sort data one way → max 1 clustered index.
</details>

### Q55. Dirty Read occurs at which isolation level?
- A) Read Committed
- B) Read Uncommitted ✅
- C) Serializable
- D) Repeatable Read

### Q56. DDL stands for:
- A) Data Definition Language ✅
- B) Data Description Language
- C) Data Derivation Language
- D) Database Design Language

### Q57. VIEW is:
- A) Physical table
- B) Virtual table based on a query ✅
- C) Index
- D) Stored procedure

### Q58. Denormalization is used for:
- A) Reducing redundancy
- B) Improving write performance
- C) Improving read performance ✅
- D) Ensuring data integrity

### Q59. 2-Phase Locking guarantees:
- A) Deadlock prevention
- B) Serializability ✅
- C) Starvation freedom
- D) All of the above

<details><summary>Explanation</summary>
2PL: Growing phase (acquire locks) + Shrinking phase (release). Guarantees conflict serializability. Does NOT prevent deadlock.
</details>

### Q60. Which is NOT a NoSQL database?
- A) MongoDB
- B) PostgreSQL ✅
- C) Redis
- D) Cassandra

---

## Score Tracker

| Section | Total | Your Score | Percentage |
|---------|-------|-----------|------------|
| OOPs | 15 | ___ | __% |
| OS | 15 | ___ | __% |
| CN | 15 | ___ | __% |
| DBMS | 15 | ___ | __% |
| **Total** | **60** | ___ | __% |

> [!important] Target
> Score 80%+ (48/60) before any interview. Redo wrong ones until perfect.

---

#mcq #placement-arsenal #cs-fundamentals
