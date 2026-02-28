# 🎨 Design Patterns Handbook — The 8 That Actually Get Asked

> [!quote] 🎯 Goal
> Know the patterns interviewers **actually ask** about. For each: what it is, when to use it, real-world analogy, class diagram, full code, and an interview-speakable answer.

---

## 🗺️ Design Patterns Map

Open [[LLD-Patterns-Map.canvas]] for the visual overview.

```mermaid
flowchart TD
    DP["🎨 Design Patterns"]:::main
    
    DP --> C["🏗️ Creational<br/>How objects are created"]:::blue
    DP --> S["🔧 Structural<br/>How objects are composed"]:::green
    DP --> B["📡 Behavioral<br/>How objects communicate"]:::amber
    
    C --> C1["Singleton"]:::blue
    C --> C2["Factory Method"]:::blue
    C --> C3["Builder"]:::blue
    
    S --> S1["Adapter"]:::green
    S --> S2["Decorator"]:::green
    
    B --> B1["Observer"]:::amber
    B --> B2["Strategy"]:::amber
    B --> B3["Command"]:::amber

    classDef main fill:#1e293b,color:#fff,stroke:#fff
    classDef blue fill:#3b82f620,stroke:#3b82f6,color:#fff
    classDef green fill:#22c55e20,stroke:#22c55e,color:#fff
    classDef amber fill:#f59e0b20,stroke:#f59e0b,color:#fff
```

---

## Quick Reference

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Pattern</th>
<th style="background:#1e293b;color:#fff;padding:8px">Type</th>
<th style="background:#1e293b;color:#fff;padding:8px">One-Line</th>
<th style="background:#1e293b;color:#fff;padding:8px">Real World</th>
<th style="background:#1e293b;color:#fff;padding:8px">Used In</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Singleton</td>
<td>Creational</td>
<td>Only ONE instance of a class</td>
<td>Earth's President (only one at a time)</td>
<td>DB connection pool, Logger, Config</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Factory</td>
<td>Creational</td>
<td>Create objects without specifying exact class</td>
<td>Pizza store — order "Veggie", get VeggiePizza object</td>
<td>Shape creator, Document parser, Payment</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Builder</td>
<td>Creational</td>
<td>Build complex objects step-by-step</td>
<td>Subway sandwich — choose bread → filling → sauce</td>
<td>Query builder, Request builder, Config</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Adapter</td>
<td>Structural</td>
<td>Make incompatible interfaces work together</td>
<td>Power adapter — US plug → EU socket</td>
<td>Legacy API wrapper, third-party integration</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Decorator</td>
<td>Structural</td>
<td>Add features dynamically without modifying class</td>
<td>Coffee + milk + sugar — each wraps the previous</td>
<td>Java I/O streams, middleware, logging</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Observer</td>
<td>Behavioral</td>
<td>When one changes, notify all subscribers</td>
<td>YouTube channel — subscribers get notified</td>
<td>Event systems, pub/sub, MVC</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Strategy</td>
<td>Behavioral</td>
<td>Swap algorithms at runtime</td>
<td>Google Maps — driving/walking/cycling routes</td>
<td>Sorting, payment, compression, auth</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Command</td>
<td>Behavioral</td>
<td>Encapsulate request as an object</td>
<td>Restaurant order slip — waiter → kitchen</td>
<td>Undo/redo, task queues, remote control</td>
</tr>
</table>

---

# 🏗️ CREATIONAL PATTERNS

---

## 1. Singleton Pattern

> [!info] 🗣️ Interview Answer
> "Singleton ensures a class has **only one instance** and provides a **global access point** to it. I use it for shared resources like database connection pools, loggers, or configuration managers where having multiple instances would cause issues."

### Class Diagram

```mermaid
classDiagram
    class Singleton {
        -static instance : Singleton
        -Singleton()
        +static getInstance() Singleton
        +doSomething()
    }
    note for Singleton "Private constructor<br/>prevents external instantiation"
```

### Implementation (Thread-Safe)

