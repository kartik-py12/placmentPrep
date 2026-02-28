# 🏗️ LLD Problem Solutions — 5 Complete Designs

> [!quote] 🎯 Goal
> These are the **most frequently asked** LLD problems. Each has: requirements, class diagram, full code, and an interview walkthrough. Practice drawing these on paper — that's exactly what they'll ask you to do.

---

## 📋 Problems Covered

| # | Problem | Difficulty | Patterns Used | Frequency |
|---|---------|:---:|---|:---:|
| 1 | 🅿️ Parking Lot | ⭐⭐ | Strategy, Factory, Singleton | 🔥🔥🔥 |
| 2 | 🎬 BookMyShow | ⭐⭐⭐ | Observer, Strategy, Singleton | 🔥🔥🔥 |
| 3 | 🛗 Elevator System | ⭐⭐⭐ | Strategy, State, Observer | 🔥🔥 |
| 4 | ❌⭕ Tic-Tac-Toe | ⭐⭐ | Factory, Strategy | 🔥🔥 |
| 5 | 💰 Splitwise | ⭐⭐⭐ | Strategy, Observer | 🔥🔥 |

---

# 🅿️ Problem 1: Parking Lot Design

## Requirements

> [!note]+ 📝 What the interviewer says
> "Design a parking lot system that:
> - Has multiple **floors**, each with parking **spots**
> - Supports different vehicle types: **Car, Bike, Truck**
> - Different spot sizes: **Small** (bike), **Medium** (car), **Large** (truck)
> - Can **park** a vehicle and **unpark** it
> - **Ticket** issued on entry with timestamp
> - **Payment** calculated based on duration
> - Should show **availability** per floor"

## Step 1: Identify Classes

<table>
<tr>
<th style="background:#1e293b;color:#fff;padding:8px">Noun → Class</th>
<th style="background:#1e293b;color:#fff;padding:8px">Key Attributes</th>
<th style="background:#1e293b;color:#fff;padding:8px">Key Methods</th>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">ParkingLot</td>
<td>floors, name</td>
<td>parkVehicle(), unparkVehicle()</td>
</tr>
<tr>
<td style="background:#3b82f620;padding:8px">ParkingFloor</td>
<td>floorNumber, spots</td>
<td>findAvailableSpot(), getAvailability()</td>
</tr>
<tr>
<td style="background:#22c55e20;padding:8px">ParkingSpot</td>
<td>spotId, type, isOccupied</td>
<td>park(), unpark()</td>
</tr>
<tr>
<td style="background:#f59e0b20;padding:8px">Vehicle (abstract)</td>
<td>licensePlate, type</td>
<td>getType()</td>
</tr>
<tr>
<td style="background:#8b5cf620;padding:8px">Ticket</td>
<td>ticketId, vehicle, spot, entryTime</td>
<td>calculateFee()</td>
</tr>
<tr>
<td style="background:#ef444420;padding:8px">Payment</td>
<td>amount, method</td>
<td>pay()</td>
</tr>
</table>

## Step 2: Class Diagram

```mermaid
classDiagram
    class ParkingLot {
        -String name
        -List~ParkingFloor~ floors
        -static ParkingLot instance
        +static getInstance() ParkingLot
        +parkVehicle(Vehicle) Ticket
        +unparkVehicle(Ticket) Payment
        +getAvailability() Map
    }
    
    class ParkingFloor {
        -int floorNumber
        -List~ParkingSpot~ spots
        +findAvailableSpot(VehicleType) ParkingSpot
        +getAvailableCount(SpotType) int
    }
    
    class ParkingSpot {
        -String spotId
        -SpotType type
        -boolean isOccupied
        -Vehicle currentVehicle
        +park(Vehicle) boolean
        +unpark() Vehicle
        +canFit(Vehicle) boolean
    }
    
    class Vehicle {
        <<abstract>>
        -String licensePlate
        -VehicleType type
        +getType() VehicleType
    }
    
    class Car {
        +getType() VehicleType
    }
    class Bike {
        +getType() VehicleType
    }
    class Truck {
        +getType() VehicleType
    }
    
    class Ticket {
        -String ticketId
        -Vehicle vehicle
        -ParkingSpot spot
        -LocalDateTime entryTime
        +calculateFee() double
    }
    
    class VehicleType {
        <<enumeration>>
        BIKE
        CAR
        TRUCK
    }
    
    class SpotType {
        <<enumeration>>
        SMALL
        MEDIUM
        LARGE
    }
    
    ParkingLot "1" *-- "1..*" ParkingFloor
    ParkingFloor "1" *-- "*" ParkingSpot
    ParkingSpot --> Vehicle : holds
    Vehicle <|-- Car
    Vehicle <|-- Bike
    Vehicle <|-- Truck
    Ticket --> Vehicle
    Ticket --> ParkingSpot
    Vehicle --> VehicleType
    ParkingSpot --> SpotType
```

