I'll walk you through machine coding with real, detailed scenarios. Let's take three different problems and see how to apply these frameworks.

# Scenario 1: Design a Parking Lot System

## The Problem Statement
"Design a parking lot system that can handle different vehicle types, multiple floors, and should assign the nearest available spot."

## Phase 1: Clarify & Design (12 minutes)

**Your Questions (think out loud):**
```
You: "How many floors and spots per floor are we talking about?"
Interviewer: "Let's say 5 floors, 100 spots per floor"

You: "What vehicle types? Just cars or bikes, trucks too?"
Interviewer: "Cars, bikes, and trucks"

You: "Should bikes and cars share spots or separate?"
Interviewer: "Separate. Small spots for bikes, medium for cars, large for trucks"

You: "For 'nearest', do you mean nearest to entrance, or nearest available on any floor?"
Interviewer: "Nearest to entrance, check floor 1 first, then 2, and so on"

You: "Do we need to handle payment?"
Interviewer: "Yes, hourly rates differ by vehicle type"

You: "Any display boards showing availability?"
Interviewer: "Good to have, but focus on core parking/unparking first"
```

**Your Mental Design (sketch this):**
```
Core Entities:
- ParkingLot (the system)
- Floor (collection of spots)
- ParkingSpot (individual spot)
- Vehicle (abstract: Car, Bike, Truck)
- Ticket (proof of parking)
- Payment (calculate fees)

Relationships:
- ParkingLot HAS-MANY Floors
- Floor HAS-MANY ParkingSpots
- ParkingSpot HAS-ONE Vehicle (when occupied)
- Ticket LINKS Vehicle to ParkingSpot
```

## Phase 2: Skeleton First (15 minutes)

```java
// Start with enums - they clarify your domain
public enum VehicleType {
    BIKE, CAR, TRUCK
}

public enum SpotType {
    SMALL,   // for bikes
    MEDIUM,  // for cars
    LARGE    // for trucks
}

public enum SpotStatus {
    AVAILABLE, OCCUPIED
}

// Core abstractions - interfaces first
public abstract class Vehicle {
    private String licensePlate;
    private VehicleType type;
    
    public Vehicle(String licensePlate, VehicleType type) {
        this.licensePlate = licensePlate;
        this.type = type;
    }
    
    public VehicleType getType() { return type; }
    public String getLicensePlate() { return licensePlate; }
}

public class Bike extends Vehicle {
    public Bike(String licensePlate) {
        super(licensePlate, VehicleType.BIKE);
    }
}

public class Car extends Vehicle {
    public Car(String licensePlate) {
        super(licensePlate, VehicleType.CAR);
    }
}

public class Truck extends Vehicle {
    public Truck(String licensePlate) {
        super(licensePlate, VehicleType.TRUCK);
    }
}

// ParkingSpot - single responsibility: manage one spot
public class ParkingSpot {
    private String spotId;
    private SpotType type;
    private SpotStatus status;
    private Vehicle parkedVehicle;
    
    public ParkingSpot(String spotId, SpotType type) {
        this.spotId = spotId;
        this.type = type;
        this.status = SpotStatus.AVAILABLE;
    }
    
    public boolean canFitVehicle(Vehicle vehicle) {
        // Logic to determine if vehicle fits
        return false; // placeholder
    }
    
    public void parkVehicle(Vehicle vehicle) {
        // Park the vehicle
    }
    
    public void removeVehicle() {
        // Remove vehicle
    }
    
    public boolean isAvailable() {
        return status == SpotStatus.AVAILABLE;
    }
    
    // Getters
    public String getSpotId() { return spotId; }
    public SpotType getType() { return type; }
    public Vehicle getParkedVehicle() { return parkedVehicle; }
}

// Floor - manages multiple spots
public class Floor {
    private int floorNumber;
    private List<ParkingSpot> spots;
    
    public Floor(int floorNumber) {
        this.floorNumber = floorNumber;
        this.spots = new ArrayList<>();
    }
    
    public void addSpot(ParkingSpot spot) {
        spots.add(spot);
    }
    
    public ParkingSpot findAvailableSpot(Vehicle vehicle) {
        // Find first available spot that fits vehicle
        return null; // placeholder
    }
    
    public int getAvailableSpotCount(SpotType type) {
        // Count available spots of given type
        return 0; // placeholder
    }
}

// Ticket - proof of parking
public class Ticket {
    private String ticketId;
    private Vehicle vehicle;
    private ParkingSpot spot;
    private LocalDateTime entryTime;
    
    public Ticket(String ticketId, Vehicle vehicle, ParkingSpot spot) {
        this.ticketId = ticketId;
        this.vehicle = vehicle;
        this.spot = spot;
        this.entryTime = LocalDateTime.now();
    }
    
    // Getters
    public String getTicketId() { return ticketId; }
    public Vehicle getVehicle() { return vehicle; }
    public ParkingSpot getSpot() { return spot; }
    public LocalDateTime getEntryTime() { return entryTime; }
}

// Payment calculation - separate concern
public class ParkingFeeCalculator {
    private static final Map<VehicleType, Double> HOURLY_RATES = new HashMap<>();
    
    static {
        HOURLY_RATES.put(VehicleType.BIKE, 10.0);
        HOURLY_RATES.put(VehicleType.CAR, 20.0);
        HOURLY_RATES.put(VehicleType.TRUCK, 30.0);
    }
    
    public double calculateFee(Ticket ticket, LocalDateTime exitTime) {
        // Calculate fee based on duration and vehicle type
        return 0.0; // placeholder
    }
}

// Main system - the orchestrator
public class ParkingLot {
    private List<Floor> floors;
    private Map<String, Ticket> activeTickets;
    private int ticketCounter;
    
    public ParkingLot(int numFloors, int spotsPerFloor) {
        this.floors = new ArrayList<>();
        this.activeTickets = new HashMap<>();
        this.ticketCounter = 0;
        
        // Initialize floors
        initializeFloors(numFloors, spotsPerFloor);
    }
    
    private void initializeFloors(int numFloors, int spotsPerFloor) {
        // Setup logic
    }
    
    public Ticket parkVehicle(Vehicle vehicle) {
        // Main parking logic
        return null; // placeholder
    }
    
    public double unparkVehicle(String ticketId) {
        // Unpark and calculate fee
        return 0.0; // placeholder
    }
    
    public void displayAvailability() {
        // Show available spots per floor
    }
}
```

**At this point (15 min in), you have:**
- All classes defined
- Clear structure
- Compiles (with placeholders)
- Interviewer can see your design

## Phase 3: Implementation (35-40 minutes)

Now implement each method completely, one flow at a time:

```java
// Complete ParkingSpot implementation
public class ParkingSpot {
    private String spotId;
    private SpotType type;
    private SpotStatus status;
    private Vehicle parkedVehicle;
    
    public ParkingSpot(String spotId, SpotType type) {
        this.spotId = spotId;
        this.type = type;
        this.status = SpotStatus.AVAILABLE;
        this.parkedVehicle = null;
    }
    
    public boolean canFitVehicle(Vehicle vehicle) {
        // Business logic: mapping vehicle to spot type
        if (vehicle.getType() == VehicleType.BIKE && type == SpotType.SMALL) {
            return true;
        }
        if (vehicle.getType() == VehicleType.CAR && type == SpotType.MEDIUM) {
            return true;
        }
        if (vehicle.getType() == VehicleType.TRUCK && type == SpotType.LARGE) {
            return true;
        }
        // Cars can use large spots if medium not available (design choice)
        if (vehicle.getType() == VehicleType.CAR && type == SpotType.LARGE) {
            return true;
        }
        return false;
    }
    
    public void parkVehicle(Vehicle vehicle) throws IllegalStateException {
        if (!isAvailable()) {
            throw new IllegalStateException("Spot is already occupied");
        }
        if (!canFitVehicle(vehicle)) {
            throw new IllegalArgumentException("Vehicle doesn't fit in this spot");
        }
        
        this.parkedVehicle = vehicle;
        this.status = SpotStatus.OCCUPIED;
    }
    
    public void removeVehicle() {
        this.parkedVehicle = null;
        this.status = SpotStatus.AVAILABLE;
    }
    
    public boolean isAvailable() {
        return status == SpotStatus.AVAILABLE;
    }
    
    // Getters...
}

// Complete Floor implementation
public class Floor {
    private int floorNumber;
    private List<ParkingSpot> spots;
    
    public Floor(int floorNumber) {
        this.floorNumber = floorNumber;
        this.spots = new ArrayList<>();
    }
    
    public void addSpot(ParkingSpot spot) {
        spots.add(spot);
    }
    
    public ParkingSpot findAvailableSpot(Vehicle vehicle) {
        // Linear search for first available spot
        // Could optimize with separate lists per spot type
        for (ParkingSpot spot : spots) {
            if (spot.isAvailable() && spot.canFitVehicle(vehicle)) {
                return spot;
            }
        }
        return null;
    }
    
    public int getAvailableSpotCount(SpotType type) {
        int count = 0;
        for (ParkingSpot spot : spots) {
            if (spot.isAvailable() && spot.getType() == type) {
                count++;
            }
        }
        return count;
    }
    
    public int getFloorNumber() {
        return floorNumber;
    }
}

// Complete ParkingFeeCalculator
public class ParkingFeeCalculator {
    private static final Map<VehicleType, Double> HOURLY_RATES = new HashMap<>();
    
    static {
        HOURLY_RATES.put(VehicleType.BIKE, 10.0);
        HOURLY_RATES.put(VehicleType.CAR, 20.0);
        HOURLY_RATES.put(VehicleType.TRUCK, 30.0);
    }
    
    public double calculateFee(Ticket ticket, LocalDateTime exitTime) {
        LocalDateTime entryTime = ticket.getEntryTime();
        
        // Calculate hours (round up partial hours)
        long minutes = Duration.between(entryTime, exitTime).toMinutes();
        long hours = (minutes + 59) / 60; // Ceiling division
        
        if (hours == 0) {
            hours = 1; // Minimum 1 hour charge
        }
        
        double hourlyRate = HOURLY_RATES.get(ticket.getVehicle().getType());
        return hours * hourlyRate;
    }
}

// Complete ParkingLot - the orchestrator
public class ParkingLot {
    private List<Floor> floors;
    private Map<String, Ticket> activeTickets; // ticketId -> Ticket
    private int ticketCounter;
    
    public ParkingLot(int numFloors, int spotsPerFloor) {
        this.floors = new ArrayList<>();
        this.activeTickets = new HashMap<>();
        this.ticketCounter = 0;
        
        initializeFloors(numFloors, spotsPerFloor);
    }
    
    private void initializeFloors(int numFloors, int spotsPerFloor) {
        for (int i = 1; i <= numFloors; i++) {
            Floor floor = new Floor(i);
            
            // Distribute spots: 50% small, 40% medium, 10% large
            int smallSpots = spotsPerFloor / 2;
            int mediumSpots = (spotsPerFloor * 4) / 10;
            int largeSpots = spotsPerFloor - smallSpots - mediumSpots;
            
            // Add small spots
            for (int j = 0; j < smallSpots; j++) {
                String spotId = "F" + i + "-S" + j;
                floor.addSpot(new ParkingSpot(spotId, SpotType.SMALL));
            }
            
            // Add medium spots
            for (int j = 0; j < mediumSpots; j++) {
                String spotId = "F" + i + "-M" + j;
                floor.addSpot(new ParkingSpot(spotId, SpotType.MEDIUM));
            }
            
            // Add large spots
            for (int j = 0; j < largeSpots; j++) {
                String spotId = "F" + i + "-L" + j;
                floor.addSpot(new ParkingSpot(spotId, SpotType.LARGE));
            }
            
            floors.add(floor);
        }
    }
    
    public Ticket parkVehicle(Vehicle vehicle) {
        if (vehicle == null) {
            throw new IllegalArgumentException("Vehicle cannot be null");
        }
        
        // Search floors in order (nearest to entrance first)
        for (Floor floor : floors) {
            ParkingSpot spot = floor.findAvailableSpot(vehicle);
            
            if (spot != null) {
                // Found a spot!
                spot.parkVehicle(vehicle);
                
                // Generate ticket
                String ticketId = "T" + (++ticketCounter);
                Ticket ticket = new Ticket(ticketId, vehicle, spot);
                activeTickets.put(ticketId, ticket);
                
                System.out.println("Vehicle " + vehicle.getLicensePlate() + 
                                   " parked at " + spot.getSpotId());
                return ticket;
            }
        }
        
        // No spot found
        throw new IllegalStateException("Parking lot is full for vehicle type: " + 
                                        vehicle.getType());
    }
    
    public double unparkVehicle(String ticketId) {
        if (!activeTickets.containsKey(ticketId)) {
            throw new IllegalArgumentException("Invalid ticket ID: " + ticketId);
        }
        
        Ticket ticket = activeTickets.get(ticketId);
        ParkingSpot spot = ticket.getSpot();
        
        // Remove vehicle from spot
        spot.removeVehicle();
        
        // Calculate fee
        ParkingFeeCalculator calculator = new ParkingFeeCalculator();
        double fee = calculator.calculateFee(ticket, LocalDateTime.now());
        
        // Remove ticket from active tickets
        activeTickets.remove(ticketId);
        
        System.out.println("Vehicle " + ticket.getVehicle().getLicensePlate() + 
                           " exited from " + spot.getSpotId() + 
                           ". Fee: $" + fee);
        
        return fee;
    }
    
    public void displayAvailability() {
        System.out.println("\n=== Parking Lot Availability ===");
        for (Floor floor : floors) {
            int small = floor.getAvailableSpotCount(SpotType.SMALL);
            int medium = floor.getAvailableSpotCount(SpotType.MEDIUM);
            int large = floor.getAvailableSpotCount(SpotType.LARGE);
            
            System.out.println("Floor " + floor.getFloorNumber() + 
                               ": Small=" + small + 
                               ", Medium=" + medium + 
                               ", Large=" + large);
        }
        System.out.println("================================\n");
    }
}
```

## Phase 4: Testing & Demo (8-10 minutes)

```java
public class ParkingLotDemo {
    public static void main(String[] args) {
        // Create parking lot: 3 floors, 10 spots per floor
        ParkingLot parkingLot = new ParkingLot(3, 10);
        
        parkingLot.displayAvailability();
        
        // Park some vehicles
        Vehicle bike1 = new Bike("BIKE-001");
        Vehicle car1 = new Car("CAR-001");
        Vehicle truck1 = new Truck("TRUCK-001");
        Vehicle car2 = new Car("CAR-002");
        
        try {
            Ticket t1 = parkingLot.parkVehicle(bike1);
            Ticket t2 = parkingLot.parkVehicle(car1);
            Ticket t3 = parkingLot.parkVehicle(truck1);
            Ticket t4 = parkingLot.parkVehicle(car2);
            
            parkingLot.displayAvailability();
            
            // Simulate some time passing
            Thread.sleep(2000);
            
            // Unpark vehicles
            double fee1 = parkingLot.unparkVehicle(t1.getTicketId());
            double fee2 = parkingLot.unparkVehicle(t2.getTicketId());
            
            parkingLot.displayAvailability();
            
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

---

# Scenario 2: Splitwise-like Expense Sharing

## Problem Statement
"Design a system like Splitwise where users can add expenses and split them among group members. Support equal, exact, and percentage splits."

## Mental Model Applied

**Think in Terms of Money Flow:**
- Who paid? (payer)
- Who owes? (participants)
- How much? (amount)
- How to split? (strategy)

## Quick Clarification (5 minutes)

```
You: "Should we support groups or just expenses between individuals?"
Interviewer: "Support both"

You: "For settlement, should we optimize to minimize transactions?"
Interviewer: "Nice to have, but basic settlement is fine for now"

You: "Any currency conversion?"
Interviewer: "No, assume single currency"
```

## Skeleton (10 minutes)

```java
public class User {
    private String userId;
    private String name;
    private String email;
    private Map<String, Double> balances; // userId -> amount (positive means they owe you)
    
    public User(String userId, String name, String email) {
        this.userId = userId;
        this.name = name;
        this.email = email;
        this.balances = new HashMap<>();
    }
    
    // Getters and balance management methods
}

public enum SplitType {
    EQUAL, EXACT, PERCENTAGE
}

public abstract class Split {
    private User user;
    private double amount;
    
    public Split(User user) {
        this.user = user;
    }
    
    public User getUser() { return user; }
    public double getAmount() { return amount; }
    public void setAmount(double amount) { this.amount = amount; }
}

public class EqualSplit extends Split {
    public EqualSplit(User user) {
        super(user);
    }
}

public class ExactSplit extends Split {
    public ExactSplit(User user, double amount) {
        super(user);
        setAmount(amount);
    }
}

public class PercentSplit extends Split {
    private double percent;
    
    public PercentSplit(User user, double percent) {
        super(user);
        this.percent = percent;
    }
    
    public double getPercent() { return percent; }
}

public class Expense {
    private String expenseId;
    private double amount;
    private User paidBy;
    private List<Split> splits;
    private String description;
    private LocalDateTime createdAt;
    
    public Expense(String expenseId, double amount, User paidBy, 
                   List<Split> splits, String description) {
        this.expenseId = expenseId;
        this.amount = amount;
        this.paidBy = paidBy;
        this.splits = splits;
        this.description = description;
        this.createdAt = LocalDateTime.now();
    }
    
    public boolean validate() {
        // Validate splits add up to amount
        return false;
    }
    
    // Getters...
}

public class Group {
    private String groupId;
    private String name;
    private List<User> members;
    private List<Expense> expenses;
    
    public Group(String groupId, String name) {
        this.groupId = groupId;
        this.name = name;
        this.members = new ArrayList<>();
        this.expenses = new ArrayList<>();
    }
    
    public void addMember(User user) {
        members.add(user);
    }
    
    public void addExpense(Expense expense) {
        // Add and update balances
    }
    
    // Getters...
}

public class ExpenseManager {
    private Map<String, User> users;
    private Map<String, Group> groups;
    private Map<String, Expense> expenses;
    