> [!example]+ 💻 Java — Thread-Safe Singleton (Bill Pugh)
> ```java
> class DatabaseConnection {
>     // 1. Private constructor — nobody else can create instances
>     private DatabaseConnection() {
>         System.out.println("DB Connection created");
>     }
>     
>     // 2. Static inner class — loaded lazily, thread-safe by JVM
>     private static class Holder {
>         private static final DatabaseConnection INSTANCE = new DatabaseConnection();
>     }
>     
>     // 3. Public access point
>     public static DatabaseConnection getInstance() {
>         return Holder.INSTANCE;
>     }
>     
>     public void query(String sql) {
>         System.out.println("Executing: " + sql);
>     }
> }
> 
> // Usage:
> DatabaseConnection db1 = DatabaseConnection.getInstance();
> DatabaseConnection db2 = DatabaseConnection.getInstance();
> System.out.println(db1 == db2);  // true — same instance!
> ```

> [!warning]+ ⚠️ Singleton Pitfalls
> - **Testing is hard** — global state makes unit tests dependent on each other
> - **Hides dependencies** — classes don't declare they need it
> - **Thread safety** — naive implementations break in multi-threaded code
> 
> **Interviewer follow-up:** "How would you make it thread-safe?"
> - Eager initialization (create on class load)
> - `synchronized` getInstance (slow)
> - Double-checked locking (complex)
> - Bill Pugh / Inner class holder (✅ best approach — shown above)

---

## 2. Factory Method Pattern

> [!info] 🗣️ Interview Answer
> "Factory Method defines an interface for creating objects but lets **subclasses decide which class to instantiate**. Instead of the client using `new ConcreteClass()` directly, they call a factory that returns the right type based on input. This follows the Open/Closed Principle — adding new types doesn't modify existing code."

### Class Diagram

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +draw()
        +area() double
    }
    
    class Circle {
        -radius : double
        +draw()
        +area() double
    }
    
    class Rectangle {
        -width : double
        -height : double
        +draw()
        +area() double
    }
    
    class ShapeFactory {
        +static createShape(type) Shape
    }
    
    Shape <|.. Circle
    Shape <|.. Rectangle
    ShapeFactory ..> Shape : creates
