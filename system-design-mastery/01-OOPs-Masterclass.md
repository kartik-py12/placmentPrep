# 🧱 OOPs Masterclass — From Zero to Interview-Ready

> [!quote] 🎯 Goal
> You said you don't know OOPs. After this file, you'll **explain all 4 pillars + SOLID** to an interviewer like you've known it forever. Every concept has a visual + a speakable answer.

---

## 🗺️ The OOPs Mental Map

```mermaid
flowchart TD
    OOP["🧱 Object-Oriented<br/>Programming"]:::main
    
    OOP --> P1["💊 Encapsulation<br/>Data hiding"]:::blue
    OOP --> P2["🏗️ Abstraction<br/>Hide complexity"]:::green
    OOP --> P3["👨‍👦 Inheritance<br/>Reuse + hierarchy"]:::amber
    OOP --> P4["🎭 Polymorphism<br/>Many forms"]:::red
    
    P4 --> CT["Compile-Time<br/>Method Overloading"]:::purple
    P4 --> RT["Run-Time<br/>Method Overriding"]:::purple

    classDef main fill:#1e293b,color:#fff,stroke:#3b82f6,stroke-width:2px
    classDef blue fill:#3b82f620,stroke:#3b82f6,color:#fff
    classDef green fill:#22c55e20,stroke:#22c55e,color:#fff
    classDef amber fill:#f59e0b20,stroke:#f59e0b,color:#fff
    classDef red fill:#ef444420,stroke:#ef4444,color:#fff
    classDef purple fill:#8b5cf620,stroke:#8b5cf6,color:#fff
```

---

## 📋 Quick Reference Table

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Pillar</th>
<th style="background:#1e293b;color:#fff;padding:8px">One-Line</th>
<th style="background:#1e293b;color:#fff;padding:8px">Real World</th>
<th style="background:#1e293b;color:#fff;padding:8px">In Code</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">💊 Encapsulation</td>
<td>Bundle data + methods, hide internals</td>
<td>ATM — you press buttons, don't see wiring</td>
<td><code>private</code> fields + <code>public</code> getters/setters</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">🏗️ Abstraction</td>
<td>Show only what's necessary</td>
<td>Car — you use steering wheel, not engine internals</td>
<td><code>abstract class</code> / <code>interface</code></td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">👨‍👦 Inheritance</td>
<td>Child gets parent's features + adds its own</td>
<td>Dog IS-A Animal — dogs bark AND eat</td>
<td><code>class Dog extends Animal</code></td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">🎭 Polymorphism</td>
<td>Same interface, different behavior</td>
<td>Remote — same "play" button for TV, Music, etc.</td>
<td>Overloading + Overriding</td>
</tr>
</table>

---

# 1️⃣ Encapsulation — "Protect Your Data"

> [!info] 🗣️ Interview Answer
> "Encapsulation means **bundling the data and the methods that operate on that data into a single unit** (a class), and **restricting direct access** to some of the object's components. We use private fields and expose them through public getters and setters. This prevents external code from putting the object into an invalid state."

## Why It Matters

> [!danger]+ ❌ Without Encapsulation
> ```java
> class BankAccount {
>     public double balance;  // Anyone can do: account.balance = -9999
> }
> 
> account.balance = -500;  // 💥 Invalid state! No validation!
> ```

> [!success]+ ✅ With Encapsulation
> ```java
> class BankAccount {
>     private double balance;
>     
>     public double getBalance() {
>         return balance;
>     }
>     
>     public void deposit(double amount) {
>         if (amount <= 0) throw new IllegalArgumentException("Must be positive");
>         balance += amount;
>     }
>     
>     public void withdraw(double amount) {
>         if (amount > balance) throw new IllegalArgumentException("Insufficient funds");
>         balance -= amount;
>     }
> }
> // account.balance = -500;  ❌ Compiler error! Can't access private
> // account.withdraw(500);   ✅ Goes through validation
> ```

