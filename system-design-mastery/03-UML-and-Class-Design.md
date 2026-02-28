# 📐 UML & Class Design — Draw Systems Like a Pro

> [!quote] 🎯 Goal
> In LLD interviews, you **draw class diagrams** on a whiteboard. After this file, you'll know every UML relationship, how to read/write class diagrams, and how to go from requirements → classes.

---

## 🗺️ UML Relationships at a Glance

```mermaid
flowchart TD
    UML["📐 UML Relationships"]:::main
    
    UML --> IS["IS-A<br/>(Inheritance)"]:::blue
    UML --> IMPL["Implements<br/>(Interface)"]:::green
    UML --> HAS["HAS-A<br/>(Composition)"]:::amber
    UML --> USES["USES-A<br/>(Association)"]:::red
    
    IS --> EX["Dog extends Animal<br/>solid line + triangle ▷"]:::blue
    IMPL --> INT["Dog implements Runnable<br/>dashed line + triangle ▷"]:::green
    HAS --> COMP["Car has Engine<br/>filled diamond ◆"]:::amber
    HAS --> AGG["Team has Players<br/>empty diamond ◇"]:::amber
    USES --> ASSOC["Driver uses Car<br/>plain line"]:::red
    USES --> DEP["Report depends on Printer<br/>dashed line →"]:::red

    classDef main fill:#1e293b,color:#fff
    classDef blue fill:#3b82f620,stroke:#3b82f6,color:#fff
    classDef green fill:#22c55e20,stroke:#22c55e,color:#fff
    classDef amber fill:#f59e0b20,stroke:#f59e0b,color:#fff
    classDef red fill:#ef444420,stroke:#ef4444,color:#fff
```

---

## 📋 Relationship Cheat Sheet

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Relationship</th>
<th style="background:#1e293b;color:#fff;padding:8px">Symbol</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
<th style="background:#1e293b;color:#fff;padding:8px">Code</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><b>Inheritance</b></td>
<td>───▷ (solid + hollow triangle)</td>
<td>IS-A</td>
<td>Dog IS-A Animal</td>
<td><code>class Dog extends Animal</code></td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><b>Realization</b></td>
<td>- - -▷ (dashed + hollow triangle)</td>
<td>Implements interface</td>
<td>Dog implements Trainable</td>
<td><code>class Dog implements Trainable</code></td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>Composition</b></td>
<td>◆───── (filled diamond)</td>
<td>OWNS — dies together</td>
<td>House OWNS Rooms</td>
<td><code>class House { Room[] rooms; }</code></td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><b>Aggregation</b></td>
<td>◇───── (empty diamond)</td>
<td>HAS — can exist independently</td>
<td>Team has Players</td>
<td><code>class Team { Player[] players; }</code></td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><b>Association</b></td>
<td>────── (plain line)</td>
<td>USES / knows about</td>
<td>Driver uses Car</td>
<td><code>class Driver { Car car; }</code></td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px"><b>Dependency</b></td>
<td>- - - → (dashed arrow)</td>
<td>DEPENDS ON temporarily</td>
<td>Report uses Printer</td>
<td><code>void print(Printer p) { ... }</code></td>
</tr>
</table>

---

## ⚡ Composition vs Aggregation — The Key Difference

> [!info] 🗣️ Interview Answer
> "Both are HAS-A relationships. The difference is **lifetime dependence**:
> - **Composition** (filled ◆) — if the parent dies, children die too. A House owns its Rooms — destroy the house, rooms are gone.
> - **Aggregation** (empty ◇) — children can exist independently. A Team has Players — dissolve the team, players still exist."

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#f59e0b20;padding:8px">Composition (◆)</th>
<th style="background:#3b82f620;padding:8px">Aggregation (◇)</th>
</tr>
<tr>
<td style="padding:8px"><b>Lifetime</b></td>
<td>Part dies with whole</td>
<td>Part survives independently</td>
</tr>
<tr>
<td style="padding:8px"><b>Ownership</b></td>
<td>Strong (exclusive)</td>
<td>Weak (shared possible)</td>
</tr>
<tr>
<td style="padding:8px"><b>Example 1</b></td>
<td>Car ◆ Engine</td>
<td>Library ◇ Books</td>
</tr>
<tr>
<td style="padding:8px"><b>Example 2</b></td>
<td>Order ◆ OrderItems</td>
<td>University ◇ Professors</td>
</tr>
<tr>
<td style="padding:8px"><b>In Code</b></td>
<td>Part created INSIDE the class</td>
<td>Part passed IN from outside</td>
</tr>
</table>