## Step 3: Core Code

> [!example]+ 💻 Complete Implementation
> ```java
> // ========= ENUMS =========
> enum VehicleType { BIKE, CAR, TRUCK }
> enum SpotType { SMALL, MEDIUM, LARGE }
> 
> // ========= VEHICLE HIERARCHY =========
> abstract class Vehicle {
>     private String licensePlate;
>     private VehicleType type;
>     
>     Vehicle(String plate, VehicleType type) {
>         this.licensePlate = plate;
>         this.type = type;
>     }
>     String getLicensePlate() { return licensePlate; }
>     VehicleType getType() { return type; }
> }
> 
> class Car extends Vehicle {
>     Car(String plate) { super(plate, VehicleType.CAR); }
> }
> class Bike extends Vehicle {
>     Bike(String plate) { super(plate, VehicleType.BIKE); }
> }
> class Truck extends Vehicle {
>     Truck(String plate) { super(plate, VehicleType.TRUCK); }
> }
> 
> // ========= PARKING SPOT =========
> class ParkingSpot {
>     private String spotId;
>     private SpotType type;
>     private boolean isOccupied;
>     private Vehicle currentVehicle;
>     
>     ParkingSpot(String id, SpotType type) {
>         this.spotId = id;
>         this.type = type;
>         this.isOccupied = false;
>     }
>     
>     boolean canFit(Vehicle v) {
>         if (isOccupied) return false;
>         return switch (v.getType()) {
>             case BIKE  -> type == SpotType.SMALL || type == SpotType.MEDIUM || type == SpotType.LARGE;
>             case CAR   -> type == SpotType.MEDIUM || type == SpotType.LARGE;
>             case TRUCK -> type == SpotType.LARGE;
>         };
>     }
>     
>     boolean park(Vehicle v) {
>         if (!canFit(v)) return false;
>         this.currentVehicle = v;
>         this.isOccupied = true;
>         return true;
>     }
>     
>     Vehicle unpark() {
>         Vehicle v = this.currentVehicle;
>         this.currentVehicle = null;
>         this.isOccupied = false;
>         return v;
>     }
>     
>     // Getters
>     boolean isOccupied() { return isOccupied; }
>     SpotType getType() { return type; }
>     String getId() { return spotId; }
> }
> 
> // ========= PARKING FLOOR =========
> class ParkingFloor {
>     private int floorNumber;
>     private List<ParkingSpot> spots;
>     
>     ParkingFloor(int num, List<ParkingSpot> spots) {
>         this.floorNumber = num;
>         this.spots = spots;
>     }
>     
>     ParkingSpot findAvailableSpot(Vehicle v) {
>         return spots.stream()
>             .filter(s -> s.canFit(v))
>             .findFirst()
>             .orElse(null);
>     }
>     
>     long getAvailableCount(SpotType type) {
>         return spots.stream()
>             .filter(s -> s.getType() == type && !s.isOccupied())
>             .count();
>     }
> }
> 
> // ========= TICKET =========
> class Ticket {
>     private String ticketId;
>     private Vehicle vehicle;
>     private ParkingSpot spot;
>     private LocalDateTime entryTime;
>     
>     Ticket(Vehicle v, ParkingSpot s) {
>         this.ticketId = UUID.randomUUID().toString().substring(0, 8);
>         this.vehicle = v;
>         this.spot = s;
>         this.entryTime = LocalDateTime.now();
>     }
>     
>     double calculateFee() {
>         long hours = Duration.between(entryTime, LocalDateTime.now()).toHours() + 1;
>         return switch (vehicle.getType()) {
>             case BIKE  -> hours * 10;   // ₹10/hr
>             case CAR   -> hours * 20;   // ₹20/hr
>             case TRUCK -> hours * 50;   // ₹50/hr
>         };
>     }
>     
>     ParkingSpot getSpot() { return spot; }
> }
> 
> // ========= PARKING LOT (Singleton) =========
> class ParkingLot {
>     private static ParkingLot instance;
>     private List<ParkingFloor> floors;
>     
>     private ParkingLot() { this.floors = new ArrayList<>(); }
>     
>     static ParkingLot getInstance() {
>         if (instance == null) instance = new ParkingLot();
>         return instance;
>     }
>     
>     void addFloor(ParkingFloor floor) { floors.add(floor); }
>     
>     Ticket parkVehicle(Vehicle v) {
>         for (ParkingFloor floor : floors) {
>             ParkingSpot spot = floor.findAvailableSpot(v);
>             if (spot != null) {
>                 spot.park(v);
>                 return new Ticket(v, spot);
>             }
>         }
>         throw new RuntimeException("Parking Full!");
>     }
>     
>     double unparkVehicle(Ticket ticket) {
>         double fee = ticket.calculateFee();
>         ticket.getSpot().unpark();
>         return fee;
>     }
> }
> ```