```

### Implementation

> [!example]+ 💻 Factory Method — Shape Example
> ```java
> // Product Interface
> interface Shape {
>     void draw();
>     double area();
> }
> 
> // Concrete Products
> class Circle implements Shape {
>     private double radius;
>     Circle(double radius) { this.radius = radius; }
>     public void draw() { System.out.println("Drawing Circle"); }
>     public double area() { return Math.PI * radius * radius; }
> }
> 
> class Rectangle implements Shape {
>     private double width, height;
>     Rectangle(double w, double h) { this.width = w; this.height = h; }
>     public void draw() { System.out.println("Drawing Rectangle"); }
>     public double area() { return width * height; }
> }
> 
> class Triangle implements Shape {
>     private double base, height;
>     Triangle(double b, double h) { this.base = b; this.height = h; }
>     public void draw() { System.out.println("Drawing Triangle"); }
>     public double area() { return 0.5 * base * height; }
> }
> 
> // Factory
> class ShapeFactory {
>     public static Shape createShape(String type) {
>         return switch (type.toLowerCase()) {
>             case "circle"    -> new Circle(5);
>             case "rectangle" -> new Rectangle(4, 6);
>             case "triangle"  -> new Triangle(3, 8);
>             default -> throw new IllegalArgumentException("Unknown: " + type);
>         };
>     }
> }
> 
> // Usage — Client never uses `new Circle()` directly!
> Shape s = ShapeFactory.createShape("circle");
> s.draw();           // "Drawing Circle"
> s.area();           // 78.53...
> ```

> [!tip]+ 🆚 Factory vs Abstract Factory
> - **Factory Method** — one factory, creates one type family
> - **Abstract Factory** — factory of factories, creates multiple related types
> - For interviews, knowing Factory Method is sufficient for 95% of questions

---

## 3. Builder Pattern

> [!info] 🗣️ Interview Answer
> "Builder lets you construct complex objects **step by step**. Instead of a constructor with 10 parameters (telescoping constructor problem), you chain readable methods. It's great when an object has many optional fields — like building an HTTP request or a query."

### When to Use

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Problem</th>
<th style="background:#1e293b;color:#fff;padding:8px">Builder Solves It</th>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Constructor with 10+ parameters</td>
<td style="background:#22c55e20;padding:8px">Chain named methods instead</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Many optional fields</td>
<td style="background:#22c55e20;padding:8px">Set only what you need</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Need immutable objects but complex setup</td>
<td style="background:#22c55e20;padding:8px">Build step-by-step, create once</td>
</tr>
</table>

### Implementation

> [!example]+ 💻 Builder — User Profile
> ```java
> class UserProfile {
>     // All fields final — immutable!
>     private final String name;       // Required
>     private final String email;      // Required
>     private final int age;           // Optional
>     private final String phone;      // Optional
>     private final String address;    // Optional
>     private final String bio;        // Optional
>     
>     private UserProfile(Builder builder) {
>         this.name = builder.name;
>         this.email = builder.email;
>         this.age = builder.age;
>         this.phone = builder.phone;
>         this.address = builder.address;
>         this.bio = builder.bio;
>     }
>     
>     // Static inner Builder class
>     static class Builder {
>         // Required
>         private final String name;
>         private final String email;
>         // Optional with defaults
>         private int age = 0;
>         private String phone = "";
>         private String address = "";
>         private String bio = "";
>         
>         Builder(String name, String email) {  // Required params in constructor
>             this.name = name;
>             this.email = email;
>         }
>         
>         Builder age(int age)         { this.age = age; return this; }
>         Builder phone(String phone)  { this.phone = phone; return this; }
>         Builder address(String addr) { this.address = addr; return this; }
>         Builder bio(String bio)      { this.bio = bio; return this; }
>         
>         UserProfile build() {
>             return new UserProfile(this);
>         }
>     }
> }
> 
> // Usage — SO clean and readable!
> UserProfile user = new UserProfile.Builder("John", "john@email.com")
>     .age(25)
>     .phone("+91-9876543210")
>     .bio("Backend developer")
>     .build();
> 
> // Only required fields:
> UserProfile minimal = new UserProfile.Builder("Jane", "jane@email.com")
>     .build();
> ```

---

# 🔧 STRUCTURAL PATTERNS

---

## 4. Adapter Pattern

> [!info] 🗣️ Interview Answer
> "Adapter makes **incompatible interfaces work together**. It acts like a translator between two interfaces. I'd use it when integrating with a third-party library whose interface doesn't match what my code expects — the adapter wraps the foreign object and exposes our expected interface."

### Visual

```mermaid
flowchart LR
    Client["🖥️ Client<br/>expects Target"]:::blue
    --> Adapter["🔌 Adapter<br/>translates calls"]:::amber
    --> Adaptee["📦 Third-Party<br/>incompatible API"]:::red
    
    classDef blue fill:#3b82f6,color:#fff
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

### Implementation

> [!example]+ 💻 Adapter — Media Player
> ```java
> // What our client expects
> interface MediaPlayer {
>     void play(String filename);
> }
> 
> // Third-party library with DIFFERENT interface
> class VLCLibrary {
>     void playVLC(String file) {
>         System.out.println("Playing VLC: " + file);
>     }
> }
> 
> class FLACLibrary {
>     void playFLAC(String file) {
>         System.out.println("Playing FLAC: " + file);
>     }
> }
> 
> // 🔌 Adapter — bridges the gap!
> class MediaAdapter implements MediaPlayer {
>     private VLCLibrary vlc;
>     private FLACLibrary flac;
>     
>     MediaAdapter(String audioType) {
>         if (audioType.equals("vlc")) vlc = new VLCLibrary();
>         if (audioType.equals("flac")) flac = new FLACLibrary();
>     }
>     
>     @Override
>     public void play(String filename) {
>         if (vlc != null) vlc.playVLC(filename);      // Translates play → playVLC
>         if (flac != null) flac.playFLAC(filename);    // Translates play → playFLAC
>     }
> }
> 
> // Client code unchanged!
> MediaPlayer player = new MediaAdapter("vlc");
> player.play("song.vlc");  // Works through adapter
> ```

---

## 5. Decorator Pattern

> [!info] 🗣️ Interview Answer
> "Decorator lets you **add new behavior to objects dynamically** by wrapping them, without modifying the original class. Each decorator wraps the previous one, like layers. Java's I/O streams use this — `new BufferedReader(new InputStreamReader(new FileInputStream(file)))` — each layer adds functionality."

### Visual — Coffee Example