    public ExpenseManager() {
        this.users = new HashMap<>();
        this.groups = new HashMap<>();
        this.expenses = new HashMap<>();
    }
    
    public User addUser(String userId, String name, String email) {
        // Add user
        return null;
    }
    
    public Group createGroup(String groupId, String name, List<String> memberIds) {
        // Create group
        return null;
    }
    
    public Expense addExpense(String expenseId, double amount, String paidById,
                              List<Split> splits, String description) {
        // Add expense and update balances
        return null;
    }
    
    public Map<String, Double> getBalances(String userId) {
        // Get all balances for a user
        return null;
    }
}
```

## Full Implementation (35 minutes)

```java
// Complete User class
public class User {
    private String userId;
    private String name;
    private String email;
    private Map<String, Double> balances; // userId -> amount
    
    public User(String userId, String name, String email) {
        this.userId = userId;
        this.name = name;
        this.email = email;
        this.balances = new HashMap<>();
    }
    
    public String getUserId() { return userId; }
    public String getName() { return name; }
    public String getEmail() { return email; }
    public Map<String, Double> getBalances() { return balances; }
    
    public void updateBalance(String otherUserId, double amount) {
        balances.put(otherUserId, balances.getOrDefault(otherUserId, 0.0) + amount);
    }
    
    public double getBalance(String otherUserId) {
        return balances.getOrDefault(otherUserId, 0.0);
    }
}

// Expense with validation
public class Expense {
    private String expenseId;
    private double amount;
    private User paidBy;
    private List<Split> splits;
    private String description;
    private LocalDateTime createdAt;
    
    public Expense(String expenseId, double amount, User paidBy, 
                   List<Split> splits, String description) {
        this.expenseId = expenseId;
        this.amount = amount;
        this.paidBy = paidBy;
        this.splits = splits;
        this.description = description;
        this.createdAt = LocalDateTime.now();
    }
    
    public boolean validate() {
        double totalSplitAmount = 0;
        
        for (Split split : splits) {
            // For percentage splits, calculate amount
            if (split instanceof PercentSplit) {
                PercentSplit percentSplit = (PercentSplit) split;
                double splitAmount = (amount * percentSplit.getPercent()) / 100.0;
                split.setAmount(splitAmount);
            }
            totalSplitAmount += split.getAmount();
        }
        
        // Check if splits equal total (with small tolerance for floating point)
        return Math.abs(totalSplitAmount - amount) < 0.01;
    }
    
    public String getExpenseId() { return expenseId; }
    public double getAmount() { return amount; }
    public User getPaidBy() { return paidBy; }
    public List<Split> getSplits() { return splits; }
    public String getDescription() { return description; }
}

// ExpenseManager - the orchestrator
public class ExpenseManager {
    private Map<String, User> users;
    private Map<String, Group> groups;
    private Map<String, Expense> expenses;
    private int expenseCounter;
    
    public ExpenseManager() {
        this.users = new HashMap<>();
        this.groups = new HashMap<>();
        this.expenses = new HashMap<>();
        this.expenseCounter = 0;
    }
    
    public User addUser(String userId, String name, String email) {
        User user = new User(userId, name, email);
        users.put(userId, user);
        return user;
    }
    
    public Group createGroup(String groupId, String name, List<String> memberIds) {
        Group group = new Group(groupId, name);
        
        for (String memberId : memberIds) {
            if (users.containsKey(memberId)) {
                group.addMember(users.get(memberId));
            }
        }
        
        groups.put(groupId, group);
        return group;
    }
    
    public Expense addExpense(double amount, String paidById, 
                              List<Split> splits, String description) {
        
        if (!users.containsKey(paidById)) {
            throw new IllegalArgumentException("Payer not found");
        }
        
        User paidBy = users.get(paidById);
        String expenseId = "EXP" + (++expenseCounter);
        
        // Handle equal split calculation
        for (Split split : splits) {
            if (split instanceof EqualSplit) {
                double equalAmount = amount / splits.size();
                // Round to 2 decimal places
                equalAmount = Math.round(equalAmount * 100.0) / 100.0;
                split.setAmount(equalAmount);
            }
        }
        
        Expense expense = new Expense(expenseId, amount, paidBy, splits, description);
        
        if (!expense.validate()) {
            throw new IllegalArgumentException("Invalid splits: don't add up to total");
        }
        
        // Update balances
        for (Split split : splits) {
            User user = split.getUser();
            double splitAmount = split.getAmount();
            
            if (!user.getUserId().equals(paidById)) {
                // User owes paidBy
                paidBy.updateBalance(user.getUserId(), splitAmount);
                user.updateBalance(paidById, -splitAmount);
            }
        }
        
        expenses.put(expenseId, expense);
        return expense;
    }
    
    public void showBalances(String userId) {
        if (!users.containsKey(userId)) {
            System.out.println("User not found");
            return;
        }
        
        User user = users.get(userId);
        Map<String, Double> balances = user.getBalances();
        
        System.out.println("\n=== Balances for " + user.getName() + " ===");
        
        boolean hasBalances = false;
        for (Map.Entry<String, Double> entry : balances.entrySet()) {
            double amount = entry.getValue();
            if (Math.abs(amount) < 0.01) continue; // Skip zero balances
            
            hasBalances = true;
            User otherUser = users.get(entry.getKey());
            
            if (amount > 0) {
                System.out.println(otherUser.getName() + " owes you: $" + 
                                   String.format("%.2f", amount));
            } else {
                System.out.println("You owe " + otherUser.getName() + ": $" + 
                                   String.format("%.2f", -amount));
            }
        }
        
        if (!hasBalances) {
            System.out.println("No outstanding balances");
        }
        System.out.println("================\n");
    }
    
    public User getUser(String userId) {
        return users.get(userId);
    }
}
```

## Demo (5 minutes)

```java
public class SplitwiseDemo {
    public static void main(String[] args) {
        ExpenseManager manager = new ExpenseManager();
        
        // Add users
        User alice = manager.addUser("U1", "Alice", "alice@example.com");
        User bob = manager.addUser("U2", "Bob", "bob@example.com");
        User charlie = manager.addUser("U3", "Charlie", "charlie@example.com");
        
        System.out.println("=== Scenario 1: Equal Split ===");
        // Alice pays $300 for dinner, split equally among 3
        List<Split> splits1 = Arrays.asList(
            new EqualSplit(alice),
            new EqualSplit(bob),
            new EqualSplit(charlie)
        );
        
        manager.addExpense(300, "U1", splits1, "Dinner at restaurant");
        manager.showBalances("U1");
        manager.showBalances("U2");
        
        System.out.println("\n=== Scenario 2: Exact Split ===");
        // Bob pays $150, Alice owes $50, Charlie owes $100
        List<Split> splits2 = Arrays.asList(
            new ExactSplit(alice, 50),
            new ExactSplit(bob, 0), // Bob paid, owes nothing
            new ExactSplit(charlie, 100)
        );
        
        manager.addExpense(150, "U2", splits2, "Shopping");
        manager.showBalances("U1");
        manager.showBalances("U2");
        
        System.out.println("\n=== Scenario 3: Percentage Split ===");
        // Charlie pays $200, Alice 50%, Bob 30%, Charlie 20%
        List<Split> splits3 = Arrays.asList(
            new PercentSplit(alice, 50),
            new PercentSplit(bob, 30),
            new PercentSplit(charlie, 20)
        );
        
        manager.addExpense(200, "U3", splits3, "Trip expenses");
        manager.showBalances("U1");
        manager.showBalances("U2");
        manager.showBalances("U3");
    }
}
```

---

# Key Insights from These Examples

## 1. **Start with Data Structures**
Notice how we immediately defined enums and base classes. This clarifies your domain and prevents confusion later.

## 2. **Separation is King**
- `ParkingFeeCalculator` is separate from `ParkingLot`
- `Split` types are separate classes, not if-else in one class
- Each has ONE job

## 3. **Validate Early**
The `validate()` method in `Expense` catches errors before updating balances. Always validate inputs at boundaries.

## 4. **Use Meaningful Names** 
- `updateBalance` vs `update` (specific is better)
- `activeTickets` vs `tickets` (describes the state)
- `findAvailableSpot` vs `getSpot` (describes behavior)

## 5. **Think About Edge Cases During Implementation**
```java
// Bad: Just assume happy path
public void parkVehicle(Vehicle vehicle) {
    spot.parkedVehicle = vehicle;
}

// Good: Handle edge cases
public void parkVehicle(Vehicle vehicle) {
    if (!isAvailable()) {
        throw new IllegalStateException("Spot is already occupied");
    }
    if (!canFitVehicle(vehicle)) {
        throw new IllegalArgumentException("Vehicle doesn't fit");
    }
    this.parkedVehicle = vehicle;
    this.status = SpotStatus.OCCUPIED;
}
```

## 6. **Data Flow Pattern**
Notice the flow in both examples:
```
Input → Validation → Business Logic → State Update → Output
```

This pattern appears everywhere:
- `parkVehicle`: Vehicle → Check availability → Park → Update state → Return ticket
- `addExpense`: Amount/Splits → Validate splits → Calculate → Update balances → Store expense

---

# Scenario 3: Design an ATM System

This example shows **state management** and **transaction handling**.

## Problem Statement
"Design an ATM that handles cash withdrawal, deposit, balance inquiry, and PIN change. Support multiple accounts and denominations."

## Clarification (7 minutes)

```
You: "Should we handle multiple denominations like $10, $20, $50, $100?"
Interviewer: "Yes, and dispense minimum number of notes"