> [!info] 🗣️ Interview Walkthrough
> "So I've designed the parking lot using the **Singleton pattern** since there's only one parking lot. The core entities are ParkingLot → ParkingFloor → ParkingSpot in a composition hierarchy. Vehicles are modeled using **inheritance** — Car, Bike, Truck extend an abstract Vehicle class. The `canFit()` method handles the constraint that bikes fit anywhere, cars need medium+, and trucks need large spots. When a vehicle enters, we iterate floors to find the first available spot, park it, and issue a Ticket. When they leave, we calculate the fee based on duration and vehicle type."

---

# 🎬 Problem 2: BookMyShow (Movie Ticket Booking)

## Requirements

> [!note]+ 📝 Requirements
> - Multiple **theaters** in a city, each with multiple **screens**
> - Each screen shows **movies** at different **showtimes**
> - Users can **search** movies, **browse** showtimes, **select seats**, and **book**
> - **Seats** have types: Silver, Gold, Platinum with different prices
> - **Concurrent booking** — two users shouldn't book the same seat
> - **Payment** processing

## Class Diagram

```mermaid
classDiagram
    class Movie {
        -String movieId
        -String title
        -String genre
        -int durationMins
        +getDetails()
    }
    
    class Theater {
        -String theaterId
        -String name
        -String city
        -List~Screen~ screens
        +getShows(Movie) List~Show~
    }
    
    class Screen {
        -int screenNumber
        -List~Seat~ seats
        -int capacity
    }
    
    class Show {
        -String showId
        -Movie movie
        -Screen screen
        -LocalDateTime startTime
        -Map~Seat_SeatStatus~ seatMap
        +getAvailableSeats() List~Seat~
        +lockSeat(Seat) boolean
        +bookSeat(Seat) boolean
    }
    
    class Seat {
        -String seatId
        -int row
        -int number
        -SeatType type
        +getPrice() double
    }
    
    class Booking {
        -String bookingId
        -User user
        -Show show
        -List~Seat~ seats
        -double totalAmount
        -BookingStatus status
        +confirm()
        +cancel()
    }
    
    class User {
        -String userId
        -String name
        -String email
    }
    
    class SeatType {
        <<enumeration>>
        SILVER
        GOLD
        PLATINUM
    }
    
    class SeatStatus {
        <<enumeration>>
        AVAILABLE
        LOCKED
        BOOKED
    }
    
    Theater "1" *-- "1..*" Screen
    Screen "1" *-- "*" Seat
    Show --> Movie
    Show --> Screen
    Show --> SeatStatus
    Booking --> User
    Booking --> Show
    Booking "1" --> "1..*" Seat
    Seat --> SeatType
```

## Core Code