```mermaid
flowchart LR
    subgraph "Wrapping layers"
        direction LR
        A["☕ SimpleCoffee<br/>cost = ₹100"]:::blue
        --> B["🥛 + Milk<br/>cost += ₹30"]:::green
        --> C["🍫 + Chocolate<br/>cost += ₹50"]:::amber
    end
    C --> D["Total: ₹180"]:::red
    
    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

### Implementation

> [!example]+ 💻 Decorator — Coffee Shop
> ```java
> // Component Interface
> interface Coffee {
>     String getDescription();
>     double getCost();
> }
> 
> // Concrete Component
> class SimpleCoffee implements Coffee {
>     public String getDescription() { return "Simple Coffee"; }
>     public double getCost() { return 100; }
> }
> 
> // Base Decorator
> abstract class CoffeeDecorator implements Coffee {
>     protected Coffee wrappedCoffee;
>     
>     CoffeeDecorator(Coffee coffee) {
>         this.wrappedCoffee = coffee;
>     }
> }
> 
> // Concrete Decorators
> class MilkDecorator extends CoffeeDecorator {
>     MilkDecorator(Coffee coffee) { super(coffee); }
>     
>     public String getDescription() {
>         return wrappedCoffee.getDescription() + " + Milk";
>     }
>     public double getCost() {
>         return wrappedCoffee.getCost() + 30;
>     }
> }
> 
> class ChocolateDecorator extends CoffeeDecorator {
>     ChocolateDecorator(Coffee coffee) { super(coffee); }
>     
>     public String getDescription() {
>         return wrappedCoffee.getDescription() + " + Chocolate";
>     }
>     public double getCost() {
>         return wrappedCoffee.getCost() + 50;
>     }
> }
> 
> // Usage — Stack decorators!
> Coffee c = new SimpleCoffee();                    // ₹100
> c = new MilkDecorator(c);                         // ₹130
> c = new ChocolateDecorator(c);                    // ₹180
> System.out.println(c.getDescription());  // "Simple Coffee + Milk + Chocolate"
> System.out.println(c.getCost());         // 180.0
> ```

> [!tip]+ 🆚 Decorator vs Inheritance
> | Inheritance | Decorator |
> |---|---|
> | Features decided at compile time | Features added at **runtime** |
> | Creates many subclasses (CoffeeWithMilk, CoffeeWithMilkAndSugar...) | Compose combinations dynamically |
> | Class explosion problem | ✅ Flexible |

---

# 📡 BEHAVIORAL PATTERNS

---

## 6. Observer Pattern

> [!info] 🗣️ Interview Answer
> "Observer defines a **one-to-many dependency** — when one object (the subject) changes state, all its dependents (observers) are notified automatically. Think YouTube: when a channel uploads a video, all subscribers get notified. It's the foundation of event-driven systems."

### Class Diagram

```mermaid
classDiagram
    class Subject {
        -observers : List~Observer~
        +subscribe(Observer)
        +unsubscribe(Observer)
        +notifyAll()
    }
    
    class Observer {
        <<interface>>
        +update(data)
    }
    
    class EmailNotifier {
        +update(data)
    }
    
    class SMSNotifier {
        +update(data)
    }
    
    Subject o-- Observer : notifies
    Observer <|.. EmailNotifier
    Observer <|.. SMSNotifier