You: "How do we handle insufficient cash in ATM?"
Interviewer: "Show appropriate error, don't process transaction"

You: "Should we connect to actual bank or simulate?"
Interviewer: "Simulate with in-memory accounts"

You: "Daily withdrawal limit?"
Interviewer: "Yes, $1000 per day"

You: "Authentication - just PIN or card number too?"
Interviewer: "Card number + PIN"
```

## Mental Model for This Problem

**State Machine Thinking:**
```
ATM States:
IDLE → CARD_INSERTED → PIN_ENTERED → AUTHENTICATED → TRANSACTION_IN_PROGRESS → IDLE

Account States:
ACTIVE, BLOCKED (after 3 wrong PINs), SUSPENDED
```

**Transaction Thinking:**
Every operation should be atomic - either fully complete or fully rollback.

## Skeleton (15 minutes)

```java
// Enums define your state space clearly
public enum ATMState {
    IDLE,
    CARD_INSERTED,
    AUTHENTICATED,
    TRANSACTION_IN_PROGRESS
}

public enum TransactionType {
    WITHDRAWAL,
    DEPOSIT,
    BALANCE_INQUIRY,
    PIN_CHANGE
}

public enum AccountStatus {
    ACTIVE,
    BLOCKED,
    SUSPENDED
}

// Card - represents physical ATM card
public class Card {
    private String cardNumber;
    private String accountNumber;
    private int pinAttempts;
    private static final int MAX_PIN_ATTEMPTS = 3;
    
    public Card(String cardNumber, String accountNumber) {
        this.cardNumber = cardNumber;
        this.accountNumber = accountNumber;
        this.pinAttempts = 0;
    }
    
    public boolean validatePIN(String pin, String actualPin) {
        // Validate PIN with attempt tracking
        return false;
    }
    
    public void resetPinAttempts() {
        pinAttempts = 0;
    }
    
    public boolean isBlocked() {
        return pinAttempts >= MAX_PIN_ATTEMPTS;
    }
    
    // Getters
    public String getCardNumber() { return cardNumber; }
    public String getAccountNumber() { return accountNumber; }
}

// Account - bank account
public class Account {
    private String accountNumber;
    private String pin;
    private double balance;
    private AccountStatus status;
    private double dailyWithdrawalLimit;
    private double withdrawnToday;
    private LocalDate lastWithdrawalDate;
    
    public Account(String accountNumber, String pin, double initialBalance) {
        this.accountNumber = accountNumber;
        this.pin = pin;
        this.balance = initialBalance;
        this.status = AccountStatus.ACTIVE;
        this.dailyWithdrawalLimit = 1000.0;
        this.withdrawnToday = 0.0;
        this.lastWithdrawalDate = LocalDate.now();
    }
    
    public boolean withdraw(double amount) {
        // Withdrawal logic with limit checking
        return false;
    }
    
    public void deposit(double amount) {
        // Deposit logic
    }
    
    public boolean validatePin(String inputPin) {
        return pin.equals(inputPin);
    }
    
    public void changePin(String newPin) {
        this.pin = newPin;
    }
    
    // Getters
    public double getBalance() { return balance; }
    public AccountStatus getStatus() { return status; }
    public void setStatus(AccountStatus status) { this.status = status; }
}

// Cash dispenser - manages physical cash
public class CashDispenser {
    private Map<Integer, Integer> denominations; // denomination -> count
    
    public CashDispenser() {
        this.denominations = new HashMap<>();
        // Initialize with some cash
    }
    
    public void loadCash(int denomination, int count) {
        // Load cash into ATM
    }
    
    public Map<Integer, Integer> dispenseCash(double amount) {
        // Calculate minimum notes needed and dispense
        return null;
    }
    
    public boolean hasSufficientCash(double amount) {
        // Check if enough cash available
        return false;
    }
    
    public double getTotalCash() {
        // Calculate total cash in ATM
        return 0.0;
    }
}

// Transaction record
public class Transaction {
    private String transactionId;
    private TransactionType type;
    private String accountNumber;
    private double amount;
    private LocalDateTime timestamp;
    private boolean success;
    
    public Transaction(String transactionId, TransactionType type, 
                       String accountNumber, double amount, boolean success) {
        this.transactionId = transactionId;
        this.type = type;
        this.accountNumber = accountNumber;
        this.amount = amount;
        this.timestamp = LocalDateTime.now();
        this.success = success;
    }
    
    // Getters
}

// The ATM itself
public class ATM {
    private String atmId;
    private ATMState state;
    private Card currentCard;
    private Account currentAccount;
    private CashDispenser cashDispenser;
    private Map<String, Account> accounts; // accountNumber -> Account
    private List<Transaction> transactionHistory;
    private int transactionCounter;
    
    public ATM(String atmId) {
        this.atmId = atmId;
        this.state = ATMState.IDLE;
        this.cashDispenser = new CashDispenser();
        this.accounts = new HashMap<>();
        this.transactionHistory = new ArrayList<>();
        this.transactionCounter = 0;
    }
    
    public void insertCard(Card card) {
        // Insert card logic
    }
    
    public boolean enterPin(String pin) {
        // PIN validation logic
        return false;
    }
    
    public void withdraw(double amount) {
        // Withdrawal logic
    }
    
    public void deposit(double amount) {
        // Deposit logic
    }
    
    public double checkBalance() {
        // Balance inquiry
        return 0.0;
    }
    
    public void changePin(String oldPin, String newPin) {
        // PIN change logic
    }
    
    public void ejectCard() {
        // Eject card and reset state
    }
    
    // Helper methods
    private void recordTransaction(TransactionType type, double amount, boolean success) {
        // Record transaction
    }
}
```

## Full Implementation (40 minutes)

```java
// Complete Card implementation
public class Card {
    private String cardNumber;
    private String accountNumber;
    private int pinAttempts;
    private static final int MAX_PIN_ATTEMPTS = 3;
    
    public Card(String cardNumber, String accountNumber) {
        this.cardNumber = cardNumber;
        this.accountNumber = accountNumber;
        this.pinAttempts = 0;
    }
    
    public boolean validatePIN(String pin, String actualPin) {
        if (isBlocked()) {
            return false;
        }
        
        if (pin.equals(actualPin)) {
            resetPinAttempts();
            return true;
        } else {
            pinAttempts++;
            return false;
        }
    }
    
    public void resetPinAttempts() {
        pinAttempts = 0;
    }
    
    public boolean isBlocked() {
        return pinAttempts >= MAX_PIN_ATTEMPTS;
    }
    
    public int getRemainingAttempts() {
        return Math.max(0, MAX_PIN_ATTEMPTS - pinAttempts);
    }
    
    public String getCardNumber() { return cardNumber; }
    public String getAccountNumber() { return accountNumber; }
}

// Complete Account implementation with daily limit tracking
public class Account {
    private String accountNumber;
    private String pin;
    private double balance;
    private AccountStatus status;
    private double dailyWithdrawalLimit;
    private double withdrawnToday;
    private LocalDate lastWithdrawalDate;
    
    public Account(String accountNumber, String pin, double initialBalance) {
        this.accountNumber = accountNumber;
        this.pin = pin;
        this.balance = initialBalance;
        this.status = AccountStatus.ACTIVE;
        this.dailyWithdrawalLimit = 1000.0;
        this.withdrawnToday = 0.0;
        this.lastWithdrawalDate = LocalDate.now();
    }
    
    private void resetDailyLimitIfNeeded() {
        LocalDate today = LocalDate.now();
        if (!today.equals(lastWithdrawalDate)) {
            withdrawnToday = 0.0;
            lastWithdrawalDate = today;
        }
    }
    
    public boolean withdraw(double amount) {
        if (status != AccountStatus.ACTIVE) {
            throw new IllegalStateException("Account is not active");
        }
        
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        
        if (amount > balance) {
            throw new IllegalStateException("Insufficient balance");
        }
        
        resetDailyLimitIfNeeded();
        
        if (withdrawnToday + amount > dailyWithdrawalLimit) {
            throw new IllegalStateException("Daily withdrawal limit exceeded. " +
                "Remaining: $" + (dailyWithdrawalLimit - withdrawnToday));
        }
        
        // All checks passed - perform withdrawal
        balance -= amount;
        withdrawnToday += amount;
        return true;
    }
    
    public void deposit(double amount) {
        if (status != AccountStatus.ACTIVE) {
            throw new IllegalStateException("Account is not active");
        }
        
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        
        balance += amount;
    }
    
    public boolean validatePin(String inputPin) {
        return pin.equals(inputPin);
    }
    
    public void changePin(String newPin) {
        if (newPin == null || newPin.length() != 4) {
            throw new IllegalArgumentException("PIN must be 4 digits");
        }
        this.pin = newPin;
    }
    