> [!example]+ 💻 Key Classes
> ```java
> enum SeatType { SILVER, GOLD, PLATINUM }
> enum SeatStatus { AVAILABLE, LOCKED, BOOKED }
> enum BookingStatus { PENDING, CONFIRMED, CANCELLED }
> 
> class Seat {
>     private String seatId;
>     private int row, number;
>     private SeatType type;
>     
>     double getPrice() {
>         return switch (type) {
>             case SILVER   -> 150;
>             case GOLD     -> 250;
>             case PLATINUM -> 400;
>         };
>     }
> }
> 
> class Show {
>     private String showId;
>     private Movie movie;
>     private Screen screen;
>     private LocalDateTime startTime;
>     private Map<Seat, SeatStatus> seatMap;
>     
>     // 🔒 CRITICAL: Thread-safe seat locking!
>     synchronized boolean lockSeat(Seat seat) {
>         if (seatMap.get(seat) != SeatStatus.AVAILABLE) return false;
>         seatMap.put(seat, SeatStatus.LOCKED);
>         return true;
>     }
>     
>     synchronized boolean bookSeat(Seat seat) {
>         if (seatMap.get(seat) != SeatStatus.LOCKED) return false;
>         seatMap.put(seat, SeatStatus.BOOKED);
>         return true;
>     }
>     
>     synchronized void releaseSeat(Seat seat) {
>         seatMap.put(seat, SeatStatus.AVAILABLE);
>     }
>     
>     List<Seat> getAvailableSeats() {
>         return seatMap.entrySet().stream()
>             .filter(e -> e.getValue() == SeatStatus.AVAILABLE)
>             .map(Map.Entry::getKey)
>             .toList();
>     }
> }
> 
> class BookingService {
>     // Lock → Pay → Confirm (or Release if payment fails)
>     Booking createBooking(User user, Show show, List<Seat> seats) {
>         // Step 1: Lock all seats
>         for (Seat seat : seats) {
>             if (!show.lockSeat(seat)) {
>                 // Rollback: release already-locked seats
>                 seats.stream().forEach(show::releaseSeat);
>                 throw new RuntimeException("Seat unavailable: " + seat.getSeatId());
>             }
>         }
>         
>         // Step 2: Calculate total
>         double total = seats.stream().mapToDouble(Seat::getPrice).sum();
>         
>         // Step 3: Create booking
>         Booking booking = new Booking(user, show, seats, total);
>         return booking;
>     }
>     
>     void confirmBooking(Booking booking, Payment payment) {
>         if (payment.process()) {
>             booking.setStatus(BookingStatus.CONFIRMED);
>             booking.getSeats().forEach(s -> booking.getShow().bookSeat(s));
>         } else {
>             // Payment failed — release seats!
>             booking.getSeats().forEach(s -> booking.getShow().releaseSeat(s));
>             booking.setStatus(BookingStatus.CANCELLED);
>         }
>     }
> }
> ```

> [!info] 🗣️ Interview Walkthrough
> "The key challenge in BookMyShow is **concurrent seat booking**. I solve it with a **Lock → Pay → Confirm** flow. When a user selects seats, I `synchronized`-lock them (status: LOCKED). During payment, no one else can take those seats. If payment succeeds → BOOKED. If payment fails or times out → RELEASE back to AVAILABLE. This prevents double-booking."

---

# 🛗 Problem 3: Elevator System

## Requirements

> [!note]+ 📝 Requirements
> - Building with **N floors** and **M elevators**
> - Users press **Up/Down** buttons on each floor
> - Inside elevator: press **destination floor**
> - Elevator moves optimally (not going to floor 1 if already at floor 10 going up)
> - **Display** current floor and direction

## Class Diagram

```mermaid
classDiagram
    class ElevatorSystem {
        -List~Elevator~ elevators
        -ElevatorStrategy strategy
        +requestElevator(floor, direction) Elevator
    }
    
    class Elevator {
        -int id
        -int currentFloor
        -Direction direction
        -ElevatorState state
        -TreeSet~Integer~ upStops
        -TreeSet~Integer~ downStops
        +addStop(floor)
        +move()
        +openDoor()
        +closeDoor()
    }
    
    class ElevatorStrategy {
        <<interface>>
        +selectElevator(elevators, floor, dir) Elevator
    }
    
    class NearestElevatorStrategy {
        +selectElevator(elevators, floor, dir) Elevator
    }
    
    class Direction {
        <<enumeration>>
        UP
        DOWN
        IDLE
    }
    
    class ElevatorState {
        <<enumeration>>
        MOVING
        STOPPED
        IDLE
    }
    
    ElevatorSystem "1" *-- "*" Elevator
    ElevatorSystem --> ElevatorStrategy : uses
    ElevatorStrategy <|.. NearestElevatorStrategy
    Elevator --> Direction
    Elevator --> ElevatorState
```

## Core Code