> [!example]+ 💻 Code Comparison
> ```java
> // COMPOSITION — Engine created inside Car, dies with Car
> class Car {
>     private Engine engine = new Engine();  // Created internally
>     // When Car is garbage collected, Engine dies too
> }
> 
> // AGGREGATION — Players passed in, exist independently
> class Team {
>     private List<Player> players;  // Reference only
>     
>     Team(List<Player> players) {
>         this.players = players;  // Players exist outside Team
>     }
>     // If Team is dissolved, players still exist
> }
> ```

---

## 📐 The UML Class Box

Every class in UML is drawn as a box with 3 sections:

```
┌──────────────────────────────┐
│         ClassName            │  ← Name (bold, centered)
├──────────────────────────────┤
│ - name: String               │  ← Attributes (fields)
│ - age: int                   │     - = private
│ # id: long                   │     # = protected
│ + email: String              │     + = public
├──────────────────────────────┤
│ + getName(): String          │  ← Methods
│ + setName(n: String): void   │
│ - validate(): boolean        │
│ + {static} getInstance()     │  ← static method
│ + {abstract} calculate()     │  ← abstract method
└──────────────────────────────┘
```

### Visibility Symbols

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Symbol</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">Java</th>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px;font-size:1.2em;text-align:center"><b>+</b></td>
<td>Public</td>
<td><code>public</code></td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px;font-size:1.2em;text-align:center"><b>-</b></td>
<td>Private</td>
<td><code>private</code></td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px;font-size:1.2em;text-align:center"><b>#</b></td>
<td>Protected</td>
<td><code>protected</code></td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px;font-size:1.2em;text-align:center"><b>~</b></td>
<td>Package-private</td>
<td>(default — no modifier)</td>
</tr>
</table>

---

## 🎯 Mermaid Class Diagrams (What You'll Use in Obsidian)

### Example: E-Commerce

```mermaid
classDiagram
    class User {
        -String name
        -String email
        -String password
        +register()
        +login()
        +getOrders() List~Order~
    }
    
    class Order {
        -int orderId
        -Date orderDate
        -OrderStatus status
        -double totalAmount
        +calculateTotal() double
        +cancel()
    }
    
    class OrderItem {
        -Product product
        -int quantity
        -double price
        +getSubtotal() double
    }
    
    class Product {
        -int productId
        -String name
        -double price
        -int stock
        +updateStock(qty)
    }
    
    class Payment {
        <<interface>>
        +pay(amount) boolean
        +refund() boolean
    }
    
    class CreditCardPayment {
        -String cardNumber
        +pay(amount) boolean
        +refund() boolean
    }
    
    class UPIPayment {
        -String upiId
        +pay(amount) boolean
        +refund() boolean
    }
    
    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
        CANCELLED
    }
    
    User "1" --> "*" Order : places
    Order "1" *-- "1..*" OrderItem : contains
    OrderItem --> Product : references
    Order --> Payment : uses
    Payment <|.. CreditCardPayment
    Payment <|.. UPIPayment
    Order --> OrderStatus
```

---

## 🔄 Sequence Diagram — How Objects Interact

Sequence diagrams show the **flow of method calls** over time. Critical for LLD interviews when they ask "walk me through the flow."

### Example: User Places an Order

```mermaid
sequenceDiagram
    actor User
    participant OS as OrderService
    participant INV as InventoryService
    participant PAY as PaymentService
    participant NOT as NotificationService
    
    User->>+OS: placeOrder(cart, paymentInfo)
    OS->>+INV: checkStock(items)
    INV-->>-OS: stockAvailable ✅
    
    OS->>OS: calculateTotal()
    
    OS->>+PAY: processPayment(amount)
    PAY-->>-OS: paymentSuccess ✅
    
    OS->>+INV: reduceStock(items)
    INV-->>-OS: updated ✅
    
    OS->>+NOT: sendConfirmation(orderId)
    NOT-->>-OS: sent ✅
    
    OS-->>-User: Order Confirmed! 🎉
```

---

## 🧩 Requirements → Class Design Process

> [!info] 🗣️ Interview Answer
> "When designing a low-level system, I follow these steps:
> 1. **Identify nouns** in requirements → these become **classes**
> 2. **Identify verbs** → these become **methods**
> 3. **Identify relationships** → IS-A, HAS-A, USES
> 4. **Apply design patterns** where appropriate
> 5. **Draw the class diagram**, then walk through a use case with a sequence diagram"

### Step-by-Step Example: Library Management

> [!example]+ 📝 Requirements
> "Design a system where **members** can **borrow** and **return** **books** from a **library**. Each book has an **ISBN**, **title**, and **author**. Members have a **name** and **membership ID**. A member can borrow max **5 books** at a time. The system should track which books are **available** or **borrowed**."