## Access Modifiers Cheat Sheet

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Modifier</th>
<th style="background:#1e293b;color:#fff;padding:8px">Same Class</th>
<th style="background:#1e293b;color:#fff;padding:8px">Same Package</th>
<th style="background:#1e293b;color:#fff;padding:8px">Subclass</th>
<th style="background:#1e293b;color:#fff;padding:8px">Everywhere</th>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><code>private</code></td>
<td style="text-align:center">✅</td>
<td style="text-align:center">❌</td>
<td style="text-align:center">❌</td>
<td style="text-align:center">❌</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px"><code>default</code> (no modifier)</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">❌</td>
<td style="text-align:center">❌</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px"><code>protected</code></td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">❌</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px"><code>public</code></td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
<td style="text-align:center">✅</td>
</tr>
</table>

> [!tip]+ 🧠 Memory Trick
> Think of it like your house:
> - `private` = Your bedroom (only you)
> - `default` = Living room (family/package)
> - `protected` = Family WhatsApp group (family + relatives/subclasses)
> - `public` = Your Instagram (everyone)

---

# 2️⃣ Abstraction — "Hide the Complexity"

> [!info] 🗣️ Interview Answer
> "Abstraction means **hiding the implementation details and showing only the functionality to the user**. We achieve it through abstract classes and interfaces. For example, when you call `list.sort()`, you don't care if it uses merge sort or quicksort internally — you just get a sorted list. That's abstraction."

## Abstraction vs Encapsulation — The #1 Confusion

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#3b82f620;padding:8px">Encapsulation</th>
<th style="background:#22c55e20;padding:8px">Abstraction</th>
</tr>
<tr>
<td style="padding:8px"><b>What</b></td>
<td>Hides <b>data</b></td>
<td>Hides <b>implementation</b></td>
</tr>
<tr>
<td style="padding:8px"><b>How</b></td>
<td>Access modifiers (private, public)</td>
<td>Abstract classes / Interfaces</td>
</tr>
<tr>
<td style="padding:8px"><b>Focus</b></td>
<td>Protecting internal state</td>
<td>Simplifying external interaction</td>
</tr>
<tr>
<td style="padding:8px"><b>Analogy</b></td>
<td>Medicine capsule — you don't see the powder</td>
<td>Car steering — you don't see the mechanism</td>
</tr>
<tr>
<td style="padding:8px"><b>Level</b></td>
<td>Object level</td>
<td>Design level</td>
</tr>
</table>

## Abstract Class vs Interface

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Feature</th>
<th style="background:#8b5cf620;padding:8px">Abstract Class</th>
<th style="background:#3b82f620;padding:8px">Interface</th>
</tr>
<tr>
<td style="padding:8px">Can have concrete methods?</td>
<td style="text-align:center">✅ Yes</td>
<td style="text-align:center">✅ (Java 8+ default methods)</td>
</tr>
<tr>
<td style="padding:8px">Can have constructors?</td>
<td style="text-align:center">✅ Yes</td>
<td style="text-align:center">❌ No</td>
</tr>
<tr>
<td style="padding:8px">Can have instance variables?</td>
<td style="text-align:center">✅ Yes</td>
<td style="text-align:center">❌ Only <code>static final</code></td>
</tr>
<tr>
<td style="padding:8px">Multiple inheritance?</td>
<td style="text-align:center">❌ Single only</td>
<td style="text-align:center">✅ Multiple interfaces</td>
</tr>
<tr>
<td style="padding:8px">When to use?</td>
<td style="padding:8px">IS-A relationship + shared code</td>
<td style="padding:8px">CAN-DO capability contract</td>
</tr>
</table>