> [!example]+ 💻 Elevator Logic
> ```java
> class Elevator {
>     private int id;
>     private int currentFloor;
>     private Direction direction;
>     private ElevatorState state;
>     private TreeSet<Integer> upStops;    // Sorted stops going up
>     private TreeSet<Integer> downStops;  // Sorted stops going down
>     
>     Elevator(int id) {
>         this.id = id;
>         this.currentFloor = 0;
>         this.direction = Direction.IDLE;
>         this.state = ElevatorState.IDLE;
>         this.upStops = new TreeSet<>();
>         this.downStops = new TreeSet<>(Collections.reverseOrder());
>     }
>     
>     void addStop(int floor) {
>         if (floor > currentFloor) upStops.add(floor);
>         else if (floor < currentFloor) downStops.add(floor);
>         // If same floor, open door immediately
>     }
>     
>     void move() {
>         while (!upStops.isEmpty() || !downStops.isEmpty()) {
>             processUpStops();
>             processDownStops();
>         }
>         state = ElevatorState.IDLE;
>         direction = Direction.IDLE;
>     }
>     
>     private void processUpStops() {
>         direction = Direction.UP;
>         while (!upStops.isEmpty()) {
>             int nextStop = upStops.first();  // Nearest up stop
>             currentFloor = nextStop;
>             upStops.remove(nextStop);
>             System.out.println("Elevator " + id + " at floor " + currentFloor + " ⬆️");
>         }
>     }
>     
>     private void processDownStops() {
>         direction = Direction.DOWN;
>         while (!downStops.isEmpty()) {
>             int nextStop = downStops.first();  // Nearest down stop (reversed)
>             currentFloor = nextStop;
>             downStops.remove(nextStop);
>             System.out.println("Elevator " + id + " at floor " + currentFloor + " ⬇️");
>         }
>     }
> }
> 
> // Strategy: Pick nearest elevator going in same direction
> class NearestElevatorStrategy implements ElevatorStrategy {
>     public Elevator selectElevator(List<Elevator> elevators, int floor, Direction dir) {
>         return elevators.stream()
>             .filter(e -> e.getDirection() == dir || e.getDirection() == Direction.IDLE)
>             .min(Comparator.comparingInt(e -> Math.abs(e.getCurrentFloor() - floor)))
>             .orElse(elevators.get(0));  // Fallback to first
>     }
> }
> 
> class ElevatorSystem {
>     private List<Elevator> elevators;
>     private ElevatorStrategy strategy;
>     
>     ElevatorSystem(int numElevators, ElevatorStrategy strategy) {
>         this.elevators = new ArrayList<>();
>         for (int i = 0; i < numElevators; i++) elevators.add(new Elevator(i));
>         this.strategy = strategy;
>     }
>     
>     void requestElevator(int floor, Direction dir) {
>         Elevator best = strategy.selectElevator(elevators, floor, dir);
>         best.addStop(floor);
>         best.move();
>     }
> }
> ```

> [!info] 🗣️ Interview Walkthrough
> "I use the **Strategy pattern** for elevator selection — `NearestElevatorStrategy` picks the closest elevator going in the right direction. Each elevator maintains two `TreeSet`s — upStops (ascending) and downStops (descending) — so it serves all stops in one direction before reversing. This mimics real SCAN/LOOK algorithms."

---

# ❌⭕ Problem 4: Tic-Tac-Toe

## Requirements

> [!note]+ 📝 Requirements
> - **N×N** board (not just 3×3!)
> - Two **players** take turns
> - Check **win** condition efficiently
> - Support **undo** move

## Class Diagram

```mermaid
classDiagram
    class Game {
        -Board board
        -Player[] players
        -int currentTurn
        +makeMove(row, col) boolean
        +undoMove()
        +checkWin() Player
    }
    
    class Board {
        -int[][] grid
        -int size
        -Stack~Move~ history
        +placeSymbol(row, col, symbol) boolean
        +undo() Move
        +isFull() boolean
        +display()
    }
    
    class Player {
        -String name
        -int symbol
    }
    
    class Move {
        -int row
        -int col
        -int symbol
    }
    
    class WinChecker {
        -int[] rowCount
        -int[] colCount
        -int diagCount
        -int antiDiagCount
        +recordMove(row, col, symbol) boolean
    }
    
    Game "1" *-- "1" Board
    Game "1" *-- "2" Player
    Game "1" *-- "1" WinChecker
    Board --> Move
```

## Core Code — O(1) Win Check!