> [!tip]+ Step 1: Extract Nouns → Classes
> <table>
> <tr><th style="background:#1e293b;color:#fff;padding:8px">Noun</th><th style="background:#1e293b;color:#fff;padding:8px">Class?</th><th style="background:#1e293b;color:#fff;padding:8px">Why</th></tr>
> <tr><td style="background:#22c55e20;padding:8px">Library</td><td>✅ Class</td><td>Main system/container</td></tr>
> <tr><td style="background:#22c55e20;padding:8px">Member</td><td>✅ Class</td><td>Has attributes + behavior</td></tr>
> <tr><td style="background:#22c55e20;padding:8px">Book</td><td>✅ Class</td><td>Core entity with attributes</td></tr>
> <tr><td style="background:#f59e0b20;padding:8px">ISBN, title, author</td><td>Attributes of Book</td><td>Simple values, not standalone objects</td></tr>
> <tr><td style="background:#3b82f620;padding:8px">BookStatus (available/borrowed)</td><td>✅ Enum</td><td>Fixed set of states</td></tr>
> </table>

> [!tip]+ Step 2: Extract Verbs → Methods
> <table>
> <tr><th style="background:#1e293b;color:#fff;padding:8px">Verb</th><th style="background:#1e293b;color:#fff;padding:8px">Method</th><th style="background:#1e293b;color:#fff;padding:8px">Belongs to</th></tr>
> <tr><td style="padding:8px">borrow</td><td><code>borrowBook(Book)</code></td><td>Library / Member</td></tr>
> <tr><td style="padding:8px">return</td><td><code>returnBook(Book)</code></td><td>Library / Member</td></tr>
> <tr><td style="padding:8px">track availability</td><td><code>isAvailable()</code></td><td>Book</td></tr>
> <tr><td style="padding:8px">search</td><td><code>searchByTitle(String)</code></td><td>Library</td></tr>
> </table>

> [!tip]+ Step 3: Draw Class Diagram
> ```mermaid
> classDiagram
>     class Library {
>         -String name
>         -List~Book~ books
>         -List~Member~ members
>         +addBook(Book)
>         +searchByTitle(String) List~Book~
>         +searchByAuthor(String) List~Book~
>     }
>     
>     class Book {
>         -String isbn
>         -String title
>         -String author
>         -BookStatus status
>         +isAvailable() boolean
>         +setStatus(BookStatus)
>     }
>     
>     class Member {
>         -String memberId
>         -String name
>         -List~Book~ borrowedBooks
>         +borrowBook(Book) boolean
>         +returnBook(Book) boolean
>         +getBorrowCount() int
>     }
>     
>     class BookStatus {
>         <<enumeration>>
>         AVAILABLE
>         BORROWED
>         RESERVED
>         LOST
>     }
>     
>     Library "1" *-- "*" Book : contains
>     Library "1" o-- "*" Member : has
>     Member "1" --> "0..5" Book : borrows
>     Book --> BookStatus
> ```

> [!tip]+ Step 4: Verify with Sequence Diagram
> ```mermaid
> sequenceDiagram
>     actor M as Member
>     participant L as Library
>     participant B as Book
>     
>     M->>+L: borrowBook(isbn)
>     L->>L: findBook(isbn)
>     L->>+B: isAvailable()
>     B-->>-L: true ✅
>     L->>M: getBorrowCount()
>     Note over L: count < 5? ✅
>     L->>B: setStatus(BORROWED)
>     L->>M: add to borrowedBooks
>     L-->>-M: Borrowed successfully! 📚
> ```

---

## 🎯 Multiplicity Notation

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Notation</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px;font-weight:bold">1</td>
<td>Exactly one</td>
<td>Order has 1 User</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px;font-weight:bold">0..1</td>
<td>Zero or one</td>
<td>User has 0..1 Address (optional)</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px;font-weight:bold">*</td>
<td>Zero or more</td>
<td>User has * Orders</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px;font-weight:bold">1..*</td>
<td>One or more</td>
<td>Order has 1..* OrderItems</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px;font-weight:bold">0..5</td>
<td>Zero to five</td>
<td>Member borrows 0..5 Books</td>
</tr>
</table>

---

## 🏁 Self-Test

| # | Can you... | ⬜ |
|---|-----------|:-:|
| 1 | List all 6 UML relationships with their symbols | ⬜ |
| 2 | Explain Composition vs Aggregation with examples | ⬜ |
| 3 | Draw a complete class box with visibility symbols | ⬜ |
| 4 | Convert a paragraph of requirements into a class diagram | ⬜ |
| 5 | Draw a sequence diagram for a borrow-book flow | ⬜ |
| 6 | Explain multiplicity notation (1, *, 0..1, 1..*) | ⬜ |

---

**Next →** [[04-LLD-Problem-Solutions]]

#uml #class-design #lld #system-design