    public double getBalance() { return balance; }
    public AccountStatus getStatus() { return status; }
    public void setStatus(AccountStatus status) { this.status = status; }
    public String getAccountNumber() { return accountNumber; }
    public double getRemainingDailyLimit() {
        resetDailyLimitIfNeeded();
        return dailyWithdrawalLimit - withdrawnToday;
    }
}

// Complete CashDispenser with greedy algorithm
public class CashDispenser {
    private Map<Integer, Integer> denominations; // denomination -> count
    private List<Integer> availableDenominations;
    
    public CashDispenser() {
        this.denominations = new HashMap<>();
        this.availableDenominations = Arrays.asList(100, 50, 20, 10);
        
        // Initialize with some cash
        denominations.put(100, 10);
        denominations.put(50, 20);
        denominations.put(20, 50);
        denominations.put(10, 100);
    }
    
    public void loadCash(int denomination, int count) {
        if (!availableDenominations.contains(denomination)) {
            throw new IllegalArgumentException("Invalid denomination: " + denomination);
        }
        denominations.put(denomination, 
            denominations.getOrDefault(denomination, 0) + count);
    }
    
    public Map<Integer, Integer> dispenseCash(double amount) {
        if (amount % 10 != 0) {
            throw new IllegalArgumentException("Amount must be multiple of 10");
        }
        
        if (!hasSufficientCash(amount)) {
            throw new IllegalStateException("Insufficient cash in ATM");
        }
        
        // Greedy algorithm: use largest denominations first
        Map<Integer, Integer> dispensed = new HashMap<>();
        int remaining = (int) amount;
        
        // Create a copy to simulate dispensing
        Map<Integer, Integer> tempDenominations = new HashMap<>(denominations);
        
        for (int denom : availableDenominations) {
            int available = tempDenominations.getOrDefault(denom, 0);
            int needed = remaining / denom;
            int toDispense = Math.min(available, needed);
            
            if (toDispense > 0) {
                dispensed.put(denom, toDispense);
                tempDenominations.put(denom, available - toDispense);
                remaining -= toDispense * denom;
            }
        }
        
        if (remaining > 0) {
            throw new IllegalStateException("Cannot dispense exact amount with available denominations");
        }
        
        // Actually update denominations
        denominations = tempDenominations;
        return dispensed;
    }
    
    public boolean hasSufficientCash(double amount) {
        return getTotalCash() >= amount;
    }
    
    public double getTotalCash() {
        double total = 0;
        for (Map.Entry<Integer, Integer> entry : denominations.entrySet()) {
            total += entry.getKey() * entry.getValue();
        }
        return total;
    }
    
    public void displayCashStatus() {
        System.out.println("\n=== ATM Cash Status ===");
        for (int denom : availableDenominations) {
            int count = denominations.getOrDefault(denom, 0);
            System.out.println("$" + denom + " notes: " + count + 
                             " (Total: $" + (denom * count) + ")");
        }
        System.out.println("Total Cash: $" + getTotalCash());
        System.out.println("=====================\n");
    }
}

// Complete Transaction
public class Transaction {
    private String transactionId;
    private TransactionType type;
    private String accountNumber;
    private double amount;
    private LocalDateTime timestamp;
    private boolean success;
    private String message;
    
    public Transaction(String transactionId, TransactionType type, 
                       String accountNumber, double amount, 
                       boolean success, String message) {
        this.transactionId = transactionId;
        this.type = type;
        this.accountNumber = accountNumber;
        this.amount = amount;
        this.timestamp = LocalDateTime.now();
        this.success = success;
        this.message = message;
    }
    
    @Override
    public String toString() {
        return String.format("[%s] %s - %s: $%.2f - %s (%s)",
            transactionId,
            timestamp.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")),
            type,
            amount,
            success ? "SUCCESS" : "FAILED",
            message);
    }
    
    // Getters
    public String getTransactionId() { return transactionId; }
    public TransactionType getType() { return type; }
    public boolean isSuccess() { return success; }
}

// Complete ATM implementation
public class ATM {
    private String atmId;
    private ATMState state;
    private Card currentCard;
    private Account currentAccount;
    private CashDispenser cashDispenser;
    private Map<String, Account> accounts;
    private List<Transaction> transactionHistory;
    private int transactionCounter;
    
    public ATM(String atmId) {
        this.atmId = atmId;
        this.state = ATMState.IDLE;
        this.cashDispenser = new CashDispenser();
        this.accounts = new HashMap<>();
        this.transactionHistory = new ArrayList<>();
        this.transactionCounter = 0;
    }
    
    public void addAccount(Account account) {
        accounts.put(account.getAccountNumber(), account);
    }
    
    public void insertCard(Card card) {
        if (state != ATMState.IDLE) {
            throw new IllegalStateException("ATM is busy. Please wait.");
        }
        
        if (card == null) {
            throw new IllegalArgumentException("Invalid card");
        }
        
        if (card.isBlocked()) {
            System.out.println("Card is blocked due to too many incorrect PIN attempts.");
            System.out.println("Please contact your bank.");
            return;
        }
        
        this.currentCard = card;
        this.state = ATMState.CARD_INSERTED;
        System.out.println("Card inserted. Please enter your PIN.");
    }
    
    public boolean enterPin(String pin) {
        if (state != ATMState.CARD_INSERTED) {
            throw new IllegalStateException("Please insert card first");
        }
        
        String accountNumber = currentCard.getAccountNumber();
        
        if (!accounts.containsKey(accountNumber)) {
            System.out.println("Account not found");
            ejectCard();
            return false;
        }
        
        currentAccount = accounts.get(accountNumber);
        
        if (currentAccount.getStatus() != AccountStatus.ACTIVE) {
            System.out.println("Account is " + currentAccount.getStatus());
            ejectCard();
            return false;
        }
        
        boolean isValid = currentCard.validatePIN(pin, currentAccount.validatePin(pin) ? pin : "wrong");
        
        if (isValid && currentAccount.validatePin(pin)) {
            state = ATMState.AUTHENTICATED;
            System.out.println("PIN correct. Welcome!");
            return true;
        } else {
            int remaining = currentCard.getRemainingAttempts();
            
            if (remaining > 0) {
                System.out.println("Incorrect PIN. " + remaining + " attempts remaining.");
            } else {
                System.out.println("Card blocked due to too many incorrect attempts.");
                currentAccount.setStatus(AccountStatus.BLOCKED);
                ejectCard();
            }
            return false;
        }
    }
    
    public void withdraw(double amount) {
        if (state != ATMState.AUTHENTICATED) {
            throw new IllegalStateException("Please authenticate first");
        }
        
        state = ATMState.TRANSACTION_IN_PROGRESS;
        boolean success = false;
        String message = "";
        
        try {
            // Validate amount
            if (amount % 10 != 0) {
                throw new IllegalArgumentException("Amount must be multiple of $10");
            }
            
            // Check ATM has enough cash
            if (!cashDispenser.hasSufficientCash(amount)) {
                throw new IllegalStateException("ATM has insufficient cash");
            }
            
            // Try to withdraw from account (checks balance and daily limit)
            currentAccount.withdraw(amount);
            
            // Dispense cash
            Map<Integer, Integer> dispensed = cashDispenser.dispenseCash(amount);
            
            // Success!
            success = true;
            message = "Withdrawal successful";
            
            System.out.println("\n=== Withdrawal Successful ===");
            System.out.println("Amount: $" + amount);
            System.out.println("Dispensed notes:");
            for (Map.Entry<Integer, Integer> entry : dispensed.entrySet()) {
                System.out.println("  $" + entry.getKey() + " x " + entry.getValue());
            }
            System.out.println("Remaining balance: $" + currentAccount.getBalance());
            System.out.println("Daily limit remaining: $" + 
                             currentAccount.getRemainingDailyLimit());
            System.out.println("===========================\n");
            
        } catch (Exception e) {
            message = e.getMessage();
            System.out.println("Withdrawal failed: " + e.getMessage());
        } finally {
            recordTransaction(TransactionType.WITHDRAWAL, amount, success, message);
            state = ATMState.AUTHENTICATED;
        }
    }
    
    public void deposit(double amount) {
        if (state != ATMState.AUTHENTICATED) {
            throw new IllegalStateException("Please authenticate first");
        }
        
        state = ATMState.TRANSACTION_IN_PROGRESS;
        boolean success = false;
        String message = "";
        
        try {
            currentAccount.deposit(amount);
            success = true;
            message = "Deposit successful";
            
            System.out.println("\n=== Deposit Successful ===");
            System.out.println("Amount: $" + amount);
            System.out.println("New balance: $" + currentAccount.getBalance());
            System.out.println("========================\n");
            
        } catch (Exception e) {
            message = e.getMessage();
            System.out.println("Deposit failed: " + e.getMessage());
        } finally {
            recordTransaction(TransactionType.DEPOSIT, amount, success, message);
            state = ATMState.AUTHENTICATED;
        }
    }
    