> [!example]+ 💻 Efficient Implementation
> ```java
> class WinChecker {
>     private int[] rowCount;     // Sum per row
>     private int[] colCount;     // Sum per column
>     private int diagCount;      // Main diagonal sum
>     private int antiDiagCount;  // Anti-diagonal sum
>     private int size;
>     
>     WinChecker(int n) {
>         size = n;
>         rowCount = new int[n];
>         colCount = new int[n];
>     }
>     
>     // Player 1: +1, Player 2: -1
>     // If any counter reaches +n → Player 1 wins
>     // If any counter reaches -n → Player 2 wins
>     boolean recordMove(int row, int col, int player) {
>         int val = (player == 1) ? 1 : -1;
>         
>         rowCount[row] += val;
>         colCount[col] += val;
>         if (row == col) diagCount += val;
>         if (row + col == size - 1) antiDiagCount += val;
>         
>         // Check if this move caused a win — O(1)!
>         return Math.abs(rowCount[row]) == size ||
>                Math.abs(colCount[col]) == size ||
>                Math.abs(diagCount) == size ||
>                Math.abs(antiDiagCount) == size;
>     }
> }
> 
> class Board {
>     private int[][] grid;
>     private int size;
>     private Stack<int[]> history;  // For undo
>     
>     Board(int n) {
>         size = n;
>         grid = new int[n][n];
>         history = new Stack<>();
>     }
>     
>     boolean placeSymbol(int row, int col, int symbol) {
>         if (row < 0 || row >= size || col < 0 || col >= size) return false;
>         if (grid[row][col] != 0) return false;  // Already occupied
>         grid[row][col] = symbol;
>         history.push(new int[]{row, col, symbol});
>         return true;
>     }
>     
>     int[] undo() {
>         if (history.isEmpty()) return null;
>         int[] last = history.pop();
>         grid[last[0]][last[1]] = 0;
>         return last;
>     }
> }
> 
> class Game {
>     private Board board;
>     private Player[] players;
>     private WinChecker checker;
>     private int currentTurn;
>     
>     Game(int boardSize, Player p1, Player p2) {
>         board = new Board(boardSize);
>         checker = new WinChecker(boardSize);
>         players = new Player[]{p1, p2};
>         currentTurn = 0;
>     }
>     
>     String makeMove(int row, int col) {
>         Player current = players[currentTurn];
>         if (!board.placeSymbol(row, col, current.getSymbol())) {
>             return "Invalid move!";
>         }
>         
>         if (checker.recordMove(row, col, current.getSymbol())) {
>             return current.getName() + " wins! 🎉";
>         }
>         
>         currentTurn = 1 - currentTurn;  // Toggle 0↔1
>         return "Next turn: " + players[currentTurn].getName();
>     }
> }
> ```

> [!info] 🗣️ Interview Walkthrough
> "The key insight is **O(1) win checking** instead of scanning the whole board. I track running sums for each row, column, and both diagonals. Player 1 adds +1, Player 2 adds -1. If any sum reaches +N or -N, that player filled the entire row/column/diagonal. This scales to any N×N board."

---

# 💰 Problem 5: Splitwise

## Requirements

> [!note]+ 📝 Requirements
> - Users can add **expenses** shared among a group
> - Split types: **Equal**, **Exact amounts**, **Percentage**
> - Track **balances** — who owes whom
> - **Simplify debts** — minimize number of transactions

## Class Diagram

```mermaid
classDiagram
    class SplitwiseService {
        -Map~String_User~ users
        -List~Expense~ expenses
        +addExpense(paidBy, amount, splitType, participants)
        +getBalance(userId) Map~String_Double~
        +simplifyDebts() List~Transaction~
    }
    
    class User {
        -String userId
        -String name
        -Map~String_Double~ balances
        +updateBalance(userId, amount)
    }
    
    class Expense {
        -String expenseId
        -User paidBy
        -double amount
        -SplitStrategy splitStrategy
        -List~User~ participants
    }
    
    class SplitStrategy {
        <<interface>>
        +split(amount, participants) Map~User_Double~
    }
    
    class EqualSplit {
        +split(amount, participants) Map~User_Double~
    }
    
    class ExactSplit {
        -Map~User_Double~ exactAmounts
        +split(amount, participants) Map~User_Double~
    }
    
    class PercentSplit {
        -Map~User_Double~ percentages
        +split(amount, participants) Map~User_Double~
    }
    
    SplitwiseService --> User
    SplitwiseService --> Expense
    Expense --> SplitStrategy : uses
    SplitStrategy <|.. EqualSplit
    SplitStrategy <|.. ExactSplit
    SplitStrategy <|.. PercentSplit
    Expense --> User
```