> [!example]+ 💻 Code Example — Abstract Class
> ```java
> // Abstract class — some methods implemented, some left for children
> abstract class Shape {
>     String color;
>     
>     Shape(String color) {  // ✅ Can have constructor
>         this.color = color;
>     }
>     
>     abstract double area();  // ⬜ Must be implemented by children
>     
>     void displayColor() {   // ✅ Concrete method — shared code
>         System.out.println("Color: " + color);
>     }
> }
> 
> class Circle extends Shape {
>     double radius;
>     
>     Circle(String color, double radius) {
>         super(color);
>         this.radius = radius;
>     }
>     
>     @Override
>     double area() {
>         return Math.PI * radius * radius;  // ✅ Implemented!
>     }
> }
> ```

> [!example]+ 💻 Code Example — Interface
> ```java
> // Interface — defines a CONTRACT (what to do, not how)
> interface Flyable {
>     void fly();     // All methods are public abstract by default
>     void land();
> }
> 
> interface Swimmable {
>     void swim();
> }
> 
> // ✅ Multiple interfaces — a duck can fly AND swim!
> class Duck implements Flyable, Swimmable {
>     @Override
>     public void fly()  { System.out.println("Duck flying"); }
>     @Override
>     public void land() { System.out.println("Duck landing"); }
>     @Override
>     public void swim() { System.out.println("Duck swimming"); }
> }
> ```

> [!warning]+ 🎯 Interview Trick
> **Q:** "When would you use an abstract class over an interface?"  
> **A:** "I'd use an abstract class when I have **shared code** among related classes (like a Shape with common color logic). I'd use an interface when unrelated classes need to share a **capability** (like Flyable — both Birds and Planes can fly, but they're not related)."

---

# 3️⃣ Inheritance — "Don't Repeat Yourself"

> [!info] 🗣️ Interview Answer
> "Inheritance lets a **child class inherit properties and methods from a parent class**, promoting code reuse. Instead of writing the same code in multiple classes, we put common functionality in a parent class and extend it. It represents an IS-A relationship — a Dog IS-A Animal."

## Types of Inheritance

```mermaid
flowchart TD
    subgraph "1. Single"
        A1[Animal]:::blue --> B1[Dog]:::green
    end
    
    subgraph "2. Multilevel"
        A2[Animal]:::blue --> B2[Mammal]:::green --> C2[Dog]:::amber
    end
    
    subgraph "3. Hierarchical"
        A3[Animal]:::blue --> B3[Dog]:::green
        A3 --> C3[Cat]:::amber
    end
    
    subgraph "4. Multiple ❌ Java"
        A4["Interface A"]:::purple --> C4[Class C]:::green
        B4["Interface B"]:::purple --> C4
    end

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef purple fill:#8b5cf6,color:#fff
```

> [!danger]+ ⚠️ The Diamond Problem
> ```
>        Animal
>       /      \
>     Dog     Cat
>       \      /
>        ???
> ```
> If `Dog` and `Cat` both override `makeSound()` from `Animal`, and a class inherits from both — which version gets called? **That's the Diamond Problem.**
> 
> **Java's solution:** No multiple class inheritance. Use **interfaces** instead.

## Full Code Example

> [!example]+ 💻 Inheritance in Action
> ```java
> class Animal {
>     String name;
>     
>     Animal(String name) {
>         this.name = name;
>     }
>     
>     void eat() {
>         System.out.println(name + " is eating");
>     }
>     
>     void sleep() {
>         System.out.println(name + " is sleeping");
>     }
> }
> 
> class Dog extends Animal {
>     String breed;
>     
>     Dog(String name, String breed) {
>         super(name);       // ✅ Call parent constructor
>         this.breed = breed;
>     }
>     
>     void bark() {          // ✅ Dog's own method
>         System.out.println(name + " says Woof!");
>     }
>     
>     @Override
>     void eat() {           // ✅ Override parent method
>         System.out.println(name + " eats dog food");
>     }
> }
> 
> // Usage:
> Dog d = new Dog("Rex", "German Shepherd");
> d.eat();   // "Rex eats dog food"  (overridden)
> d.sleep(); // "Rex is sleeping"    (inherited from Animal)
> d.bark();  // "Rex says Woof!"     (Dog's own)
> ```