    public double checkBalance() {
        if (state != ATMState.AUTHENTICATED) {
            throw new IllegalStateException("Please authenticate first");
        }
        
        double balance = currentAccount.getBalance();
        recordTransaction(TransactionType.BALANCE_INQUIRY, 0, true, "Balance inquiry");
        
        System.out.println("\n=== Balance Inquiry ===");
        System.out.println("Current balance: $" + balance);
        System.out.println("Daily withdrawal limit remaining: $" + 
                         currentAccount.getRemainingDailyLimit());
        System.out.println("=====================\n");
        
        return balance;
    }
    
    public void changePin(String oldPin, String newPin) {
        if (state != ATMState.AUTHENTICATED) {
            throw new IllegalStateException("Please authenticate first");
        }
        
        boolean success = false;
        String message = "";
        
        try {
            if (!currentAccount.validatePin(oldPin)) {
                throw new IllegalArgumentException("Incorrect old PIN");
            }
            
            currentAccount.changePin(newPin);
            success = true;
            message = "PIN changed successfully";
            
            System.out.println("\n=== PIN Changed ===");
            System.out.println("Your PIN has been changed successfully.");
            System.out.println("==================\n");
            
        } catch (Exception e) {
            message = e.getMessage();
            System.out.println("PIN change failed: " + e.getMessage());
        } finally {
            recordTransaction(TransactionType.PIN_CHANGE, 0, success, message);
        }
    }
    
    public void ejectCard() {
        System.out.println("Card ejected. Thank you!");
        currentCard = null;
        currentAccount = null;
        state = ATMState.IDLE;
    }
    
    private void recordTransaction(TransactionType type, double amount, 
                                   boolean success, String message) {
        String txnId = "TXN" + (++transactionCounter);
        String accountNum = currentAccount != null ? 
                           currentAccount.getAccountNumber() : "N/A";
        
        Transaction txn = new Transaction(txnId, type, accountNum, 
                                         amount, success, message);
        transactionHistory.add(txn);
    }
    
    public void printTransactionHistory() {
        System.out.println("\n=== Transaction History ===");
        for (Transaction txn : transactionHistory) {
            System.out.println(txn);
        }
        System.out.println("=========================\n");
    }
    
    public CashDispenser getCashDispenser() {
        return cashDispenser;
    }
}
```

## Demo and Testing (8 minutes)

```java
public class ATMDemo {
    public static void main(String[] args) {
        // Setup
        ATM atm = new ATM("ATM001");
        
        // Create accounts
        Account acc1 = new Account("ACC001", "1234", 5000);
        Account acc2 = new Account("ACC002", "5678", 1000);
        
        atm.addAccount(acc1);
        atm.addAccount(acc2);
        
        // Create cards
        Card card1 = new Card("CARD001", "ACC001");
        Card card2 = new Card("CARD002", "ACC002");
        
        // Show initial ATM cash status
        atm.getCashDispenser().displayCashStatus();
        
        System.out.println("\n========== Scenario 1: Successful Withdrawal ==========");
        atm.insertCard(card1);
        atm.enterPin("1234");
        atm.checkBalance();
        atm.withdraw(250);
        atm.ejectCard();
        
        System.out.println("\n========== Scenario 2: Wrong PIN Attempts ==========");
        atm.insertCard(card1);
        atm.enterPin("0000"); // Wrong
        atm.enterPin("1111"); // Wrong
        atm.enterPin("1234"); // Correct
        atm.withdraw(100);
        atm.ejectCard();
        
        System.out.println("\n========== Scenario 3: Insufficient Balance ==========");
        atm.insertCard(card2);
        atm.enterPin("5678");
        try {
            atm.withdraw(2000); // Only has $1000
        } catch (Exception e) {
            System.out.println("Expected error: " + e.getMessage());
        }
        atm.ejectCard();
        
        System.out.println("\n========== Scenario 4: Daily Limit ==========");
        atm.insertCard(card1);
        atm.enterPin("1234");
        atm.withdraw(500); // Total today: $750
        try {
            atm.withdraw(300); // Would exceed $1000 limit
        } catch (Exception e) {
            System.out.println("Expected error: " + e.getMessage());
        }
        atm.withdraw(250); // Should work ($750 + $250 = $1000)
        atm.ejectCard();
        
        System.out.println("\n========== Scenario 5: PIN Change ==========");
        atm.insertCard(card1);
        atm.enterPin("1234");
        atm.changePin("1234", "9999");
        atm.ejectCard();
        
        // Try with new PIN
        atm.insertCard(card1);
        atm.enterPin("9999");
        atm.checkBalance();
        atm.ejectCard();
        
        System.out.println("\n========== Scenario 6: Deposit ==========");
        atm.insertCard(card2);
        atm.enterPin("5678");
        atm.deposit(500);
        atm.checkBalance();
        atm.ejectCard();
        
        // Show final state
        atm.getCashDispenser().displayCashStatus();
        atm.printTransactionHistory();
    }
}
```

---

# Deep Dive: Why This Code is Good

## 1. **State Management Pattern**

Notice how ATM has clear states and transitions:

```java
// Bad approach - no state tracking
public void withdraw(double amount) {
    account.withdraw(amount);
    dispenser.dispense(amount);
}

// Good approach - state-aware
public void withdraw(double amount) {
    if (state != ATMState.AUTHENTICATED) {
        throw new IllegalStateException("Please authenticate first");
    }
    state = ATMState.TRANSACTION_IN_PROGRESS;
    try {
        // ... transaction logic
    } finally {
        state = ATMState.AUTHENTICATED; // Always restore state
    }
}
```

**Why this matters:** State prevents invalid operations (like withdrawing without authentication) and makes the system predictable.

## 2. **Transaction Atomicity Pattern**

Every operation follows this structure:

```java
boolean success = false;
String message = "";

try {
    // All validations first
    // Then state changes
    success = true;
    message = "Success reason";
} catch (Exception e) {
    message = e.getMessage();
    // Potentially rollback
} finally {
    recordTransaction(type, amount, success, message);
    // Always record what happened
}
```

**Why this matters:** You can't end up in partial states. Either the withdrawal fully succeeds or fully fails.

## 3. **Greedy Algorithm for Cash Dispensing**

```java
// Start with largest denominations
for (int denom : availableDenominations) {  // [100, 50, 20, 10]
    int available = tempDenominations.get(denom);
    int needed = remaining / denom;
    int toDispense = Math.min(available, needed);
    
    if (toDispense > 0) {
        dispensed.put(denom, toDispense);
        remaining -= toDispense * denom;
    }
}
```

**Why greedy works here:** We want minimum notes, and our denominations allow greedy to be optimal.

**Interview tip:** If asked "what if denominations were $1, $3, $4?", acknowledge greedy fails and mention dynamic programming would be needed.

## 4. **Daily Limit Reset Logic**

```java
private void resetDailyLimitIfNeeded() {
    LocalDate today = LocalDate.now();
    if (!today.equals(lastWithdrawalDate)) {
        withdrawnToday = 0.0;
        lastWithdrawalDate = today;
    }
}
```

**Why this matters:** Shows you think about time-based logic. Called before every withdrawal check, ensuring limits are current.

## 5. **Validation Layering**

Notice the order in `withdraw()`:

```java
// Layer 1: Input validation
if (amount % 10 != 0) throw...

// Layer 2: System constraints
if (!cashDispenser.hasSufficientCash(amount)) throw...

// Layer 3: Business rules
currentAccount.withdraw(amount);  // Checks balance, daily limit

// Layer 4: Physical operation
cashDispenser.dispenseCash(amount);
```

**Why this order:** Fail fast. Check cheapest validations first, expensive operations last.

---

# Common Patterns Across All Three Examples

## Pattern 1: **Composition Over Inheritance**

```java
// ❌ Bad: Deep inheritance
class ATM extends Machine extends Device extends PhysicalObject

// ✅ Good: Composition
class ATM {
    private CashDispenser cashDispenser;  // HAS-A
    private CardReader cardReader;        // HAS-A
    private Display display;              // HAS-A
}
```

## Pattern 2: **Single Responsibility Principle**

Each class has ONE reason to change:

- `CashDispenser` changes if cash handling logic changes
- `Account` changes if account rules change
- `ATM` changes if ATM workflow changes
- They don't interfere with each other

# Pattern 3: **Dependency Injection (Implicit)** 

```java
// Configuration is injected, not hardcoded
public ATM(String atmId) {
    this.cashDispenser = new CashDispenser();  // Could be injected
    this.accounts = new HashMap<>();
}

// Better for testing:
public ATM(String atmId, CashDispenser dispenser, Map<String, Account> accounts) {
    this.atmId = atmId;
    this.cashDispenser = dispenser;
    this.accounts = accounts;
}
```

**Why this matters:** In a real interview, if you have time, mention: "In production, I'd inject these dependencies for testability, but for this exercise I'll create them directly."

---

# Advanced Patterns & When to Use Them

## Pattern 4: **Strategy Pattern for Split Types**

Looking back at Splitwise, notice how we handled different split types:

```java
// We used inheritance
public abstract class Split {
    private User user;
    protected double amount;
}

public class EqualSplit extends Split { }
public class ExactSplit extends Split { }
public class PercentSplit extends Split { }