## Core Code

> [!example]+ 💻 Split Strategies + Balance Tracking
> ```java
> // Strategy Pattern for different split types
> interface SplitStrategy {
>     Map<User, Double> split(double amount, List<User> participants);
> }
> 
> class EqualSplit implements SplitStrategy {
>     public Map<User, Double> split(double amount, List<User> participants) {
>         double each = amount / participants.size();
>         Map<User, Double> result = new HashMap<>();
>         for (User u : participants) result.put(u, each);
>         return result;
>     }
> }
> 
> class PercentSplit implements SplitStrategy {
>     private Map<User, Double> percentages;
>     
>     PercentSplit(Map<User, Double> pcts) {
>         double total = pcts.values().stream().mapToDouble(d -> d).sum();
>         if (Math.abs(total - 100) > 0.01) throw new RuntimeException("Must sum to 100%!");
>         this.percentages = pcts;
>     }
>     
>     public Map<User, Double> split(double amount, List<User> participants) {
>         Map<User, Double> result = new HashMap<>();
>         for (User u : participants) {
>             result.put(u, amount * percentages.get(u) / 100);
>         }
>         return result;
>     }
> }
> 
> // Main Service
> class SplitwiseService {
>     private Map<String, User> users = new HashMap<>();
>     
>     void addExpense(User paidBy, double amount, SplitStrategy strategy, List<User> participants) {
>         Map<User, Double> shares = strategy.split(amount, participants);
>         
>         for (Map.Entry<User, Double> entry : shares.entrySet()) {
>             User owes = entry.getKey();
>             double share = entry.getValue();
>             
>             if (owes.equals(paidBy)) continue;  // Don't owe yourself
>             
>             // owes → paidBy: +share
>             owes.updateBalance(paidBy.getId(), share);    // owes MORE to paidBy
>             paidBy.updateBalance(owes.getId(), -share);   // paidBy is OWED by owes
>         }
>     }
>     
>     // Simplify: Use greedy approach — match largest creditor with largest debtor
>     List<String> simplifyDebts() {
>         // Calculate net balance for each user
>         Map<String, Double> net = new HashMap<>();
>         for (User u : users.values()) {
>             double balance = u.getBalances().values().stream().mapToDouble(d -> d).sum();
>             net.put(u.getName(), balance);
>         }
>         
>         PriorityQueue<double[]> debtors = new PriorityQueue<>((a, b) -> Double.compare(a[1], b[1]));  // Most negative first
>         PriorityQueue<double[]> creditors = new PriorityQueue<>((a, b) -> Double.compare(b[1], a[1])); // Most positive first
>         
>         // ... match debtors with creditors greedily
>         List<String> transactions = new ArrayList<>();
>         // "Alice pays Bob ₹500"
>         return transactions;
>     }
> }
> ```

> [!info] 🗣️ Interview Walkthrough
> "I use the **Strategy pattern** for split logic — EqualSplit, ExactSplit, PercentSplit all implement the same interface. Each user maintains a balance map (who owes whom how much). For simplifying debts, I use a **greedy approach** — match the person who owes the most with the person who is owed the most, settle them first, then repeat."

---

# 🧠 LLD Interview Framework

> [!success]+ 📋 Use this for ANY LLD question

```mermaid
flowchart TD
    A["1️⃣ CLARIFY Requirements<br/>Ask 3-4 questions<br/>Scope the problem"]:::blue
    --> B["2️⃣ IDENTIFY Core Objects<br/>Nouns → Classes<br/>Verbs → Methods"]:::green
    --> C["3️⃣ DEFINE Relationships<br/>IS-A? HAS-A? USES?<br/>Draw class diagram"]:::amber
    --> D["4️⃣ APPLY Patterns<br/>Strategy? Observer? Factory?<br/>Keep it simple"]:::red
    --> E["5️⃣ WALK THROUGH<br/>Pick a use case<br/>Trace the flow"]:::purple

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
```

---

**Next →** [[05-HLD-Fundamentals-Bible]]

#lld #system-design #design-patterns
