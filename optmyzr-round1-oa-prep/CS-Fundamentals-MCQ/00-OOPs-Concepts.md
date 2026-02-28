# 🏗️ OOPs Concepts — Theory + MCQs

> [!quote] "OOPs is not just theory. It's how you think about code structure."

> [!info] Glassdoor confirms OOPs questions appear in Optmyzr interviews. While the OA focus is DSA, some MCQs may include OOPs. Quick 20-minute read.

---

## 🎯 The 4 Pillars — Know These Cold

```mermaid
flowchart TD
    A["OOPs"] --> B["🔒 Encapsulation<br/>Hide data, expose interface"]
    A --> C["🎭 Abstraction<br/>Hide HOW, show WHAT"]
    A --> D["👪 Inheritance<br/>Child gets parent's stuff"]
    A --> E["🎭 Polymorphism<br/>One interface, many forms"]
    
    style B fill:#ef4444,color:#fff
    style C fill:#3b82f6,color:#fff
    style D fill:#22c55e,color:#000
    style E fill:#a855f7,color:#fff
```

---

### 🔒 Encapsulation — "Bundle data + methods, hide internals"

> [!abstract] **Definition:** Wrapping data (variables) and methods that operate on data into a single unit (class), restricting direct access to some components.

```cpp
class BankAccount {
private:
    double balance;  // 🔒 Hidden — can't access directly
    
public:
    // Controlled access via public methods
    double getBalance() { return balance; }
    
    void deposit(double amount) {
        if (amount > 0) balance += amount;  // Validation!
    }
    
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance)
            balance -= amount;
    }
};

// BankAccount acc;
// acc.balance = 1000000;  ❌ Can't access private!
// acc.deposit(1000);      ✅ Goes through validation
```

> [!tip] **Memory hook:** Encapsulation = ==Capsule== → everything inside a capsule, you only see the outer shell.

---

### 🎭 Abstraction — "Show WHAT, hide HOW"

> [!abstract] **Definition:** Hiding implementation details and showing only functionality. Think of a car — you know the steering wheel (interface), not the engine mechanics.

```cpp
// Abstract class — can't instantiate, only inherit
class Shape {
public:
    virtual double area() = 0;  // Pure virtual = MUST override
    virtual void draw() = 0;
    
    void display() {  // Concrete method — shared by all shapes
        cout << "Area: " << area() << endl;
    }
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() override { return 3.14159 * radius * radius; }
    void draw() override { cout << "Drawing circle" << endl; }
};

// Shape s;           ❌ Can't instantiate abstract class
// Circle c(5);       ✅ Can instantiate concrete class
// c.area();          ✅ Calls Circle's implementation
```

> [!warning] **Encapsulation vs Abstraction:**
> - **Encapsulation** = hiding DATA (private variables + public getters/setters)
> - **Abstraction** = hiding IMPLEMENTATION (abstract classes + interfaces)

---

### 👪 Inheritance — "Child inherits parent's properties"

```cpp
class Animal {                    // Base / Parent class
public:
    string name;
    void eat() { cout << name << " is eating" << endl; }
};

class Dog : public Animal {      // Derived / Child class
public:
    void bark() { cout << "Woof!" << endl; }
};

// Dog d;
// d.name = "Rex";  ✅ Inherited from Animal
// d.eat();         ✅ Inherited from Animal
// d.bark();        ✅ Dog's own method
```

**Types of Inheritance:**

| Type | C++ Support | Example |
|------|-------------|---------|
| Single | ✅ | A → B |
| Multilevel | ✅ | A → B → C |
| Hierarchical | ✅ | A → B, A → C |
| Multiple | ✅ (C++ only!) | A,B → C |
| Hybrid | ✅ | Combination |

> [!warning] **Java/Python don't support multiple inheritance of classes** — only interfaces/mixins. C++ does! This is a common MCQ.

---

### 🎭 Polymorphism — "One interface, many implementations"

#### Compile-time (Static) Polymorphism — **Method Overloading**

```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }    // Same name, different params
    int add(int a, int b, int c) { return a + b + c; }  // Same name, different params
};
// Resolved at COMPILE time based on argument types
```

#### Runtime (Dynamic) Polymorphism — **Method Overriding**

```cpp
class Animal {
public:
    virtual void sound() { cout << "Some sound" << endl; }  // virtual!
};

class Dog : public Animal {
public:
    void sound() override { cout << "Bark!" << endl; }  // Override
};

class Cat : public Animal {
public:
    void sound() override { cout << "Meow!" << endl; }
};

// Animal* a = new Dog();
// a->sound();  // Output: "Bark!" → decided at RUNTIME
```

> [!danger] **Overloading vs Overriding — MCQ Favorite!**
> 
> | Feature | Overloading | Overriding |
> |---------|-------------|------------|
> | When resolved | ==Compile time== | ==Runtime== |
> | Same class? | Yes | No (parent→child) |
> | Same name? | Yes | Yes |
> | Same params? | ==No (different params)== | ==Yes (same params)== |
> | `virtual` needed? | No | ==Yes== (in C++) |
> | Also called | Static polymorphism | Dynamic polymorphism |

---

## 🔑 Other Key OOPs Concepts

### Access Modifiers

| Modifier | Same Class | Derived Class | Outside |
|----------|-----------|---------------|---------|
| `public` | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |

### Constructor & Destructor

```cpp
class MyClass {
public:
    MyClass() { cout << "Constructed!" << endl; }    // Constructor
    MyClass(int x) { cout << "Parameterized: " << x << endl; }
    ~MyClass() { cout << "Destroyed!" << endl; }     // Destructor
};
```