## `super` Keyword Cheat Sheet

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Usage</th>
<th style="background:#1e293b;color:#fff;padding:8px">Syntax</th>
<th style="background:#1e293b;color:#fff;padding:8px">Purpose</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Call parent constructor</td>
<td><code>super(args)</code></td>
<td>Must be first line in child constructor</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Call parent method</td>
<td><code>super.methodName()</code></td>
<td>When you override but still want parent logic</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Access parent field</td>
<td><code>super.fieldName</code></td>
<td>When child has a field with same name</td>
</tr>
</table>

## IS-A vs HAS-A (Inheritance vs Composition)

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Relationship</th>
<th style="background:#3b82f620;padding:8px">Inheritance (IS-A)</th>
<th style="background:#22c55e20;padding:8px">Composition (HAS-A)</th>
</tr>
<tr>
<td style="padding:8px"><b>Example</b></td>
<td>Dog IS-A Animal</td>
<td>Car HAS-A Engine</td>
</tr>
<tr>
<td style="padding:8px"><b>How</b></td>
<td><code>extends</code></td>
<td>Object as a field</td>
</tr>
<tr>
<td style="padding:8px"><b>Coupling</b></td>
<td>Tight — child depends on parent</td>
<td>Loose — can swap components</td>
</tr>
<tr>
<td style="padding:8px"><b>Flexibility</b></td>
<td>Less — locked into hierarchy</td>
<td>More — mix and match</td>
</tr>
<tr>
<td style="padding:8px"><b>Guideline</b></td>
<td colspan="2" style="text-align:center"><b>🏆 Prefer composition over inheritance!</b></td>
</tr>
</table>

> [!warning]+ 🗣️ Interview Bonus
> **Q:** "When would you prefer composition over inheritance?"  
> **A:** "Almost always — composition gives you more flexibility. I use inheritance only when there's a clear IS-A relationship AND the child truly is a specialized version of the parent. For HAS-A relationships like 'Car has Engine', composition is the right choice because you can swap engines without changing the Car class."

---

# 4️⃣ Polymorphism — "Many Forms"

> [!info] 🗣️ Interview Answer
> "Polymorphism means **one interface, multiple implementations**. The same method call behaves differently based on the object. There are two types: **Compile-time** (method overloading — same name, different parameters) and **Run-time** (method overriding — child class provides its own version of parent's method). The JVM decides which method to call at runtime based on the actual object type."

## The Two Types

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Aspect</th>
<th style="background:#3b82f620;padding:8px">Compile-Time (Overloading)</th>
<th style="background:#ef444420;padding:8px">Run-Time (Overriding)</th>
</tr>
<tr>
<td style="padding:8px"><b>When decided?</b></td>
<td>At compile time</td>
<td>At runtime</td>
</tr>
<tr>
<td style="padding:8px"><b>How?</b></td>
<td>Same name, <b>different parameters</b></td>
<td>Same name, same parameters, <b>different class</b></td>
</tr>
<tr>
<td style="padding:8px"><b>Keyword</b></td>
<td>No special keyword</td>
<td><code>@Override</code> annotation</td>
</tr>
<tr>
<td style="padding:8px"><b>Example</b></td>
<td><code>add(int,int)</code> vs <code>add(double,double)</code></td>
<td>Dog's <code>makeSound()</code> vs Cat's <code>makeSound()</code></td>
</tr>
<tr>
<td style="padding:8px"><b>Also called</b></td>
<td>Static polymorphism</td>
<td>Dynamic polymorphism / Dynamic dispatch</td>
</tr>
</table>

### Compile-Time: Method Overloading