// The "strategy" is in how each calculates amount
```

**Alternative approach - Strategy Pattern:**

```java
public interface SplitStrategy {
    double calculateAmount(double totalAmount, int numberOfPeople);
}

public class EqualSplitStrategy implements SplitStrategy {
    public double calculateAmount(double totalAmount, int numberOfPeople) {
        return totalAmount / numberOfPeople;
    }
}

public class PercentSplitStrategy implements SplitStrategy {
    private double percent;
    
    public PercentSplitStrategy(double percent) {
        this.percent = percent;
    }
    
    public double calculateAmount(double totalAmount, int numberOfPeople) {
        return (totalAmount * percent) / 100.0;
    }
}

public class Split {
    private User user;
    private SplitStrategy strategy;
    
    public double calculateAmount(double totalAmount, int numberOfPeople) {
        return strategy.calculateAmount(totalAmount, numberOfPeople);
    }
}
```

**When to use which:**
- **Inheritance approach:** When types are fundamentally different and won't share behavior
- **Strategy pattern:** When you might want to swap algorithms at runtime or add new strategies frequently

**In interview:** Use inheritance for simplicity unless interviewer asks about extensibility.

---

## Pattern 5: **Factory Pattern for Vehicle/Split Creation**

```java
public class VehicleFactory {
    public static Vehicle createVehicle(VehicleType type, String licensePlate) {
        switch (type) {
            case BIKE:
                return new Bike(licensePlate);
            case CAR:
                return new Car(licensePlate);
            case TRUCK:
                return new Truck(licensePlate);
            default:
                throw new IllegalArgumentException("Unknown vehicle type");
        }
    }
}

// Usage
Vehicle vehicle = VehicleFactory.createVehicle(VehicleType.CAR, "ABC123");
```

**When to use:** 
- Creation logic is complex
- You want to centralize object creation
- You might add validation during creation

**Skip it when:** Objects are simple and created rarely. Don't over-engineer.

---

## Pattern 6: **Observer Pattern for Notifications**

Let's extend the Splitwise example with notifications:

```java
public interface ExpenseObserver {
    void onExpenseAdded(Expense expense);
    void onExpenseUpdated(Expense expense);
}

public class EmailNotifier implements ExpenseObserver {
    public void onExpenseAdded(Expense expense) {
        for (Split split : expense.getSplits()) {
            User user = split.getUser();
            if (!user.equals(expense.getPaidBy())) {
                sendEmail(user.getEmail(), 
                    "You owe $" + split.getAmount() + " for " + expense.getDescription());
            }
        }
    }
    
    public void onExpenseUpdated(Expense expense) {
        // Send update notifications
    }
    
    private void sendEmail(String email, String message) {
        System.out.println("Email to " + email + ": " + message);
    }
}

public class SMSNotifier implements ExpenseObserver {
    public void onExpenseAdded(Expense expense) {
        // Send SMS notifications
    }
    
    public void onExpenseUpdated(Expense expense) {
        // Send update SMS
    }
}

// Modified ExpenseManager
public class ExpenseManager {
    private List<ExpenseObserver> observers = new ArrayList<>();
    
    public void addObserver(ExpenseObserver observer) {
        observers.add(observer);
    }
    
    public Expense addExpense(...) {
        // ... expense creation logic ...
        
        // Notify observers
        for (ExpenseObserver observer : observers) {
            observer.onExpenseAdded(expense);
        }
        
        return expense;
    }
}

// Usage
ExpenseManager manager = new ExpenseManager();
manager.addObserver(new EmailNotifier());
manager.addObserver(new SMSNotifier());
```

**When interviewer asks:** "How would you add notifications?"

**Your response:** "I'd use the Observer pattern. The ExpenseManager notifies registered observers when expenses are added. This keeps notification logic separate from core expense logic and makes it easy to add new notification channels."

---

# Scenario-Based Problem Solving Frameworks

## Framework 1: **Rate Limiting / Throttling**

**Question:** "Add rate limiting to ATM - max 3 transactions per minute per card."

**Approach:**

```java
public class RateLimiter {
    private Map<String, Queue<LocalDateTime>> requestTimestamps;
    private int maxRequests;
    private Duration timeWindow;
    
    public RateLimiter(int maxRequests, Duration timeWindow) {
        this.requestTimestamps = new HashMap<>();
        this.maxRequests = maxRequests;
        this.timeWindow = timeWindow;
    }
    
    public boolean allowRequest(String key) {
        LocalDateTime now = LocalDateTime.now();
        
        // Get or create queue for this key
        Queue<LocalDateTime> timestamps = 
            requestTimestamps.computeIfAbsent(key, k -> new LinkedList<>());
        
        // Remove old timestamps outside the window
        LocalDateTime windowStart = now.minus(timeWindow);
        while (!timestamps.isEmpty() && timestamps.peek().isBefore(windowStart)) {
            timestamps.poll();
        }
        
        // Check if under limit
        if (timestamps.size() < maxRequests) {
            timestamps.offer(now);
            return true;
        }
        
        return false;
    }
}

// In ATM class
public class ATM {
    private RateLimiter rateLimiter;
    
    public ATM(String atmId) {
        // ... existing code ...
        this.rateLimiter = new RateLimiter(3, Duration.ofMinutes(1));
    }
    
    public void withdraw(double amount) {
        if (!rateLimiter.allowRequest(currentCard.getCardNumber())) {
            throw new IllegalStateException("Rate limit exceeded. Please wait.");
        }
        
        // ... existing withdrawal logic ...
    }
}
```

**Key insight:** Use a sliding window with timestamps. Clean old entries before checking.

---

## Framework 2: **Concurrency / Thread Safety**

**Question:** "What if multiple users access parking lot simultaneously?"

**Approach:**

```java
public class ParkingLot {
    private List<Floor> floors;
    private Map<String, Ticket> activeTickets;
    private final Object lock = new Object();  // Lock for critical sections
    
    public Ticket parkVehicle(Vehicle vehicle) {
        synchronized (lock) {  // Synchronize the entire operation
            // Search for spot
            for (Floor floor : floors) {
                ParkingSpot spot = floor.findAvailableSpot(vehicle);
                
                if (spot != null) {
                    // Double-check spot is still available
                    synchronized (spot) {
                        if (spot.isAvailable()) {
                            spot.parkVehicle(vehicle);
                            
                            String ticketId = "T" + (++ticketCounter);
                            Ticket ticket = new Ticket(ticketId, vehicle, spot);
                            activeTickets.put(ticketId, ticket);
                            
                            return ticket;
                        }
                    }
                }
            }
            
            throw new IllegalStateException("Parking lot is full");
        }
    }
}
```

**Better approach for high concurrency - use ConcurrentHashMap and atomic operations:**

```java
public class ParkingLot {
    private List<Floor> floors;
    private ConcurrentHashMap<String, Ticket> activeTickets;
    private AtomicInteger ticketCounter;
    
    public ParkingLot(int numFloors, int spotsPerFloor) {
        this.floors = new CopyOnWriteArrayList<>();  // Thread-safe list
        this.activeTickets = new ConcurrentHashMap<>();
        this.ticketCounter = new AtomicInteger(0);
        initializeFloors(numFloors, spotsPerFloor);
    }
}
```

**In interview:** Mention concurrency concerns, but say "For this exercise, I'll assume single-threaded access. In production, I'd use synchronized blocks or concurrent collections."

---

## Framework 3: **Caching / Performance Optimization**

**Question:** "Parking lot has 10,000 spots. How do you make findAvailableSpot faster?"

**Current approach - O(n):**
```java
public ParkingSpot findAvailableSpot(Vehicle vehicle) {
    for (ParkingSpot spot : spots) {  // Linear search
        if (spot.isAvailable() && spot.canFitVehicle(vehicle)) {
            return spot;
        }
    }
    return null;
}
```

**Optimized approach - maintain indices:**

```java
public class Floor {
    private int floorNumber;
    private List<ParkingSpot> spots;
    
    // Index: spotType -> available spots
    private Map<SpotType, Queue<ParkingSpot>> availableSpotsByType;
    
    public Floor(int floorNumber) {
        this.floorNumber = floorNumber;
        this.spots = new ArrayList<>();
        this.availableSpotsByType = new HashMap<>();
        
        // Initialize queues
        for (SpotType type : SpotType.values()) {
            availableSpotsByType.put(type, new LinkedList<>());
        }
    }
    
    public void addSpot(ParkingSpot spot) {
        spots.add(spot);
        // Add to available queue
        availableSpotsByType.get(spot.getType()).offer(spot);
    }
    
    public ParkingSpot findAvailableSpot(Vehicle vehicle) {
        // Determine required spot type
        SpotType requiredType = getRequiredSpotType(vehicle);
        
        Queue<ParkingSpot> availableSpots = availableSpotsByType.get(requiredType);
        
        // Get first available spot - O(1) instead of O(n)
        ParkingSpot spot = availableSpots.poll();
        
        if (spot != null && spot.isAvailable()) {
            return spot;
        }
        
        // Spot was taken by someone else, try next
        return findAvailableSpot(vehicle);  // Recursive retry
    }
    