```

### Implementation

> [!example]+ 💻 Observer — Stock Price Alerts
> ```java
> // Observer Interface
> interface StockObserver {
>     void update(String stock, double price);
> }
> 
> // Subject
> class StockMarket {
>     private Map<String, Double> stocks = new HashMap<>();
>     private List<StockObserver> observers = new ArrayList<>();
>     
>     void subscribe(StockObserver obs) {
>         observers.add(obs);
>     }
>     
>     void unsubscribe(StockObserver obs) {
>         observers.remove(obs);
>     }
>     
>     void setPrice(String stock, double price) {
>         stocks.put(stock, price);
>         notifyObservers(stock, price);  // 🔔 Alert all!
>     }
>     
>     private void notifyObservers(String stock, double price) {
>         for (StockObserver obs : observers) {
>             obs.update(stock, price);
>         }
>     }
> }
> 
> // Concrete Observers
> class MobileApp implements StockObserver {
>     @Override
>     public void update(String stock, double price) {
>         System.out.println("📱 App Alert: " + stock + " = $" + price);
>     }
> }
> 
> class EmailAlert implements StockObserver {
>     @Override
>     public void update(String stock, double price) {
>         System.out.println("📧 Email: " + stock + " changed to $" + price);
>     }
> }
> 
> // Usage:
> StockMarket market = new StockMarket();
> market.subscribe(new MobileApp());
> market.subscribe(new EmailAlert());
> 
> market.setPrice("TCS", 3500);
> // 📱 App Alert: TCS = $3500.0
> // 📧 Email: TCS changed to $3500.0
> ```

---

## 7. Strategy Pattern

> [!info] 🗣️ Interview Answer
> "Strategy lets you define a **family of algorithms, encapsulate each one, and make them interchangeable** at runtime. The client selects which strategy to use. Think Google Maps — same destination, but you can switch between driving, walking, or cycling routes. This follows the Open/Closed Principle perfectly."

### Visual

```mermaid
flowchart TD
    C["🎮 Context<br/>(PaymentService)"]:::main
    
    C --> S["📋 Strategy Interface<br/>pay(amount)"]:::blue
    
    S --> S1["💳 CreditCard<br/>Strategy"]:::green
    S --> S2["📱 UPI<br/>Strategy"]:::green
    S --> S3["🅿️ PayPal<br/>Strategy"]:::green
    
    classDef main fill:#1e293b,color:#fff
    classDef blue fill:#3b82f620,stroke:#3b82f6,color:#fff
    classDef green fill:#22c55e20,stroke:#22c55e,color:#fff
```

### Implementation

> [!example]+ 💻 Strategy — Payment System
> ```java
> // Strategy Interface
> interface PaymentStrategy {
>     void pay(double amount);
>     boolean validate();
> }
> 
> // Concrete Strategies
> class CreditCardPayment implements PaymentStrategy {
>     private String cardNumber;
>     
>     CreditCardPayment(String card) { this.cardNumber = card; }
>     
>     public boolean validate() {
>         return cardNumber.length() == 16;  // Basic validation
>     }
>     
>     public void pay(double amount) {
>         System.out.println("Paid ₹" + amount + " via Credit Card ending " 
>             + cardNumber.substring(12));
>     }
> }
> 
> class UPIPayment implements PaymentStrategy {
>     private String upiId;
>     
>     UPIPayment(String upi) { this.upiId = upi; }
>     
>     public boolean validate() {
>         return upiId.contains("@");
>     }
>     
>     public void pay(double amount) {
>         System.out.println("Paid ₹" + amount + " via UPI: " + upiId);
>     }
> }
> 
> // Context — doesn't know which strategy is used!
> class PaymentService {
>     private PaymentStrategy strategy;
>     
>     void setStrategy(PaymentStrategy strategy) {
>         this.strategy = strategy;  // ✅ Swap at runtime!
>     }
>     
>     void checkout(double amount) {
>         if (strategy == null) throw new RuntimeException("No payment method!");
>         if (!strategy.validate()) throw new RuntimeException("Invalid payment!");
>         strategy.pay(amount);
>     }
> }
> 
> // Usage — switch strategies freely!
> PaymentService service = new PaymentService();
> 
> service.setStrategy(new CreditCardPayment("1234567890123456"));
> service.checkout(999);  // "Paid ₹999.0 via Credit Card ending 3456"
> 
> service.setStrategy(new UPIPayment("user@paytm"));
> service.checkout(499);  // "Paid ₹499.0 via UPI: user@paytm"
> ```

> [!tip]+ 🆚 Strategy vs Factory
> | Strategy | Factory |
> |---|---|
> | About **behavior** — how to do something | About **creation** — what object to create |
> | Swap algorithms at runtime | Decide which class to instantiate |
> | Client knows they're switching | Client doesn't know which class is created |

---

## 8. Command Pattern

> [!info] 🗣️ Interview Answer
> "Command encapsulates a **request as an object**, letting you parameterize clients with different requests, queue them, log them, and support undo operations. Think of a restaurant: the waiter writes your order on a slip (command object) and hands it to the kitchen — the waiter doesn't cook, they just pass the command."

### Visual

```mermaid
flowchart LR
    I["👤 Invoker<br/>(Remote Control)"]:::blue
    --> CMD["📋 Command<br/>execute() / undo()"]:::amber
    --> R["🔧 Receiver<br/>(Light, Fan, etc.)"]:::green
    
    classDef blue fill:#3b82f6,color:#fff
    classDef amber fill:#f59e0b,color:#000
    classDef green fill:#22c55e,color:#000