> [!warning] **MCQ Traps:**
> - Can constructor be inherited? → ==NO==
> - Can constructor be virtual? → ==NO== (but destructors should be virtual in polymorphic classes)
> - Can we overload constructors? → ==YES== (different params)
> - Can we override constructors? → ==NO== (they're not inherited)

### `static` Keyword

```cpp
class Counter {
    static int count;  // Shared by ALL objects
public:
    Counter() { count++; }
    static int getCount() { return count; }  // Can call without object
};
int Counter::count = 0;

// Counter::getCount();  ✅ Call without creating object
```

> [!warning] **Can we override static methods?** → ==NO!== Static methods belong to the class, not the object. They get **hidden** (method hiding), not overridden.

### `virtual` and `abstract`

```cpp
class Base {
public:
    virtual void func() { }       // Virtual — CAN be overridden
    virtual void func2() = 0;     // Pure virtual — MUST be overridden
};
// If class has at least one pure virtual function → it's ABSTRACT → can't instantiate
```

### `friend` Function (C++ specific)

```cpp
class Box {
    int width;
    friend void printWidth(Box b);  // Can access private members!
};
void printWidth(Box b) {
    cout << b.width;  // ✅ Allowed because it's a friend
}
```

---

## 🧩 OOPs MCQ Practice (20 Questions)

### Q1. Which is NOT a pillar of OOPs?
a) Encapsulation  b) Compilation  c) Inheritance  d) Polymorphism
> [!example]- **Answer**
> **b) Compilation** — not an OOPs concept.

### Q2. Runtime polymorphism is achieved through:
> [!example]- **Answer**
> **Method overriding** (using virtual functions and inheritance).

### Q3. Can we create an object of an abstract class?
> [!example]- **Answer**
> **No.** Abstract class has at least one pure virtual function → can't instantiate.
> But you CAN have pointers/references to abstract class (for polymorphism).

### Q4. What is the output?
```cpp
class A { public: virtual void show() { cout << "A"; } };
class B : public A { public: void show() { cout << "B"; } };
A* ptr = new B();
ptr->show();
```
> [!example]- **Answer**
> **"B"** — `show()` is virtual, so runtime polymorphism kicks in. The object is `B`, so `B::show()` is called.

### Q5. Difference between `abstract class` and `interface`?
> [!example]- **Answer**
> | Feature | Abstract Class | Interface (C++ pure abstract) |
> |---------|---------------|------|
> | Data members | ✅ Can have | ❌ Typically no |
> | Concrete methods | ✅ Can have | ❌ All pure virtual |
> | Constructor | ✅ Can have | ❌ Cannot |
> | Multiple inheritance | ❌ (single in Java) | ✅ Can implement multiple |
> 
> In C++, interfaces are just classes with ALL pure virtual functions.

### Q6. Can constructor be `virtual`?
> [!example]- **Answer**
> **No.** Constructor is called before vtable is set up, so virtual dispatch won't work.
> But ==destructors should be virtual== in polymorphic base classes!

### Q7. What does `this` pointer refer to?
> [!example]- **Answer**
> Points to the **current object** — the object that called the member function.

### Q8. What is a copy constructor?
> [!example]- **Answer**
> Constructor that creates a new object as a copy of an existing object.
> `MyClass(const MyClass& other) { /* copy members */ }`

### Q9. What happens if destructor is NOT virtual in a polymorphic class?
> [!example]- **Answer**
> **Memory leak / undefined behavior.** Only the base class destructor runs, derived class resources won't be cleaned up.

### Q10. Can a class be both abstract and final?
> [!example]- **Answer**
> **No practical use.** If it's abstract, it must be inherited. If it's final, it can't be inherited. Contradiction!

### Q11. What is diamond problem?
> [!example]- **Answer**
> In multiple inheritance, if D inherits from B and C, both of which inherit from A, D gets two copies of A's members. Solved in C++ using **virtual inheritance**: `class B : virtual public A`.

### Q12. Which concept lets you use parent class reference for child object?
> [!example]- **Answer**
> **Polymorphism** (specifically, runtime/dynamic polymorphism via virtual functions).

### Q13. Encapsulation is implemented using:
> [!example]- **Answer**
> **Access modifiers** (private, protected, public) and **getter/setter methods**.

### Q14. What is method hiding?
> [!example]- **Answer**
> When derived class has a method with the same name as base class but it's NOT virtual. The base class method is **hidden**, not overridden. Resolved at compile time based on pointer/reference type.

### Q15. Order of constructor calls in inheritance?
```cpp
class A { A() { cout << "A"; } };
class B : public A { B() { cout << "B"; } };
class C : public B { C() { cout << "C"; } };
C obj;
```
> [!example]- **Answer**
> **"ABC"** — Base class constructor first, then derived. (Destructor order is reverse: CBA)

### Q16. `const` member function means:
> [!example]- **Answer**
> The function **cannot modify** any member variables of the object. Declared as: `void show() const { }`

### Q17. What is operator overloading?
> [!example]- **Answer**
> Giving custom meaning to operators (+, -, ==, etc.) for user-defined types. It's a form of **compile-time polymorphism**.

### Q18. Shallow copy vs Deep copy?
> [!example]- **Answer**
> - **Shallow**: Copies pointer values → both objects point to same memory (dangerous!)
> - **Deep**: Copies the actual data → each object has its own copy

### Q19. Can `private` members be accessed by derived class?
> [!example]- **Answer**
> **No.** Only `public` and `protected` members are accessible in derived classes. Private members exist in the derived object but can't be accessed directly.

### Q20. What is RTTI?
> [!example]- **Answer**
> **Runtime Type Identification** — determines object type at runtime. Uses `dynamic_cast` and `typeid` in C++.

---

> [!success] **OOPs covered. Now →** [[01-OS-CN-DBMS]]

#oops #polymorphism #inheritance #optmyzr