    public void markSpotAvailable(ParkingSpot spot) {
        availableSpotsByType.get(spot.getType()).offer(spot);
    }
    
    private SpotType getRequiredSpotType(Vehicle vehicle) {
        switch (vehicle.getType()) {
            case BIKE: return SpotType.SMALL;
            case CAR: return SpotType.MEDIUM;
            case TRUCK: return SpotType.LARGE;
            default: throw new IllegalArgumentException("Unknown vehicle type");
        }
    }
}
```

**Trade-off discussion:**
- **Space:** Extra memory for queues
- **Time:** O(1) lookup instead of O(n)
- **Complexity:** More code to maintain consistency

**In interview:** "I could optimize this by maintaining available spot queues per type. This trades space for time - O(1) lookup instead of O(n) search. For 10,000 spots, this is worth it."

---

# Real Interview Scenarios & How to Handle Them

## Scenario: "You're Running Out of Time"

**45 minutes left, you've only written skeleton code.**

**Strategy:**
1. **Prioritize the happy path** - Get one complete flow working
2. **Hardcode edge cases** - Add TODO comments
3. **Communicate:** "I'm going to focus on getting withdrawal working end-to-end, then add error handling if we have time"

**Example:**
```java
public void withdraw(double amount) {
    // TODO: Add validation for amount
    // TODO: Check ATM has cash
    // TODO: Handle daily limits
    
    // For now, just the happy path:
    currentAccount.balance -= amount;
    cashDispenser.dispenseCash(amount);
    
    System.out.println("Withdrawn: $" + amount);
}
```

**Then say:** "This handles the core flow. Given more time, I'd add validation here, here, and here [point to TODOs]."

---

## Scenario: "Interviewer Keeps Adding Requirements"

**After 30 minutes:** "Now add premium parking spots that can be reserved."

**Strategy:**
1. **Acknowledge:** "Good requirement. Let me think about where this fits."
2. **Design first:** "I'd add a SpotCategory enum and reservation system"
3. **Quick sketch:**

```java
public enum SpotCategory {
    REGULAR,
    PREMIUM,
    HANDICAPPED
}

public class ParkingSpot {
    private SpotCategory category;
    private Reservation reservation;  // null if not reserved
    
    public boolean isAvailableFor(Vehicle vehicle, String userId) {
        if (!isAvailable()) return false;
        
        // If premium and reserved, check reservation
        if (category == SpotCategory.PREMIUM && reservation != null) {
            return reservation.getUserId().equals(userId) &&
                   reservation.isValid();
        }
        
        return canFitVehicle(vehicle);
    }
}

public class Reservation {
    private String userId;
    private LocalDateTime startTime;
    private LocalDateTime endTime;
    
    public boolean isValid() {
        LocalDateTime now = LocalDateTime.now();
        return now.isAfter(startTime) && now.isBefore(endTime);
    }
    
    public String getUserId() { return userId; }
}
```

**Then say:** "I've sketched the structure. Given our time, should I implement this fully or continue with other features?"

---

## Scenario: "Interviewer Asks About Scale"

**Question:** "What if this needs to handle 1 million parking spots across 100 cities?"

**Your response framework:**

1. **Current limitations:**
   - "Right now, everything is in-memory - won't scale"
   - "Single server can't handle distributed locations"

2. **Database layer:**
   - "I'd use a database (PostgreSQL/MySQL) for persistence"
   - "Tables: parking_lots, floors, spots, tickets, transactions"
   - "Index on spot status and type for fast queries"

3. **Distributed system:**
   - "Each parking lot could be a separate service"
   - "Central reservation system coordinates across locations"
   - "Use message queues (RabbitMQ/Kafka) for async updates"

4. **Caching:**
   - "Redis for available spot counts per lot"
   - "Cache invalidation when spots are taken/freed"

5. **API layer:**
   ```
   POST /api/lots/{lotId}/park
   POST /api/lots/{lotId}/unpark
   GET  /api/lots/nearby?lat=X&lon=Y
   GET  /api/lots/{lotId}/availability
   ```

**Key:** Show you understand the difference between coding exercise and production system, but don't over-design for the 60-minute problem.

---

# Mental Checklist: 5 Minutes Before Time's Up

```
✓ Does my code compile/run?
✓ Have I demonstrated at least one complete user flow?
✓ Are my class names clear and meaningful?
✓ Have I handled at least 2-3 edge cases?
✓ Can I explain every design decision?
✓ Is there a simple way to demo/test this?
```

If any answer is "no", fix that instead of adding features.

---

# Common Mistakes & How to Avoid Them

## Mistake 1: **God Classes**

**Bad:**
```java
public class ParkingLot {
    // 500 lines of code
    public void parkVehicle() { }
    public void calculateFee() { }
    public void processPayment() { }
    public void sendReceipt() { }
    public void updateDisplay() { }
    public void manageEmployee() { }
    // ... everything!
}
```

**Fix:** Break into focused classes
```java
public class ParkingLot { }        // Orchestration
public class FeeCalculator { }     // Fee logic
public class PaymentProcessor { }  // Payment
public class DisplayBoard { }      // Display
```

---

## Mistake 2: **Premature Abstraction**

**Bad:**
```java
// Only have Car and Bike
public interface VehicleFactory { }
public class AbstractVehicleFactoryProducer { }
public class VehicleFactoryFactoryBean { }
```

**Better:**
```java
// Simple, clear, extensible
public abstract class Vehicle {
    protected VehicleType type;
}

public class Car extends Vehicle { }
public class Bike extends Vehicle { }
```

**Rule:** Only abstract when you have 3+ similar things or clear variation point.

---

## Mistake 3: **No Error Messages**

**Bad:**
```java
if (amount > balance) {
    throw new Exception();
}
```

**Good:**
```java
if (amount > balance) {
    throw new InsufficientBalanceException(
        "Cannot withdraw $" + amount + 
        ". Available balance: $" + balance
    );
}
```

---

## Mistake 4: **Magic Numbers**

**Bad:**
```java
if (attempts > 3) {
    blockCard();
}
```

**Good:**
```java
private static final int MAX_PIN_ATTEMPTS = 3;

if (attempts > MAX_PIN_ATTEMPTS) {
    blockCard();
}
```

---

## Mistake 5: **Not Testing As You Go**

**Bad approach:**
- Write all classes
- "Now let me test..."
- Realize nothing works
- 10 minutes left to debug

**Good approach:**
- Write `ParkingSpot` → Test it immediately
- Write `Floor` → Test with ParkingSpot
- Write `ParkingLot` → Test complete flow
- Catch issues early

---

# Final Pro Tips

## 1. **Communicate Your Thought Process**

```
"I'm creating a Card class to represent the physical ATM card.
It will track PIN attempts because cards can get blocked.
I'm separating this from Account because one account could 
have multiple cards in a real system."
```

Even if obvious to you, say it out loud.

## 2. **Use Examples to Clarify**

```
"For the split calculation - if Alice pays $100 for dinner 
with Bob and Charlie, equal split means each person owes $33.33. 
The payer (Alice) doesn't owe anyone, but Bob owes Alice $33.33 
and Charlie owes Alice $33.33. Does that match your expectation?"
```

## 3. **Know When to Simplify**

```
Interviewer: "Should we handle currency conversion?"
You: "That's an interesting requirement. For this exercise,
shall I assume single currency and focus on the core parking 
logic? I can explain how I'd add currency support if needed."
```

## 4. **Leave Hooks for Extension**

```java
public class ParkingFeeCalculator {
    // Easy to add time-based pricing later
    private Map<VehicleType, Double> hourlyRates;
    
    public double calculateFee(Ticket ticket, LocalDateTime exitTime) {
        // Current: simple hourly rate
        // Future: could add peak hour pricing, weekend rates, etc.
        return hours * getHourlyRate(ticket.getVehicle().getType());
    }
}
```

## 5. **One Good Demo is Worth Thousand Words**

Instead of explaining your code, run a scenario:

```java
System.out.println("=== Complete User Journey ===");
Card card = new Card("CARD001", "ACC001");
atm.insertCard(card);                    // "Card inserted"
atm.enterPin("1234");                    // "PIN correct. Welcome!"
atm.checkBalance();                       // "Balance: $5000"
atm.withdraw(250);                        // Shows notes dispensed
atm.deposit(100);                         // "New balance: $4850"
atm.ejectCard();                          // "Thank you!"
```

Shows everything works in 6 lines.

---

# Summary: Your 75-Minute Game Plan

**0-10 min:** Clarify & Design
- Ask questions
- Identify entities
- Sketch relationships
- Get interviewer buy-in

**10-25 min:** Build Skeleton
- All classes with empty methods
- Enums and constants
- Make it compile
- Show structure

**25-60 min:** Implement Core Flow
- One complete user journey
- Add validations as you go
- Test each piece
- Handle obvious edge cases

**60-70 min:** Add Features / Edge Cases
- Second user flow if time
- Error handling
- Nice-to-haves

**70-75 min:** Demo & Cleanup
- Run a complete scenario
- Clean up formatting
- Add key comments
- Prepare to explain

This gives you buffer time and ensures you always have *something working* to show.