```

### Implementation

> [!example]+ 💻 Command — Smart Home Remote
> ```java
> // Command Interface
> interface Command {
>     void execute();
>     void undo();
> }
> 
> // Receivers
> class Light {
>     private String room;
>     Light(String room) { this.room = room; }
>     void on()  { System.out.println(room + " light ON"); }
>     void off() { System.out.println(room + " light OFF"); }
> }
> 
> class Fan {
>     void on()  { System.out.println("Fan ON"); }
>     void off() { System.out.println("Fan OFF"); }
> }
> 
> // Concrete Commands
> class LightOnCommand implements Command {
>     private Light light;
>     LightOnCommand(Light l) { this.light = l; }
>     
>     public void execute() { light.on(); }
>     public void undo()    { light.off(); }  // ⟲ Reverse!
> }
> 
> class FanOnCommand implements Command {
>     private Fan fan;
>     FanOnCommand(Fan f) { this.fan = f; }
>     
>     public void execute() { fan.on(); }
>     public void undo()    { fan.off(); }
> }
> 
> // Invoker — doesn't know about receivers!
> class RemoteControl {
>     private Command[] slots = new Command[5];
>     private Stack<Command> history = new Stack<>();
>     
>     void setCommand(int slot, Command cmd) {
>         slots[slot] = cmd;
>     }
>     
>     void pressButton(int slot) {
>         if (slots[slot] != null) {
>             slots[slot].execute();
>             history.push(slots[slot]);
>         }
>     }
>     
>     void pressUndo() {
>         if (!history.isEmpty()) {
>             history.pop().undo();  // ⟲ Undo last command!
>         }
>     }
> }
> 
> // Usage:
> RemoteControl remote = new RemoteControl();
> remote.setCommand(0, new LightOnCommand(new Light("Bedroom")));
> remote.setCommand(1, new FanOnCommand(new Fan()));
> 
> remote.pressButton(0);  // "Bedroom light ON"
> remote.pressButton(1);  // "Fan ON"
> remote.pressUndo();     // "Fan OFF" ← undo last!
> remote.pressUndo();     // "Bedroom light OFF" ← undo previous!
> ```

---

# 🧭 Pattern Selection Guide

> [!question]+ 🤔 "Which pattern should I use?"

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">When you need...</th>
<th style="background:#1e293b;color:#fff;padding:8px">Use</th>
<th style="background:#1e293b;color:#fff;padding:8px">Keyword Clue</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Only one instance of something</td>
<td><b>Singleton</b></td>
<td>"global", "single", "shared resource"</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Create objects without knowing exact type</td>
<td><b>Factory</b></td>
<td>"based on type", "configurable creation"</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">Complex object with many optional params</td>
<td><b>Builder</b></td>
<td>"step by step", "optional fields", "fluent API"</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Make old code work with new interface</td>
<td><b>Adapter</b></td>
<td>"wrapper", "third-party", "legacy"</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">Add features without modifying original</td>
<td><b>Decorator</b></td>
<td>"wrap", "add behavior", "layers"</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Notify multiple objects about changes</td>
<td><b>Observer</b></td>
<td>"event", "subscribe", "notify", "listener"</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Swap algorithms dynamically</td>
<td><b>Strategy</b></td>
<td>"different ways to", "interchangeable", "policy"</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Queue/undo operations</td>
<td><b>Command</b></td>
<td>"undo", "queue", "log", "macro"</td>
</tr>
</table>

---

# 🏁 Self-Test

| # | Question | ⬜ |
|---|----------|:-:|
| 1 | Explain Singleton — why thread safety matters | ⬜ |
| 2 | Factory vs Builder — when to use which? | ⬜ |
| 3 | Draw Observer pattern's class diagram | ⬜ |
| 4 | Strategy vs Command — what's the difference? | ⬜ |
| 5 | Give a real-world use case for each pattern | ⬜ |
| 6 | Which SOLID principle does Factory follow? | ⬜ |
| 7 | Which SOLID principle does Strategy follow? | ⬜ |
| 8 | Implement any 3 patterns from memory | ⬜ |

---

**Next →** [[03-UML-and-Class-Design]]

#design-patterns #lld #system-design