> [!example]+ 💻 Overloading Example
> ```java
> class Calculator {
>     // Same name "add" — different parameter types/count
>     int add(int a, int b) {
>         return a + b;
>     }
>     
>     double add(double a, double b) {  // Different type
>         return a + b;
>     }
>     
>     int add(int a, int b, int c) {    // Different count
>         return a + b + c;
>     }
> }
> 
> Calculator calc = new Calculator();
> calc.add(2, 3);        // Calls add(int, int) → 5
> calc.add(2.5, 3.5);    // Calls add(double, double) → 6.0
> calc.add(1, 2, 3);     // Calls add(int, int, int) → 6
> ```

> [!danger]+ ⚠️ Overloading Rules
> - ✅ Can differ: parameter **type**, **count**, **order**
> - ❌ Cannot differ: **only return type** (won't compile!)
> - `int add(int a)` and `double add(int a)` → ❌ NOT valid overloading

### Run-Time: Method Overriding

> [!example]+ 💻 Overriding + Dynamic Dispatch
> ```java
> class Animal {
>     void makeSound() {
>         System.out.println("Some generic sound");
>     }
> }
> 
> class Dog extends Animal {
>     @Override
>     void makeSound() {
>         System.out.println("Woof!");  // Dog's version
>     }
> }
> 
> class Cat extends Animal {
>     @Override
>     void makeSound() {
>         System.out.println("Meow!");  // Cat's version
>     }
> }
> 
> // 🔥 THE MAGIC — Parent reference, child object
> Animal myAnimal;
> 
> myAnimal = new Dog();
> myAnimal.makeSound();  // Output: "Woof!" — Dog's version called!
> 
> myAnimal = new Cat();
> myAnimal.makeSound();  // Output: "Meow!" — Cat's version called!
> 
> // ✅ Same reference type (Animal), different behavior at RUNTIME
> // This is dynamic dispatch — JVM checks actual object type
> ```

> [!tip]+ 🧠 The "Parent ref = Child object" Pattern
> ```java
> Animal a = new Dog();  // ✅ Valid — Dog IS-A Animal
> Dog d = new Animal();  // ❌ Invalid — Animal is NOT necessarily a Dog
> ```
> This pattern is used EVERYWHERE in real code:
> - `List<String> list = new ArrayList<>();`
> - `Map<K,V> map = new HashMap<>();`
> - Program to an **interface**, not an implementation!

### Overriding Rules

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Rule</th>
<th style="background:#1e293b;color:#fff;padding:8px">What</th>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">✅ Same signature</td>
<td>Method name, parameters must match exactly</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">✅ Same or covariant return</td>
<td>Can return a subtype (Parent returns Animal, Child can return Dog)</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">❌ Can't override:</td>
<td><code>static</code>, <code>final</code>, <code>private</code> methods</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">⚠️ Access</td>
<td>Child can have <b>equal or wider</b> access (not narrower)</td>
</tr>
</table>

---

# 5️⃣ SOLID Principles — "How to Write Code That Doesn't Rot"

> [!info] 🗣️ Interview Answer
> "SOLID is a set of 5 design principles that help us write **maintainable, extensible, and loosely-coupled** code. They guide how we structure our classes and their relationships."

## The SOLID Table

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Letter</th>
<th style="background:#1e293b;color:#fff;padding:8px">Principle</th>
<th style="background:#1e293b;color:#fff;padding:8px">One-Line</th>
<th style="background:#1e293b;color:#fff;padding:8px">Violation Smell</th>
</tr>
<tr>
<td style="background:#ef444420;padding:8px;font-weight:bold;font-size:1.2em">S</td>
<td>Single Responsibility</td>
<td>A class should have only <b>one reason to change</b></td>
<td>God class doing everything</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px;font-weight:bold;font-size:1.2em">O</td>
<td>Open/Closed</td>
<td><b>Open for extension, closed for modification</b></td>
<td>Adding new features by editing existing code</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px;font-weight:bold;font-size:1.2em">L</td>
<td>Liskov Substitution</td>
<td>Child should be <b>substitutable</b> for parent without breaking</td>
<td>Square extending Rectangle breaks area logic</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px;font-weight:bold;font-size:1.2em">I</td>
<td>Interface Segregation</td>
<td>Don't force classes to implement <b>methods they don't use</b></td>
<td>Fat interfaces with 20 methods</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px;font-weight:bold;font-size:1.2em">D</td>
<td>Dependency Inversion</td>
<td>Depend on <b>abstractions</b>, not concrete implementations</td>
<td>Directly instantiating dependencies with <code>new</code></td>
</tr>
</table>

---

## S — Single Responsibility Principle (SRP)

> [!info] 🗣️ Interview Answer
> "A class should have only one reason to change. If a class handles user authentication AND sends emails AND logs data, that's three reasons to change. I'd split it into three focused classes."

> [!danger]+ ❌ Violating SRP
> ```java
> class UserService {
>     void registerUser(User user) { /* DB logic */ }
>     void sendWelcomeEmail(User user) { /* Email logic */ }
>     void generateReport(User user) { /* PDF logic */ }
>     void logActivity(String msg) { /* File I/O logic */ }
>     // 💥 4 different responsibilities! If email format changes,
>     //    why modify the same class that handles registration?
> }
> ```

> [!success]+ ✅ Following SRP
> ```java
> class UserRepository {
>     void save(User user) { /* Only DB operations */ }
> }
> 
> class EmailService {
>     void sendWelcomeEmail(User user) { /* Only email */ }
> }
> 
> class ReportGenerator {
>     void generateUserReport(User user) { /* Only reports */ }
> }
> 
> class ActivityLogger {
>     void log(String msg) { /* Only logging */ }
> }
> 
> class UserRegistrationService {
>     private UserRepository repo;
>     private EmailService email;
>     
>     void register(User user) {
>         repo.save(user);           // Delegates to focused classes
>         email.sendWelcomeEmail(user);
>     }
> }
> ```

---

## O — Open/Closed Principle (OCP)

> [!info] 🗣️ Interview Answer
> "A class should be open for extension but closed for modification. Instead of modifying existing code to add features, I should be able to extend behavior through inheritance or composition. This prevents introducing bugs in working code."

> [!danger]+ ❌ Violating OCP
> ```java
> class PaymentProcessor {
>     void processPayment(String type, double amount) {
>         if (type.equals("CREDIT_CARD")) {
>             // credit card logic
>         } else if (type.equals("PAYPAL")) {
>             // paypal logic
>         } else if (type.equals("UPI")) {
>             // 💥 Had to MODIFY this class to add UPI!
>             // What if we break credit card logic accidentally?
>         }
>     }
> }
> ```

> [!success]+ ✅ Following OCP
> ```java
> interface PaymentMethod {
>     void pay(double amount);
> }
> 
> class CreditCardPayment implements PaymentMethod {
>     @Override
>     public void pay(double amount) { /* credit card logic */ }
> }
> 
> class PaypalPayment implements PaymentMethod {
>     @Override
>     public void pay(double amount) { /* paypal logic */ }
> }
> 
> class UPIPayment implements PaymentMethod {  // ✅ Just ADD a new class!
>     @Override
>     public void pay(double amount) { /* UPI logic */ }
> }
> 
> class PaymentProcessor {
>     void processPayment(PaymentMethod method, double amount) {
>         method.pay(amount);  // ✅ No modification needed!
>     }
> }
> ```

---

## L — Liskov Substitution Principle (LSP)

> [!info] 🗣️ Interview Answer
> "If class B is a subclass of class A, then we should be able to replace A with B without breaking the program's correctness. The classic violation is Square extending Rectangle — if you set width of a Square, height also changes, which breaks code expecting Rectangle behavior."

> [!danger]+ ❌ Classic Violation: Square extends Rectangle
> ```java
> class Rectangle {
>     protected int width, height;
>     
>     void setWidth(int w)  { this.width = w; }
>     void setHeight(int h) { this.height = h; }
>     int area() { return width * height; }
> }
> 
> class Square extends Rectangle {
>     @Override
>     void setWidth(int w) {
>         this.width = w;
>         this.height = w;  // Must keep square! 
>     }
>     @Override
>     void setHeight(int h) {
>         this.width = h;
>         this.height = h;
>     }
> }
> 
> // 💥 LSP Violation:
> Rectangle r = new Square();
> r.setWidth(5);
> r.setHeight(3);
> System.out.println(r.area());  // Expected: 15, Got: 9! 
> // Square changed both dimensions when setHeight was called
> ```

> [!success]+ ✅ Fix: Use an Interface
> ```java
> interface Shape {
>     int area();
> }
> 
> class Rectangle implements Shape {
>     int width, height;
>     Rectangle(int w, int h) { this.width = w; this.height = h; }
>     public int area() { return width * height; }
> }
> 
> class Square implements Shape {
>     int side;
>     Square(int s) { this.side = s; }
>     public int area() { return side * side; }
> }
> // ✅ No broken behavior — both implement Shape correctly
> ```

---

## I — Interface Segregation Principle (ISP)

> [!info] 🗣️ Interview Answer
> "Clients should not be forced to depend on interfaces they don't use. Instead of one fat interface with many methods, I split it into smaller, focused interfaces. This way, each class only implements what it actually needs."

> [!danger]+ ❌ Fat Interface
> ```java
> interface Worker {
>     void work();
>     void eat();
>     void sleep();
>     void attendMeeting();
> }
> 
> class Robot implements Worker {
>     public void work() { /* OK */ }
>     public void eat()  { /* 💥 Robots don't eat! */ }
>     public void sleep() { /* 💥 Robots don't sleep! */ }
>     public void attendMeeting() { /* 💥 Robots don't attend meetings! */ }
> }
> ```

> [!success]+ ✅ Segregated Interfaces
> ```java
> interface Workable {
>     void work();
> }
> 
> interface Eatable {
>     void eat();
> }
> 
> interface Sleepable {
>     void sleep();
> }
> 
> class Human implements Workable, Eatable, Sleepable {
>     public void work()  { /* ✅ */ }
>     public void eat()   { /* ✅ */ }
>     public void sleep() { /* ✅ */ }
> }
> 
> class Robot implements Workable {  // ✅ Only implements what it can do!
>     public void work() { /* ✅ */ }
> }
> ```

---

## D — Dependency Inversion Principle (DIP)

> [!info] 🗣️ Interview Answer
> "High-level modules should not depend on low-level modules. Both should depend on abstractions. Instead of a class directly creating its dependencies with `new`, I inject them through the constructor — this makes the code testable and flexible."

> [!danger]+ ❌ Direct Dependency
> ```java
> class NotificationService {
>     private EmailSender emailSender = new EmailSender();  // 💥 Hardcoded!
>     
>     void notifyUser(String msg) {
>         emailSender.send(msg);
>         // What if we want SMS instead? Must modify this class!
>     }
> }
> ```

> [!success]+ ✅ Depending on Abstraction
> ```java
> interface MessageSender {
>     void send(String msg);
> }
> 
> class EmailSender implements MessageSender {
>     public void send(String msg) { /* email logic */ }
> }
> 
> class SMSSender implements MessageSender {
>     public void send(String msg) { /* SMS logic */ }
> }
> 
> class NotificationService {
>     private MessageSender sender;  // ✅ Depends on abstraction!
>     
>     NotificationService(MessageSender sender) {  // ✅ Injected!
>         this.sender = sender;
>     }
>     
>     void notifyUser(String msg) {
>         sender.send(msg);  // Works with ANY sender
>     }
> }
> 
> // Usage — swap implementations without changing NotificationService:
> new NotificationService(new EmailSender());
> new NotificationService(new SMSSender());
> ```

---

# 6️⃣ Other Key OOPs Concepts

## `static` Keyword

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Context</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
<th style="background:#1e293b;color:#fff;padding:8px">Example</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Variable</td>
<td>Shared across ALL instances</td>
<td><code>static int count</code> — all objects share one counter</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Method</td>
<td>Belongs to class, not instance</td>
<td><code>Math.max()</code> — no need to create Math object</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Block</td>
<td>Runs once when class loads</td>
<td>Initialize static variables</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">Inner Class</td>
<td>Can be instantiated without outer instance</td>
<td><code>static class Node</code> inside LinkedList</td>
</tr>
</table>

## `final` Keyword

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Context</th>
<th style="background:#1e293b;color:#fff;padding:8px">Meaning</th>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><code>final</code> variable</td>
<td>Value can't be changed (constant)</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><code>final</code> method</td>
<td>Can't be overridden by children</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px"><code>final</code> class</td>
<td>Can't be extended (no children) — e.g., <code>String</code> class</td>
</tr>
</table>

## `this` vs `super`

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Keyword</th>
<th style="background:#3b82f620;padding:8px"><code>this</code></th>
<th style="background:#8b5cf620;padding:8px"><code>super</code></th>
</tr>
<tr>
<td style="padding:8px">Refers to</td>
<td>Current object</td>
<td>Parent class</td>
</tr>
<tr>
<td style="padding:8px">Constructor call</td>
<td><code>this(args)</code> — calls another constructor of same class</td>
<td><code>super(args)</code> — calls parent constructor</td>
</tr>
<tr>
<td style="padding:8px">Must be first line?</td>
<td>Yes (in constructor chaining)</td>
<td>Yes</td>
</tr>
</table>

---

# 7️⃣ Common OOPs Interview Questions

> [!question]+ Q1: What's the difference between a class and an object?
> **A:** "A class is a **blueprint** — it defines the structure (fields) and behavior (methods). An object is an **instance** — it's an actual entity created from that blueprint occupying memory. Like: `Dog` is a class, `myDog = new Dog("Rex")` is an object."

> [!question]+ Q2: Can you have a constructor in an abstract class?
> **A:** "Yes! Abstract classes can have constructors. They're called when a **concrete child class** is instantiated. The child's constructor calls `super()` to initialize the parent's fields."

> [!question]+ Q3: What is method hiding (static method in parent & child)?
> **A:** "When both parent and child have a static method with the same signature, the child's version **hides** (not overrides) the parent's. The method called depends on the **reference type**, not the object type — opposite of dynamic dispatch."

> [!question]+ Q4: Why is String immutable in Java?
> **A:** "Security — strings used in class loading, network connections, DB URLs shouldn't change. Thread safety — immutable objects are inherently thread-safe. Caching — Java caches strings in the String Pool for performance."

> [!question]+ Q5: What happens when constructor is private?
> **A:** "The class can't be instantiated from outside — this is used in the **Singleton pattern** where only one instance should exist, or in utility classes like `Math` where all methods are static."

---

# 🏁 Self-Test Checklist

Before moving to [[02-Design-Patterns-Handbook]], make sure you can:

| # | Question | Can you answer it? |
|---|----------|:-:|
| 1 | Explain all 4 OOPs pillars with real examples | ⬜ |
| 2 | Code an example of method overloading AND overriding | ⬜ |
| 3 | Explain abstract class vs interface (when to use each) | ⬜ |
| 4 | Explain "parent reference, child object" and dynamic dispatch | ⬜ |
| 5 | Name all 5 SOLID principles with one-line descriptions | ⬜ |
| 6 | Give a ❌ violation and ✅ fix for at least 3 SOLID principles | ⬜ |
| 7 | Explain IS-A vs HAS-A (inheritance vs composition) | ⬜ |
| 8 | Explain why we "prefer composition over inheritance" | ⬜ |

---

**Next →** [[02-Design-Patterns-Handbook]]

#oops #solid #lld #system-design
