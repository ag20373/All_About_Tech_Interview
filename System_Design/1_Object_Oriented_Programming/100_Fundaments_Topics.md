# Section 1: OOPs Fundamentals (Questions 1–8)
## 1. What is Object-Oriented Programming (OOP)?
### 1. Simple Explanation (Restaurant Example)
Socho tumhara ek bada restaurant hai. Agar ek hi insaan (Chef) sab kuch kare—order lena, khana banana, bill banana, aur safai karna—toh restaurant mein chaos mach jayega aur kuch bhi manage nahi hoga.

Isliye hum restaurant ko alag-alag **roles (Classes)** aur **staff members (Objects)** mein baant dete hain:
- **Waiter:** Sirf order leta hai aur khana serve karta hai.
- **Chef:** Sirf khana banata hai (customer ko nahi pata ki chef andar kaunse secret masale daal raha hai — isse **Encapsulation** aur **Abstraction** kehte hain).
- **Manager:** Sabko supervise karta hai.

Har ek staff member ka apna kaam (Methods) aur apni details (Properties jaise Name, ID) hoti hain. Jab sab milkar kaam karte hain, toh restaurant smoothly chalta hai. Isi tareeke se real-world cheezon ko code mein model karne ko **OOP** kehte hain.

### 2. Technical Definition
**Object-Oriented Programming (OOP)** ek programming paradigm (tareeka) hai jo pure software ko functions aur logic ke bajaye **"Objects"** aur **"Classes"** ke around design karta hai.

- **Class:** Ek blueprint ya template hota hai (jaise restaurant ka Menu card ya Dish ki recipe).
- **Object:** Us class ka ek real-world instance hota hai (jaise us recipe se bani hui asli Paneer Tikka ki plate).

OOP ke **4 main pillars** hote hain: **Encapsulation** (data aur methods ko ek saath bandhna), **Abstraction** (unnecessary details chhupana), **Inheritance** (ek class ki properties doosri class ko dena), aur **Polymorphism** (ek hi cheez ka alag-alag roop mein kaam karna).

### 4. C# Code
```csharp
using System;

// 1. Class (Blueprint for a Dish in a Restaurant)
public class Dish
{
    // Properties (Data)
    public string Name { get; set; }
    public double Price { get; set; }

    // Constructor
    public Dish(string name, double price)
    {
        Name = name;
        Price = price;
    }

    // Method (Behavior/Action)
    public void Serve()
    {
        Console.WriteLine($"Serving {Name} - Price: Rs. {Price}");
    }
}

class Program
{
    static void Main()
    {
        // 2. Objects (Real instances created from the Dish class)
        Dish pizza = new Dish("Farmhouse Pizza", 399);
        Dish kulcha = new Dish("Amritsari Kulcha", 120);

        // Calling methods on objects
        pizza.Serve();
        kulcha.Serve();
    }
}
```
### 5. Ven Diagram
```text
OOP (Object-Oriented Programming)
      +---------------------------------------------+
      |                                             |
      |    +-----------------+  +---------------+   |
      |    |   Data / State  |  |   Behavior    |   |
      |    |  (Properties)   |  |  (Methods)    |   |
      |    |                 |  |               |   |
      |    |        +--------+--+-------+       |   |
      |    |        |      OBJECT       |       |   |
      |    |        | (Class Instance)  |       |   |
      |    +--------+-------------------+-------+   |
      |                      |                      |
      |        Built on 4 Core Pillars:             |
      |   [Encapsulation]      [Abstraction]        |
      |   [Inheritance]        [Polymorphism]       |
      +---------------------------------------------+
```

## 2. What are the four fundamental pillars of OOP?
### 1. Simple Explanation (Restaurant Example)
Ek restaurant ko chalane ke 4 golden rules samjho, jo bilkul OOP ke 4 pillars ki tarah kaam karte hain:

1. **Encapsulation (Cash Counter & Kitchen Safety):** Restaurant ka cash box aur secret masala recipe ek safe jagah band rehte hain. Koi bhi customer aakar directly cash box se paise nahi nikaal sakta; uske liye ek proper process (Cashier) hota hai. Data ko secure rakhna hi Encapsulation hai.
2. **Abstraction (Menu Card):** Customer ko sirf Menu Card dikhta hai (Dish ka naam aur price). Kitchen mein aag kaise jal rahi hai ya chopping kaise ho rahi hai, customer ko usse koi matlab nahi. Sirf zaroori cheez dikhana aur complexity chhupana Abstraction hai.
3. **Inheritance (Franchise / Branch):** Agar tumhare restaurant ki ek nayi branch khulti hai, toh usse purani branch ke saare rules, menu, aur brand name mil jate hain (Parent to Child), aur woh apne kuch naye local dishes bhi add kar sakti hai.
4. **Polymorphism (Chef ka Kaam):** Jab tum Chef ko bolte ho `"PrepareOrder()"`, toh woh order ke hisaab se alag-alag kaam karta hai—agar Pizza order hua toh bake karega, agar Chai order hui toh boil karega. Command ek hi hai (`PrepareOrder`), par roop (behavior) alag-alag hain.

### 2. Technical Definition
Object-Oriented Programming (OOP) ke **4 fundamental pillars** hain jo code ko modular, reusable, secure, aur scalable banate hain:

1. **Encapsulation:** Data (variables/fields) aur us data par kaam karne wale methods ko ek single unit (**Class**) mein bind karna, aur `private` access modifiers ke zariye direct access ko restrict karna.
2. **Abstraction:** Internal implementation details ko user se hide karna aur sirf essential functionality ko expose karna (C# mein `abstract` classes aur `interfaces` ke zariye achieve hota hai).
3. **Inheritance:** Ek class (Derived/Child class) ka doosri class (Base/Parent class) ki properties aur methods ko acquire karna, jisse code reusability badhti hai.
4. **Polymorphism:** "Many Forms" — ek hi method ya interface ka alag-alag classes ya contexts mein alag-alag tareeke se behave karna (Compile-time **Method Overloading** aur Run-time **Method Overriding**).

### 4. C# Code
```csharp
using System;

// 2. ABSTRACTION: Hiding internal cooking steps, exposing only Prepare()
public abstract class MenuItem
{
    // 1. ENCAPSULATION: Private field protected via public property
    private double _price;
    public string DishName { get; set; }

    public double Price
    {
        get { return _price; }
        set
        {
            if (value > 0) _price = value; // Validation protects data
        }
    }

    public abstract void Prepare(); // Abstract method
}

// 3. INHERITANCE: Pizza inherits properties from MenuItem
public class Pizza : MenuItem
{
    // 4. POLYMORPHISM: Overriding Prepare() for Pizza
    public override void Prepare()
    {
        Console.WriteLine($"Baking {DishName} in the oven. Price: Rs. {Price}");
    }
}

// 3. INHERITANCE: Beverage also inherits from MenuItem
public class Beverage : MenuItem
{
    // 4. POLYMORPHISM: Overriding Prepare() differently for Beverage
    public override void Prepare()
    {
        Console.WriteLine($"Chilling and pouring {DishName}. Price: Rs. {Price}");
    }
}

class Program
{
    static void Main()
    {
        MenuItem item1 = new Pizza { DishName = "Farmhouse Pizza", Price = 399 };
        MenuItem item2 = new Beverage { DishName = "Cold Coffee", Price = 149 };

        // Same method call, different behaviors (Polymorphism)
        item1.Prepare();
        item2.Prepare();
    }
}
```
5. Venn Diagram
```text
               +---------------------------------------+
               |             ENCAPSULATION             |
               |   (Bundles Data + Methods Safely)     |
               +-------------------+-------------------+
                                   |
    +------------------------------+------------------------------+
    |                              |                              |
    v                              v                              v
+-----------------------+  +---------------+  +-----------------------+
|      ABSTRACTION      |  |  4 PILLARS    |  |      INHERITANCE      |
| (Hides Complexity,    |  |   OF OOP      |  | (Reuses Parent Code   |
|  Shows Essentials)    |  |  (Core Logic) |  |  in Child Classes)    |
+-----------+-----------+  +-------+-------+  +-----------+-----------+
            |                      |                      |
            +----------------------+----------------------+
                                   |
                                   v
               +---------------------------------------+
               |             POLYMORPHISM              |
               |  (One Interface, Multiple Behaviors)  |
               +---------------------------------------+
```

## 3. What is a class? Explain with an example.

### 1. Simple Explanation (Restaurant Example)
Socho tumhare restaurant ke kitchen mein ek **Recipe Card** rakha hai—jaise *"Paneer Tikka Recipe"*.
Us card par likha hai ki kaunse ingredients lagenge (**Properties/Fields**: Paneer, Dahi, Masale) aur isse kaise banana hai (**Methods**: Marinate karna, Tandoor mein grill karna).

Ab dhyan se samjho: **Recipe Card khud khaya nahi ja sakta!** Woh sirf ek blueprint ya naksha hai. Lekin us ek Recipe Card ko dekh kar chef 10 alag-alag plates (Objects) bana sakta hai. 

Programming mein wahi **Recipe Card = Class** hota hai, aur usse bani hui asli plates **Objects** hoti hain.

### 2. Technical Definition
**Class** ek user-defined blueprint, template, ya prototype hota hai jisse **Objects** create kiye jaate hain.

- Yeh ek logical entity hai, physical nahi—matlab jab tak aap class ka object nahi banate, tab tak yeh RAM (memory) mein koi space occupy nahi karti.
- Ek class ke andar **Data Members** (fields/properties jo object ka state batate hain) aur **Member Functions** (methods jo object ka behavior/action define karte hain) ek saath encapsulated rehte hain.

### 4. C# Code
```csharp
using System;

// Defining a Class (Blueprint / Recipe Card)
public class RestaurantOrder
{
    // Data Members / Properties (State of the order)
    public int OrderId { get; set; }
    public string CustomerName { get; set; }
    public string DishName { get; set; }
    public int Quantity { get; set; }

    // Member Function / Method (Behavior / Action)
    public void PrintReceipt()
    {
        Console.WriteLine($"Order #{OrderId} | Customer: {CustomerName} | Item: {Quantity}x {DishName}");
    }
}

class Program
{
    static void Main()
    {
        // Creating Objects (Real instances) from the Class blueprint
        RestaurantOrder order1 = new RestaurantOrder
        {
            OrderId = 101,
            CustomerName = "Amit",
            DishName = "Amritsari Kulcha",
            Quantity = 2
        };

        RestaurantOrder order2 = new RestaurantOrder
        {
            OrderId = 102,
            CustomerName = "Rahul",
            DishName = "Margherita Pizza",
            Quantity = 1
        };

        // Using the class method through objects
        order1.PrintReceipt();
        order2.PrintReceipt();
    }
}
```
### 5. Ven Diagram
```text
          +-----------------------+       +-----------------------+
          |         CLASS         |       |        OBJECT         |
          |  (Blueprint/Template) |       |   (Real Instance)     |
          |                       |       |                       |
          | - Logical Entity      |       | - Physical Entity     |
          | - Takes NO Memory     |       | - Occupies RAM Memory |
          | - Declared Once       |       | - Created Many Times  |
          |          +------------+-------+------------+          |
          |          |        SHARED STRUCTURE         |          |
          |          | - Properties / Fields (Data)    |          |
          |          | - Methods / Behaviors (Actions) |          |
          |          | - Access Modifiers              |          |
          +----------+---------------------------------+----------+
```

## 4. What is an object? How is it different from a class?

### 1. Simple Explanation (Restaurant Example)
Restaurant ke kitchen mein ek **Pizza ka Blueprint / Recipe** rakha hai (ki dough kaise banega, sauce kitni dalegi, aur kitni der bake hoga). Yeh recipe sirf ek idea ya design hai — isse **Class** kehte hain.

Ab jab customer order deta hai aur chef us recipe ko follow karke ek **garma-garam asli Pizza plate mein ready karke table par rakhta hai**, toh woh asli pizza ek **Object** hai.

**Fark ekdum simple hai:**
- **Class (Recipe):** Ek hi baar likhi jati hai, jagah nahi gherti (kitchen drawer mein ek kagaz hai), aur isse khaya nahi ja sakta.
- **Object (Asli Pizza):** Ek hi recipe se 50 alag-alag pizzas (Objects) ban sakte hain, har pizza table par apni jagah (Memory) gherta hai, aur har pizza ki apni state ho sakti hai (jaise ek mein Extra Cheese hai, doosre mein Olives).

### 2. Technical Definition
**Object** ek **Class** ka real-world, physical instance hota hai. Jab kisi class ko instantiate (`new` keyword use karke) kiya jata hai, tab ek Object banta hai.

Har Object ke paas 3 cheezein hoti hain:
1. **State:** Uski properties ki values (e.g., `TableNumber = 5`, `BillAmount = 450`).
2. **Behavior:** Woh actions jo woh kar sakta hai (e.g., `ServeFood()`, `GenerateBill()`).
3. **Identity:** Ek unique naam ya memory reference jo usse baaki objects se alag banata hai.

**Class vs. Object (Key Differences):**
- **Nature:** Class ek *logical* blueprint/template hai, jabki Object ek *physical* real-world entity hai.
- **Memory Allocation:** Class declare karne par RAM mein memory allocate nahi hoti; Object create karne par heap memory allocate hoti hai.
- **Creation:** Class ek baar define hoti hai, jabki us ek class se multiple Objects create kiye ja sakte hain.

### 4. C# Code
```csharp
using System;

// CLASS: Blueprint for a Restaurant Table (No memory allocated yet)
public class DiningTable
{
    // Properties (State)
    public int TableNumber { get; set; }
    public int Capacity { get; set; }
    public bool IsOccupied { get; set; }

    // Method (Behavior)
    public void BookTable()
    {
        IsOccupied = true;
        Console.WriteLine($"Table #{TableNumber} (Seats: {Capacity}) is now booked!");
    }
}

class Program
{
    static void Main()
    {
        // OBJECT 1: Real instance created in memory using 'new'
        DiningTable table1 = new DiningTable
        {
            TableNumber = 1,
            Capacity = 4,
            IsOccupied = false
        };

        // OBJECT 2: Another independent instance from the same Class
        DiningTable table2 = new DiningTable
        {
            TableNumber = 2,
            Capacity = 2,
            IsOccupied = false
        };

        // Modifying Object 1 does NOT affect Object 2
        table1.BookTable();
        Console.WriteLine($"Is Table #2 occupied? {table2.IsOccupied}"); // False
    }
}
```

### 5. Ven Diagram
```text
+-----------------------+       +-----------------------+
          |         CLASS         |       |        OBJECT         |
          |  (Design / Blueprint) |       |   (Working Instance)  |
          |                       |       |                       |
          | - Logical Concept     |       | - Real Entity         |
          | - Zero RAM Usage      |       | - Uses Heap Memory    |
          | - Defined Once        |       | - Created Many Times  |
          | - Holds Rules/Schema  |       | - Holds Actual Values |
          |          +------------+-------+------------+          |
          |          |        COMMON CONNECTION        |          |
          |          | - Share Same Properties/Fields  |          |
          |          | - Share Same Methods/Actions    |          |
          |          | - Part of OOP Architecture      |          |
          +----------+---------------------------------+----------+

```

## 5. What are state, behavior, and identity of an object?

### 1. Simple Explanation (Restaurant Example)
Socho tumhare restaurant mein ek **Waiter** kaam karta hai. Uss ek Waiter (Object) ko hum 3 hisson mein samajh sakte hain:

1. **State (Uski Current Condition / Details):** Waiter ka naam kya hai (`Rahul`), uski shift kaunsi hai (`Evening`), aur abhi uske paas kitne orders hain (`3 active tables`). Yeh sab uski current **State** hai—jo din bhar badalti rehti hai (jaise free se busy hona).
2. **Behavior (Woh Kya Kaam Kar Sakta Hai):** Waiter order le sakta hai (`TakeOrder()`), khana serve kar sakta hai (`ServeFood()`), aur bill la sakta hai (`BringBill()`). Yeh uske actions ya **Behavior** hain.
3. **Identity (Uski Unique Pehchan):** Maan lo restaurant mein **Rahul** naam ke 2 waiters hain, dono evening shift mein hain aur dono ke paas 3 orders hain (matlab State aur Behavior bilkul same hain). Phir bhi un dono ka **Employee ID** (`EMP-101` vs `EMP-102`) alag hoga. Yahi unique pehchan unki **Identity** hai.

### 2. Technical Definition
OOP mein har **Object** ke 3 fundamental characteristics hote hain:

1. **State:** Object ke attributes/properties aur unmein store ki gayi current values ko **State** kehte hain. Yeh fields ya properties ke zariye represent hoti hai aur methods execute hone par change ho sakti hai.
2. **Behavior:** Woh operations, actions, ya tasks jo ek object perform kar sakta hai (ya jo us par perform kiye ja sakte hain). Yeh **Methods** ke zariye define hota hai aur object ki state ko read ya modify karta hai.
3. **Identity:** Ek unique property ya memory reference (address) jo har object ko doosre objects se distinctly differentiate karta hai, chahe unki state aur behavior 100% identical kyun na hon. C# mein `Object.ReferenceEquals()` ya unique IDs se identity check hoti hai.

### 4. C# Code
```csharp
using System;

public class Waiter
{
    // 3. IDENTITY: Unique ID / Memory Reference distinguishing this object
    public int EmployeeId { get; }

    // 1. STATE: Attributes holding current values
    public string Name { get; set; }
    public int ActiveTables { get; private set; }

    public Waiter(int employeeId, string name)
    {
        EmployeeId = employeeId;
        Name = name;
        ActiveTables = 0;
    }

    // 2. BEHAVIOR: Methods defining actions that change/use the State
    public void AssignTable()
    {
        ActiveTables++;
        Console.WriteLine($"[ID: {EmployeeId}] {Name} took a new table. Active Tables: {ActiveTables}");
    }

    public void CompleteTable()
    {
        if (ActiveTables > 0) ActiveTables--;
        Console.WriteLine($"[ID: {EmployeeId}] {Name} cleared a table. Active Tables: {ActiveTables}");
    }
}

class Program
{
    static void Main()
    {
        // Two objects with the SAME name (similar state) and SAME behavior
        Waiter waiter1 = new Waiter(101, "Rahul");
        Waiter waiter2 = new Waiter(102, "Rahul");

        // Performing Behavior (changes State)
        waiter1.AssignTable();
        waiter2.AssignTable();

        // Checking Identity (Are they the exact same object in memory?)
        Console.WriteLine($"Same Object Identity? {Object.ReferenceEquals(waiter1, waiter2)}"); // False
    }
}
```

### 5. Ven Diagram
```text
+-------------------------------+
                    |             STATE             |
                    |  (Properties & Current Data)  |
                    |  e.g., Name="Rahul", Tables=1 |
                    +---------------+---------------+
                                    |
         +--------------------------+--------------------------+
         |                          |                          |
         v                          v                          v
+--------------------+     +-----------------+     +--------------------+
|      BEHAVIOR      |     |   OOP OBJECT    |     |      IDENTITY      |
| (Methods/Actions)  |     | (Core Existence)|     | (Unique Reference) |
| e.g., AssignTable()|     |  In Heap Memory |     | e.g., EmpId=101 /  |
|   CompleteTable()  |     |                 |     |   Memory Address   |
+---------+----------+     +--------+--------+     +---------+----------+
          |                         |                        |
          +-------------------------+------------------------+
                                    |
            (Behavior modifies State; Identity keeps it unique)
```

## 6. What are the advantages and disadvantages of OOP?

### 1. Simple Explanation (Restaurant Example)
Socho tum ek chhota sa **Chai-Pakora ka thela (stall)** chala rahe ho, aur doosri taraf ek **bada Multi-Cuisine Restaurant** chala rahe ho.

**Advantages (OOP ke Faayde - Bada Restaurant System):**
- **Easy Management (Modularity):** Kitchen, Billing, aur Cleaning ke alag departments (Classes) hain. Agar billing machine kharab ho jaye, toh kitchen mein khana banna band nahi hota.
- **Reusability (Franchise Model):** Ek baar tumne "Pizza Recipe" (Class) bana li, toh usi recipe ko reuse karke 100 pizzas bana sakte ho, ya nayi branch mein same system copy kar sakte ho.
- **Security (Encapsulation):** Cash counter aur secret masala drawer locked rehta hai; har koi haath nahi laga sakta.

**Disadvantages (OOP ke Nuksaan):**
- **Overkill for Small Tasks:** Agar tumhe sirf ek cup chai banani hai (chhota program), toh uske liye poora restaurant setup karna—Waiter, Manager, Menu Card, aur Billing system banana—time aur jagah (Memory) ki barbaadi hai.
- **Slow & Heavy:** Zyada rules, layers, aur staff hone ki wajah se kaam thoda slow ho sakta hai aur zyada kharcha (CPU/RAM overhead) aata hai.

### 2. Technical Definition
**Object-Oriented Programming (OOP)** bade aur complex software systems banane ke liye industry standard hai, lekin iske kuch trade-offs bhi hote hain:

**Advantages:**
1. **Code Reusability:** **Inheritance** aur **Composition** ke zariye existing classes ka code bina dobara likhe reuse kiya ja sakta hai (DRY principle - *Don't Repeat Yourself*).
2. **Modularity & Maintainability:** Code chhote, independent objects mein divided hota hai, jisse debugging, testing, aur team collaboration aasaan ho jata hai.
3. **Data Security:** **Encapsulation** aur **Abstraction** sensitive data ko unauthorized external access se bachate hain (`private`, `protected` modifiers).
4. **Scalability & Flexibility:** **Polymorphism** ki wajah se naye features add karna (extending code) purane code ko tode bina aasaan hota hai.

**Disadvantages:**
1. **Steeper Learning Curve:** Procedural programming ke muqable OOP concepts (design patterns, SOLID principles, inheritance hierarchies) samajhna aur sahi se design karna mushkil hota hai.
2. **Larger Code Size & Boilerplate:** Simple logic ke liye bhi classes, constructors, aur properties likhni padti hain, jisse lines of code badh jati hain.
3. **Higher Memory & Performance Overhead:** Har object heap memory occupy karta hai, aur dynamic dispatch (runtime polymorphism) ya garbage collection thoda extra CPU overhead create kar sakta hai.
4. **Not Ideal for All Problems:** Simple scripts, data pipelines, ya pure mathematical/functional tasks ke liye OOP unnecessary complexity la sakta hai.

### 4. C# Code
```csharp
using System;

// ADVANTAGE: Reusability & Extensibility via Inheritance & Polymorphism
public class BillCalculator
{
    public virtual double CalculateTotal(double baseAmount)
    {
        return baseAmount; // No tax by default
    }
}

// Reusing base class without rewriting core logic
public class RestaurantGstBill : BillCalculator
{
    public override double CalculateTotal(double baseAmount)
    {
        double gst = baseAmount * 0.05; // Adding 5% GST easily
        return baseAmount + gst;
    }
}

class Program
{
    static void Main()
    {
        // DISADVANTAGE DEMO: Even for a simple 2-line calculation,
        // OOP requires defining classes and instantiating objects in Heap memory.
        BillCalculator bill = new RestaurantGstBill();
        double finalAmount = bill.CalculateTotal(500);

        Console.WriteLine($"Final Restaurant Bill: Rs. {finalAmount}");
    }
}
```

### 5. Ven Diagram
```text
          +-----------------------+       +-----------------------+
          |    ADVANTAGES OF OOP  |       | DISADVANTAGES OF OOP  |
          |                       |       |                       |
          | - Code Reusability    |       | - Boilerplate Code    |
          | - High Data Security  |       | - Higher RAM/CPU Cost |
          | - Easy Maintenance    |       | - Complex Design      |
          | - Great for Large Apps|       | - Overkill for Scripts|
          |          +------------+-------+------------+          |
          |          |         COMMON REALITY          |          |
          |          | - Requires Careful Architecture |          |
          |          | - Trade-off: Structure vs Speed |          |
          |          | - Core of Modern C# / .NET Apps |          |
          +----------+---------------------------------+----------+
```


## 7. What is the difference between procedural programming and object-oriented programming?

### 1. Simple Explanation (Restaurant Example)
Socho tumhe restaurant mein ek customer ko khana khilana hai. Is kaam ko karne ke do tareeke hain:

1. **Procedural Programming (Step-by-Step Recipe List):**
   Ismein hum sirf **kaam (functions/steps)** par focus karte hain, aur saara saaman (data) ek hi khuli table par rakha hota hai:
   - Step 1: `TakeOrder()`
   - Step 2: `CookFood()`
   - Step 3: `MakeBill()`
   - Step 4: `CleanTable()`
   Problem yeh hai ki agar kitchen ka koi helper galti se khuli table par rakha `BillAmount` ya `Salt` badal de, toh koi rokne wala nahi hai. Chhote dhabe ke liye yeh fast hai, par bade restaurant mein sab mix ho jata hai.

2. **Object-Oriented Programming (Department & Staff System):**
   Ismein hum kaam ko **zimmedaar logon (Objects)** mein baant dete hain, aur har kisi ka saaman unke paas safe rehta hai:
   - **Waiter Object:** Apna order pad rakhta hai aur `TakeOrder()` karta hai.
   - **Chef Object:** Apne masale safe rakhta hai aur `CookFood()` karta hai.
   - **Cashier Object:** Apna cash box lock rakhta hai aur `MakeBill()` karta hai.
   Koi bhi doosre ke saaman mein bina permission haath nahi laga sakta.

### 2. Technical Definition
**Procedural Programming (POP)** aur **Object-Oriented Programming (OOP)** do mukhya programming paradigms hain jo code ko structure aur execute karne ke alag-alag tareeke define karte hain:

- **Procedural Programming (POP):** Yeh ek **Top-Down approach** hai jismein program ko chhote-chhote functions (procedures/routines) mein tod diya jata hai. Ismein **logic/functions** primary hote hain, aur data aam taur par globally share hota hai, jisse data security kam hoti hai (Examples: C, Pascal, BASIC).
- **Object-Oriented Programming (OOP):** Yeh ek **Bottom-Up approach** hai jismein program ko **Objects** (jo data aur methods ka combination hote hain) mein divide kiya jata hai. Ismein **data security** aur real-world modeling primary hoti hai, jiske liye Encapsulation, Abstraction, Inheritance, aur Polymorphism ka use hota hai (Examples: C#, Java, C++, Python).

| Feature | Procedural Programming (POP) | Object-Oriented Programming (OOP) |
| :--- | :--- | :--- |
| **Core Focus** | Functions & step-by-step logic | Objects & data security |
| **Approach** | Top-Down approach | Bottom-Up approach |
| **Data Access** | Data mostly global aur freely accessible hota hai | Data access modifiers (`private`, `public`) se protected rehta hai |
| **Code Reusability** | Functions ke zariye limited reusability | Inheritance aur Polymorphism se high reusability |
| **Best For** | Small scripts, system programming, simple tasks | Large, complex, aur scalable enterprise applications |

### 4. C# Code
```csharp
using System;

// ==========================================
// 1. PROCEDURAL STYLE (Functions + Open Data)
// ==========================================
class ProceduralRestaurant
{
    // Global/open data - anyone can modify it accidentally
    public static double currentBill = 0;

    public static void AddItemToBill(double price)
    {
        currentBill += price;
    }

    public static void PrintProceduralBill()
    {
        Console.WriteLine($"[Procedural] Total Bill: Rs. {currentBill}");
    }
}

// ==========================================
// 2. OBJECT-ORIENTED STYLE (Data + Methods Bundled Safely)
// ==========================================
public class OrderAccount
{
    // Private data - protected from direct external tampering
    private double _totalBill = 0;
    public string CustomerName { get; }

    public OrderAccount(string customerName)
    {
        CustomerName = customerName;
    }

    public void AddItem(double price)
    {
        if (price > 0) _totalBill += price;
    }

    public void PrintOopBill()
    {
        Console.WriteLine($"[OOP] Customer: {CustomerName} | Total Bill: Rs. {_totalBill}");
    }
}

class Program
{
    static void Main()
    {
        // Procedural Execution
        ProceduralRestaurant.AddItemToBill(250);
        ProceduralRestaurant.currentBill = -500; // Security flaw: Data corrupted directly!
        ProceduralRestaurant.PrintProceduralBill();

        // OOP Execution
        OrderAccount amitOrder = new OrderAccount("Amit");
        amitOrder.AddItem(250);
        // amitOrder._totalBill = -500; // Compile Error! Data is safely encapsulated.
        amitOrder.PrintOopBill();
    }
}
```
### 5. Venn Diagram
```text
+-----------------------+       +-----------------------+
          |  PROCEDURAL (POP)     |       |   OBJECT-ORIENTED     |
          |                       |       |        (OOP)          |
          | - Top-Down Design     |       | - Bottom-Up Design    |
          | - Focus on Functions  |       | - Focus on Objects    |
          | - Open/Global Data    |       | - Encapsulated Data   |
          | - Less Data Security  |       | - Inheritance & Poly  |
          |          +------------+-------+------------+          |
          |          |        COMMON GROUND            |          |
          |          | - Variables & Data Types        |          |
          |          | - Loops (for, while) & If-Else  |          |
          |          | - Modular Code Blocks           |          |
          +----------+---------------------------------+----------+
```

## 8. What are the differences between a real-world object and a programming object?

### 1. Simple Explanation (Restaurant Example)
Socho tumhare restaurant mein ek **Asli Coffee Machine (Real-World Object)** rakhi hai, aur doosri taraf restaurant ke billing software mein us Coffee Machine ka ek **Digital Record / Software Object (Programming Object)** bana hua hai.

- **Real-World Object (Asli Coffee Machine):** Yeh physical hai, steel ki bani hai, counter par jagah gherti hai, ismein asli doodh aur coffee beans dalte hain, aur isse tum haath se chhoo kar garam coffee nikaal sakte ho.
- **Programming Object (Software mein `CoffeeMachine` object):** Yeh computer ki RAM mein sirf 0s aur 1s (data) ke roop mein rehta hai. Ismein sirf wahi details store hoti hain jo software ke kaam ki hain—jaise `MachineId = "CM-01"`, `WaterLevel = 80%`, aur `MakeCoffee()` method. Software wala object asli coffee nahi bana sakta, bas asli machine ke state aur kaam ko code mein represent/track karta hai.

### 2. Technical Definition
**Real-World Object** aur **Programming Object** dono ke paas **State** aur **Behavior** hote hain, lekin unka existence, representation, aur limitation bilkul alag hota hai:

- **Real-World Object:** Ek physical ya conceptual entity jo hamare aas-paas ki duniya mein exist karti hai (e.g., Car, Chef, Table, Oven). Yeh tangible hota hai, physical space occupy karta hai, aur iske attributes/behaviors practically unlimited aur complex hote hain.
- **Programming Object:** Real-world object ka ek simplified software representation (abstraction) hota hai jo kisi **Class** se instantiate hota hai. Yeh computer ki **RAM (Heap memory)** mein exist karta hai, sirf unhi selected properties (variables) aur methods (functions) ko rakhta hai jo application ke business logic ke liye zaroori hain, aur garbage collector ya program termination par destroy ho jata hai.

| Feature | Real-World Object | Programming Object |
| :--- | :--- | :--- |
| **Existence** | Physical / Tangible duniya mein exist karta hai | Computer ki RAM (Heap Memory) mein digitally exist karta hai |
| **Complexity** | Unlimited properties aur behaviors hote hain | Sirf relevant properties aur methods hi code mein model kiye jaate hain (Abstraction) |
| **Creation & Destruction** | Physically banaya aur toda/recycle kiya jata hai | `new` keyword se create hota hai aur Garbage Collector se destroy hota hai |
| **Interaction** | Physical actions (touch, sound, heat) se interact karta hai | Method calls, events, aur APIs ke zariye interact karta hai |

### 4. C# Code
```csharp
using System;

// Programming Object Blueprint: Models ONLY relevant aspects of a Real-World Coffee Machine
public class CoffeeMachine
{
    // Selected State (We ignore physical weight, wire color, screw count, etc.)
    public string MachineId { get; }
    public int BeansGrams { get; private set; }
    public bool IsPoweredOn { get; private set; }

    public CoffeeMachine(string id, int initialBeans)
    {
        MachineId = id;
        BeansGrams = initialBeans;
        IsPoweredOn = true;
    }

    // Selected Behavior (Simulates real-world action in software)
    public void BrewEspresso()
    {
        if (IsPoweredOn && BeansGrams >= 15)
        {
            BeansGrams -= 15;
            Console.WriteLine($"[Software State] Machine {MachineId} brewed 1 Espresso. Beans left: {BeansGrams}g");
        }
        else
        {
            Console.WriteLine($"[Software Alert] Machine {MachineId} needs refill or power!");
        }
    }
}

class Program
{
    static void Main()
    {
        // Creating a Programming Object in Heap memory to represent the physical machine
        CoffeeMachine counterMachine = new CoffeeMachine("CM-01", 100);
        counterMachine.BrewEspresso();
    }
}
```

### 5. Venn Diagram
```text
+-----------------------+       +-----------------------+
          |   REAL-WORLD OBJECT   |       |  PROGRAMMING OBJECT   |
          |  (Physical Entity)    |       |  (Software Instance)  |
          |                       |       |                       |
          | - Tangible / Physical |       | - Digital (In RAM)    |
          | - Occupies Real Space |       | - Uses Heap Memory    |
          | - Infinite Details    |       | - Abstracted Details  |
          | - Physical Lifespan   |       | - Garbage Collected   |
          |          +------------+-------+------------+          |
          |          |        COMMON TRAITS            |          |
          |          | - Has State (Attributes)        |          |
          |          | - Has Behavior (Actions)        |          |
          |          | - Has Unique Identity           |          |
          +----------+---------------------------------+----------+

```

# Scetion 2 : Classes, Objects & Constructors (Questions 9–16) 
## 9. What is a constructor, and why is it used?

### 1. Simple Explanation (Restaurant Example)
Socho tumhare restaurant mein ek naya **Table** lagaya gaya hai. Jaise hi naya table aata hai, staff turant us par kuch basic cheezein set karta hai—jaise `TableNumber` lagana, `4 Chairs` rakhna, aur `IsClean = true` set karna—taaki table customer ke baithne ke liye bilkul ready rahe.

Programming mein yahi kaam **Constructor** karta hai!
Jab bhi tum `new` keyword likh kar ek naya Object banate ho, toh Constructor automatically chal padta hai aur us object ki starting values (initial setup) set kar deta hai.

**Yeh kyun zaroori hai?**
Taaki koi bhi object adhoore ya galat setup ke saath na bane—jaise bina table number ke koi table na ban jaye.

### 2. Technical Definition
**Constructor** ek special method (function) hota hai jo har **Class** ke andar hota hai. Jaise hi tum `new` keyword use karke us class ka **Object** banate ho, Constructor **apne aap (automatically)** run ho jata hai.

**Iske 3 simple rules hain:**
1. **Same Naam:** Constructor ka naam aur Class ka naam **100% same** hota hai.
2. **No Return Type:** Yeh kuch bhi return nahi karta, isliye iske aage `int`, `string`, ya `void` bhi nahi likhte.
3. **Auto-Start:** Ise alag se call karne ki zaroorat nahi hoti—object bante hi yeh khud start ho jata hai.

**Yeh kyun use hota hai?**
- **Starting Values Set Karne Ke Liye:** Object bante hi uske variables ko default ya shuruati values dene ke liye (jaise `OrderId = 101`).
- **Zaroori Data Lene Ke Liye:** Yeh pakka karne ke liye ki koi bhi object bina zaroori details ke na bane (jaise bina `DishName` ke koi order create na ho sake).
- **Setup Karne Ke Liye:** Object ke kaam shuru karne se pehle zaroori cheezein (jaise list ya connection) ready karne ke liye.

### 4. C# Code
```csharp
using System;

public class RestaurantOrder
{
    public int OrderId { get; set; }
    public string DishName { get; set; }
    public string Status { get; set; }

    // 1. Default (Parameterless) Constructor
    public RestaurantOrder()
    {
        OrderId = 0;
        DishName = "Water & Menu";
        Status = "Table Seated";
        Console.WriteLine("[Default Constructor] New table initialized automatically!");
    }

    // 2. Parameterized Constructor (Forces initial values when creating an object)
    public RestaurantOrder(int orderId, string dishName)
    {
        OrderId = orderId;
        DishName = dishName;
        Status = "Preparing in Kitchen";
        Console.WriteLine($"[Parameterized Constructor] Order #{OrderId} ({DishName}) created!");
    }

    public void ShowOrder()
    {
        Console.WriteLine($"Order #{OrderId} | Dish: {DishName} | Status: {Status}");
    }
}

class Program
{
    static void Main()
    {
        // Calls Default Constructor automatically
        RestaurantOrder order1 = new RestaurantOrder();
        order1.ShowOrder();

        Console.WriteLine();

        // Calls Parameterized Constructor automatically
        RestaurantOrder order2 = new RestaurantOrder(105, "Paneer Tikka");
        order2.ShowOrder();
    }
}
```
### 5. Visual Representation
```text
[ PROGRAM EXECUTION ]                         [ OBJECT CREATION IN HEAP ]
  new RestaurantOrder(105, "Paneer Tikka")
               |
               v
  1. Allocates Memory in RAM
               |
               v
  2. Automatically Triggers Constructor ----> +----------------------------------+
     RestaurantOrder(int id, string dish)     |    RestaurantOrder Object        |
               |                              |----------------------------------|
               +--- Initializes Fields -----> | OrderId  = 105                   |
                                              | DishName = "Paneer Tikka"        |
                                              | Status   = "Preparing in Kitchen"|
                                              +----------------------------------+
                                                               |
                                                               v
                                              3. Ready-to-Use Object Returned!
```


## 10. What are the Different Types of Constructors?

### 1. Simple Explanation (Hindi + English)

Constructor ek special method hota hai jo automatically call hota hai jab hum kisi class ka object create karte hain.

Iska main purpose object ko initialize karna hota hai, yaani object ke variables ko initial values provide karna.

**Restaurant Example:**

Suppose hum ek Restaurant Management System bana rahe hain.

Jab bhi koi new `Restaurant` object create hota hai, toh humein us restaurant ka:
- Name
- Location
- Owner Name

initialize karna hota hai.

Hum different constructors use karke object ko different ways mein initialize kar sakte hain.

**C# mein constructors ke main types:**

1. Default Constructor
2. Parameterized Constructor
3. Copy Constructor
4. Static Constructor
5. Private Constructor

> Note: C# mein technically Default aur Parameterless Constructor same nahi hain. Default constructor compiler automatically provide karta hai, jabki parameterless constructor explicitly bhi define kiya ja sakta hai.

---

### 2. Technical Definition

A constructor is a special member of a class that is automatically invoked when an instance of a class is created.

It is primarily used to initialize the data members of an object.

**Important Characteristics:**

- Constructor ka name class ke name ke same hota hai.
- Constructor ka koi return type nahi hota, not even `void`.
- Constructor automatically execute hota hai during object initialization.
- Constructors can be overloaded.
- Constructors can have access modifiers such as public, private, and protected.

---

### 3. Different Types of Constructors

#### 1. Default Constructor

A default constructor is a constructor automatically provided by the C# compiler when a class does not explicitly define any instance constructor.

**Restaurant Example:**

Jab restaurant create hota hai aur hum koi details provide nahi karte, toh object default values ke saath initialize hota hai.

**C# Code:**

    class Restaurant
    {
        public string Name;
        public int TableCount;
    }

    class Program
    {
        static void Main()
        {
            Restaurant r = new Restaurant();

            Console.WriteLine(r.Name);       // null
            Console.WriteLine(r.TableCount); // 0
        }
    }

**Important:** Agar hum khud koi instance constructor define kar dete hain, toh compiler automatically default constructor provide nahi karta.

#### 2. Parameterized Constructor

A parameterized constructor is a constructor that accepts parameters to initialize an object with specific values.

**Restaurant Example:**

Restaurant create karte time hum uska name aur table count provide karte hain.

**C# Code:**

    class Restaurant
    {
        public string Name;
        public int TableCount;

        public Restaurant(string name, int tableCount)
        {
            Name = name;
            TableCount = tableCount;
        }
    }

    class Program
    {
        static void Main()
        {
            Restaurant r = new Restaurant("Food Palace", 20);

            Console.WriteLine(r.Name);
            Console.WriteLine(r.TableCount);
        }
    }

#### 3. Copy Constructor

A copy constructor is a constructor that creates a new object by copying the values of another existing object.

**Restaurant Example:**

Suppose humare paas ek restaurant object already hai. Ab hum us restaurant ki details copy karke ek new restaurant object create karna chahte hain.

**C# Code:**

    class Restaurant
    {
        public string Name;
        public int TableCount;

        public Restaurant(string name, int tableCount)
        {
            Name = name;
            TableCount = tableCount;
        }

        public Restaurant(Restaurant other)
        {
            Name = other.Name;
            TableCount = other.TableCount;
        }
    }

    class Program
    {
        static void Main()
        {
            Restaurant r1 = new Restaurant("Food Palace", 20);

            Restaurant r2 = new Restaurant(r1);

            Console.WriteLine(r2.Name);
            Console.WriteLine(r2.TableCount);
        }
    }

**Important:** C# automatically copy constructor provide nahi karta. Humein ise manually define karna hota hai. Above example performs a shallow copy of the fields.

#### 4. Static Constructor

A static constructor is used to initialize static members of a class.

It is automatically executed once before the class is first used.

**Restaurant Example:**

Suppose restaurant system mein ek common tax percentage hai jo sabhi restaurant objects ke liye same hai.

Hum ise static constructor se initialize kar sakte hain.

**C# Code:**

    class Restaurant
    {
        public static double TaxPercentage;

        static Restaurant()
        {
            TaxPercentage = 5.0;
            Console.WriteLine("Static Constructor Called");
        }
    }

    class Program
    {
        static void Main()
        {
            Console.WriteLine(Restaurant.TaxPercentage);
        }
    }

**Important Characteristics:**

- Static constructor ko explicitly call nahi kar sakte.
- Isme access modifier nahi hota.
- Isme parameters nahi hote.
- Ek class mein sirf ek static constructor ho sakta hai.
- Ye automatically sirf ek baar execute hota hai per type initialization.

#### 5. Private Constructor

A private constructor is a constructor that can only be accessed from within the same class.

It prevents objects from being created directly outside the class.

**Restaurant Example:**

Suppose hum chahte hain ki Restaurant class ka object sirf class ke internal methods se create ho.

**C# Code:**

    class Restaurant
    {
        private Restaurant()
        {
            Console.WriteLine("Private Constructor Called");
        }

        public static Restaurant CreateRestaurant()
        {
            return new Restaurant();
        }
    }

    class Program
    {
        static void Main()
        {
            Restaurant r = Restaurant.CreateRestaurant();
        }
    }

**Important:** Private constructors are commonly used in Singleton Design Pattern and utility classes.

---

### 4. Constructor Types - Quick Comparison

| Constructor | Purpose |
|---|---|
| Default | Compiler-provided initialization |
| Parameterized | Initialize object using parameters |
| Copy | Create object by copying another object |
| Static | Initialize static members |
| Private | Restrict object creation from outside the class |

---

### 5. Visual Diagram

```mermaid
flowchart TD
    A[Constructors in C#]
    A --> B[Instance Constructors]
    A --> C[Static Constructor]

    B --> D[Default Constructor]
    B --> E[Parameterized Constructor]
    B --> F[Copy Constructor]
    B --> G[Private Constructor]

    C --> H[Initialize Static Members]
```

---

### 6. Interview Important Points

1. Constructor ka return type nahi hota.
2. Constructor ka name class ke name ke same hota hai.
3. Constructors can be overloaded.
4. C# compiler provides a default parameterless constructor only when no instance constructor is declared.
5. Static constructor executes once per type initialization.
6. Copy constructor is not automatically provided by C#.
7. Private constructors restrict object creation from outside the class.
8. Constructors cannot be inherited.
9. Constructors cannot be overridden.
10. Constructors can use constructor chaining through `this()` and `base()`.

### 7. Interview One-Line Answer

C# provides different constructor patterns such as Default, Parameterized, Copy, Static, and Private Constructors. They are used to initialize objects, copy existing objects, initialize static members, and control object creation.




## 11. What is a Default Constructor?

### 1. Simple Explanation (Hindi + English)

Default Constructor ek aisa constructor hota hai jo C# compiler automatically provide karta hai jab hum class mein koi bhi instance constructor define nahi karte.

Iska purpose object ko default values ke saath initialize karna hota hai.

**Restaurant Example:**

Suppose hum ek Restaurant class banate hain. Jab hum restaurant ka object create karte hain without passing any information, toh compiler-provided default constructor object ko initialize karta hai.

For example:
- Name = null
- TableCount = 0
- IsOpen = false

### 2. Technical Definition

A Default Constructor is a parameterless constructor automatically provided by the C# compiler when no instance constructor is explicitly defined in a class.

**Important Points:**

- It does not accept any parameters.
- It initializes fields with their default values.
- It is provided automatically by the compiler.
- If we define any instance constructor, the compiler does not automatically provide a default constructor.

### 3. C# Code

```csharp
using System;

class Restaurant
{
    public string Name;
    public int TableCount;
    public bool IsOpen;
}

class Program
{
    static void Main()
    {
        Restaurant r = new Restaurant();

        Console.WriteLine(r.Name);       // null
        Console.WriteLine(r.TableCount); // 0
        Console.WriteLine(r.IsOpen);     // False
    }
}
```

**Important Note:**

If we define a parameterized constructor, the compiler will not automatically generate a default constructor.

### 4. Visual Diagram

```mermaid
flowchart TD
    A[Create Restaurant Object]
    A --> B[Compiler Provided Default Constructor]
    B --> C[Initialize Fields]
    C --> D[Name = null]
    C --> E[TableCount = 0]
    C --> F[IsOpen = false]
```

---

## 12. What is a Parameterized Constructor?

### 1. Simple Explanation (Hindi + English)

Parameterized Constructor ek aisa constructor hota hai jo parameters accept karta hai.

Iska use object create karte time uski properties ko specific values assign karne ke liye hota hai.

**Restaurant Example:**

Suppose hum ek Restaurant object create kar rahe hain.

Humein restaurant ka:
- Name
- Location
- TableCount

object create karte time hi provide karna hai.

Toh hum Parameterized Constructor use karenge.

### 2. Technical Definition

A Parameterized Constructor is a constructor that accepts one or more parameters and uses them to initialize the instance members of a class.

**Important Points:**

- It accepts parameters.
- It initializes objects with user-provided values.
- It helps initialize objects in different ways.
- It can be overloaded with different parameter lists.

### 3. C# Code

```csharp
using System;

class Restaurant
{
    public string Name;
    public string Location;
    public int TableCount;

    public Restaurant(string name, string location, int tableCount)
    {
        Name = name;
        Location = location;
        TableCount = tableCount;
    }

    public void Display()
    {
        Console.WriteLine(Name);
        Console.WriteLine(Location);
        Console.WriteLine(TableCount);
    }
}

class Program
{
    static void Main()
    {
        Restaurant r = new Restaurant("Food Palace", "Delhi", 20);

        r.Display();
    }
}
```

**Output:**

```text
Food Palace
Delhi
20
```

### 4. Visual Diagram

```mermaid
flowchart TD
    A[Create Restaurant Object]
    A --> B[Pass Constructor Parameters]
    B --> C[Name = Food Palace]
    B --> D[Location = Delhi]
    B --> E[TableCount = 20]
    C --> F[Initialized Restaurant Object]
    D --> F
    E --> F
```

---

## 13. What is a Copy Constructor?

### 1. Simple Explanation (Hindi + English)

Copy Constructor ek special constructor hota hai jo existing object ki values ko copy karke ek new object create karta hai.

Simple words mein, agar humare paas ek restaurant object already exist karta hai aur humein uski details ke saath ek new object banana hai, toh hum Copy Constructor use kar sakte hain.

**Restaurant Example:**

Suppose humare paas ek restaurant hai:

- Name = Food Palace
- TableCount = 20

Ab hum ek new restaurant object create karna chahte hain jismein same details hon.

Toh hum existing restaurant object ko Copy Constructor mein pass karenge.

### 2. Technical Definition

A Copy Constructor is a user-defined constructor that creates a new object by initializing its members using the values of another object of the same class.

**Important Points:**

- It accepts an object of the same class as a parameter.
- It creates a new object.
- It copies values from an existing object.
- C# does not automatically provide a copy constructor.
- Copying reference-type fields directly generally creates a shallow copy.

### 3. C# Code

```csharp
using System;

class Restaurant
{
    public string Name;
    public int TableCount;

    // Parameterized Constructor
    public Restaurant(string name, int tableCount)
    {
        Name = name;
        TableCount = tableCount;
    }

    // Copy Constructor
    public Restaurant(Restaurant other)
    {
        Name = other.Name;
        TableCount = other.TableCount;
    }

    public void Display()
    {
        Console.WriteLine(Name);
        Console.WriteLine(TableCount);
    }
}

class Program
{
    static void Main()
    {
        // Original Object
        Restaurant r1 = new Restaurant("Food Palace", 20);

        // Copy Constructor
        Restaurant r2 = new Restaurant(r1);

        r1.Display();
        r2.Display();
    }
}
```

**Output:**

```text
Food Palace
20
Food Palace
20
```

**Important Difference:**

Copy Constructor creates a new object. It does not simply assign one object reference to another.

For example:

```csharp
Restaurant r2 = r1;
```

This does not call a copy constructor. Both variables refer to the same object.

### 4. Visual Diagram

```mermaid
flowchart TD
    A[Original Object r1]
    A --> B[Name = Food Palace]
    A --> C[TableCount = 20]

    A --> D[Copy Constructor]
    D --> E[New Object r2]

    E --> F[Name = Food Palace]
    E --> G[TableCount = 20]
```

---

## 14. What is Constructor Overloading?

### 1. Simple Explanation (Hindi + English)

Constructor Overloading ka matlab hai ek hi class mein multiple constructors define karna, lekin unke parameters different hone chahiye.

Hum different constructors ke through object ko different ways mein initialize kar sakte hain.

**Restaurant Example:**

Suppose hum Restaurant class ka object create karna chahte hain.

Kabhi hum sirf restaurant ka name provide karenge.

Kabhi name aur location provide karenge.

Aur kabhi name, location aur table count provide karenge.

Toh hum Constructor Overloading use kar sakte hain.

### 2. Technical Definition

Constructor Overloading is a feature in C# that allows a class to have multiple constructors with different parameter lists.

The constructors must differ in their parameter signatures, such as:

- Number of parameters.
- Types of parameters.
- Order of parameter types.

**Important Points:**

- All constructors have the same name as the class.
- Each constructor can perform different initialization.
- Constructors must have different signatures.
- Return type cannot be used to overload constructors.

### 3. C# Code

```csharp
using System;

class Restaurant
{
    public string Name;
    public string Location;
    public int TableCount;

    // Constructor 1
    public Restaurant()
    {
        Name = "Unknown";
        Location = "Unknown";
        TableCount = 0;
    }

    // Constructor 2
    public Restaurant(string name)
    {
        Name = name;
        Location = "Unknown";
        TableCount = 0;
    }

    // Constructor 3
    public Restaurant(string name, string location)
    {
        Name = name;
        Location = location;
        TableCount = 0;
    }

    // Constructor 4
    public Restaurant(string name, string location, int tableCount)
    {
        Name = name;
        Location = location;
        TableCount = tableCount;
    }

    public void Display()
    {
        Console.WriteLine($"{Name}, {Location}, {TableCount}");
    }
}

class Program
{
    static void Main()
    {
        Restaurant r1 = new Restaurant();

        Restaurant r2 = new Restaurant("Food Palace");

        Restaurant r3 = new Restaurant("Food Palace", "Delhi");

        Restaurant r4 = new Restaurant("Food Palace", "Delhi", 20);

        r1.Display();
        r2.Display();
        r3.Display();
        r4.Display();
    }
}
```

**Output:**

```text
Unknown, Unknown, 0
Food Palace, Unknown, 0
Food Palace, Delhi, 0
Food Palace, Delhi, 20
```

### 4. Visual Diagram

```mermaid
flowchart TD
    A[Restaurant Class]
    A --> B[Constructor]
    A --> C[Constructor with Name]
    A --> D[Constructor with Name and Location]
    A --> E[Constructor with Name Location and TableCount]

    B --> F[Object r1]
    C --> G[Object r2]
    D --> H[Object r3]
    E --> I[Object r4]
```

---

## 15. Can a Constructor Be Private? If Yes, Why?

### 1. Simple Explanation (Hindi + English)

Yes, C# mein constructor private ho sakta hai.

Private Constructor ka use tab hota hai jab hum class ke bahar se directly object creation prevent karna chahte hain.

Simple words mein, agar constructor private hai, toh hum class ke bahar `new` keyword use karke us class ka object directly create nahi kar sakte.

**Restaurant Example:**

Suppose hum ek Restaurant Management System bana rahe hain.

Hum chahte hain ki Restaurant class ka sirf ek hi object create ho aur sabhi users usi object ko access karein.

Toh hum Private Constructor use kar sakte hain.

Ye concept Singleton Design Pattern mein commonly use hota hai.

### 2. Technical Definition

A Private Constructor is a constructor declared with the private access modifier that prevents objects of a class from being instantiated directly from outside the class.

**Why do we use Private Constructors?**

1. To restrict object creation.
2. To implement Singleton Design Pattern.
3. To create utility classes that should not be instantiated.
4. To control object creation through static methods.

### 3. C# Code

```csharp
using System;

class Restaurant
{
    private static Restaurant instance;

    // Private Constructor
    private Restaurant()
    {
        Console.WriteLine("Restaurant Object Created");
    }

    // Public Static Method
    public static Restaurant GetInstance()
    {
        if (instance == null)
        {
            instance = new Restaurant();
        }

        return instance;
    }
}

class Program
{
    static void Main()
    {
        // Cannot directly create object:
        // Restaurant r1 = new Restaurant();

        Restaurant r1 = Restaurant.GetInstance();

        Restaurant r2 = Restaurant.GetInstance();

        Console.WriteLine(r1 == r2); // True
    }
}
```

**Output:**

```text
Restaurant Object Created
True
```

**Explanation:**

- Constructor is private, so direct object creation is restricted.
- `GetInstance()` is a public static method.
- First call creates the object.
- Second call returns the existing object.
- Both variables refer to the same instance.

**Important:** This example demonstrates the Singleton concept for a single-threaded scenario. For multithreaded applications, thread safety must also be considered.

### 4. Visual Diagram

```mermaid
flowchart TD
    A[External Code]
    A --> B[GetInstance Method]
    B --> C{Instance Exists?}

    C -->|No| D[Create Object using Private Constructor]
    C -->|Yes| E[Return Existing Object]

    D --> F[Return Instance]
    E --> F
```

---

## 16. What is Constructor Chaining? Explain with an Example.

### 1. Simple Explanation (Hindi + English)

Constructor Chaining ka matlab hai ek constructor ke andar se same class ya parent class ke kisi doosre constructor ko call karna.

Iska main purpose duplicate initialization code ko avoid karna aur code reusability improve karna hota hai.

C# mein constructor chaining ke liye mainly do keywords use hote hain:

1. `this()` - Same class ke another constructor ko call karta hai.
2. `base()` - Parent class ke constructor ko call karta hai.

**Restaurant Example:**

Suppose hum ek Restaurant class bana rahe hain.

Usmein multiple constructors hain:

- Constructor 1: Only restaurant name.
- Constructor 2: Restaurant name and location.
- Constructor 3: Restaurant name, location and table count.

Agar har constructor mein same initialization code likhenge, toh code duplicate hoga.

Instead, hum `this()` use karke ek constructor se doosre constructor ko call kar sakte hain.

### 2. Technical Definition

Constructor Chaining is a technique in which one constructor calls another constructor of the same class or its base class to reuse initialization logic.

C# supports constructor chaining using:

**1. this():**

Used to call another constructor within the same class.

**2. base():**

Used to call a constructor of the parent class.

### 3. C# Code

#### A. Constructor Chaining Using this()

```csharp
using System;

class Restaurant
{
    public string Name;
    public string Location;
    public int TableCount;

    // Constructor 1
    public Restaurant() : this("Unknown")
    {
        Console.WriteLine("Default Constructor Called");
    }

    // Constructor 2
    public Restaurant(string name) : this(name, "Unknown")
    {
        Console.WriteLine("One Parameter Constructor Called");
    }

    // Constructor 3
    public Restaurant(string name, string location) : this(name, location, 0)
    {
        Console.WriteLine("Two Parameter Constructor Called");
    }

    // Constructor 4
    public Restaurant(string name, string location, int tableCount)
    {
        Name = name;
        Location = location;
        TableCount = tableCount;

        Console.WriteLine("Three Parameter Constructor Called");
    }

    public void Display()
    {
        Console.WriteLine($"{Name}, {Location}, {TableCount}");
    }
}

class Program
{
    static void Main()
    {
        Restaurant r = new Restaurant("Food Palace", "Delhi", 20);

        r.Display();
    }
}
```

**Output:**

```text
Three Parameter Constructor Called
Two Parameter Constructor Called
One Parameter Constructor Called
Food Palace, Delhi, 20
```

**Explanation:**

When we create:

```csharp
Restaurant r = new Restaurant("Food Palace", "Delhi", 20);
```

Only the three-parameter constructor is directly called.

However, if we create an object using the default constructor:

```csharp
Restaurant r = new Restaurant();
```

The execution chain will be:

1. Default constructor calls one-parameter constructor.
2. One-parameter constructor calls two-parameter constructor.
3. Two-parameter constructor calls three-parameter constructor.
4. Three-parameter constructor initializes the fields.
5. Control returns to the previous constructors.

#### B. Constructor Chaining Using base()

`base()` is used to call the parent class constructor.

```csharp
using System;

class Restaurant
{
    public string Name;

    public Restaurant(string name)
    {
        Name = name;
        Console.WriteLine("Parent Constructor Called");
    }
}

class PremiumRestaurant : Restaurant
{
    public int TableCount;

    public PremiumRestaurant(string name, int tableCount)
        : base(name)
    {
        TableCount = tableCount;

        Console.WriteLine("Child Constructor Called");
    }
}

class Program
{
    static void Main()
    {
        PremiumRestaurant r = new PremiumRestaurant("Food Palace", 20);
    }
}
```

**Output:**

```text
Parent Constructor Called
Child Constructor Called
```

**Explanation:**

- `PremiumRestaurant` inherits from `Restaurant`.
- `base(name)` calls the parent class constructor.
- Parent constructor initializes the restaurant name.
- Child constructor initializes the table count.

### 4. Visual Diagram

**Constructor Chaining Using this():**

```mermaid
flowchart TD
    A[Default Constructor]
    A -->|this Unknown| B[One Parameter Constructor]
    B -->|this name Unknown| C[Two Parameter Constructor]
    C -->|this name location 0| D[Three Parameter Constructor]
    D --> E[Initialize Object]
```

**Constructor Chaining Using base():**

```mermaid
flowchart TD
    A[Create PremiumRestaurant Object]
    A --> B[Child Constructor]
    B -->|base name| C[Parent Constructor]
    C --> D[Initialize Parent Members]
    D --> E[Return to Child Constructor]
    E --> F[Initialize Child Members]
    F --> G[Object Created]
```

### 5. Important Interview Points

1. `this()` calls another constructor of the same class.
2. `base()` calls a constructor of the parent class.
3. Constructor chaining improves code reusability.
4. Constructor chaining reduces duplicate initialization code.
5. A constructor initializer must appear after the constructor parameter list.
6. You cannot use both `this()` and `base()` in the same constructor initializer.
7. A constructor cannot call itself directly or create an indirect constructor cycle.
8. When using `this()`, the called constructor executes before the body of the calling constructor.
9. When using `base()`, the parent constructor executes before the child constructor body.

### 6. Interview One-Line Answers

| Question | Short Answer |
|---|---|
| Default Constructor | Compiler-provided parameterless constructor when no instance constructor is declared. |
| Parameterized Constructor | Constructor that accepts parameters to initialize an object. |
| Copy Constructor | Constructor that creates a new object by copying another object's values. |
| Constructor Overloading | Defining multiple constructors with different parameter signatures. |
| Private Constructor | Constructor that restricts direct object creation from outside the class. |
| Constructor Chaining | Calling another constructor using `this()` or `base()`. |


# Section 3: Encapsulation (Questions 17–22)
## Q17: What is Encapsulation?

- **Core Definition:** Encapsulation ka matlab hai **Data (variables/fields)** aur us data par kaam karne wale **Methods (functions)** ko ek hi single unit (**Class**) ke andar bind (wrap) karna, aur bahar ke code ko data ka **direct access** dene se rokna.
- **Data Hiding & Security:** Ismein class ke sensitive fields ko **`private`** rakha jaata hai taaki koi bahar se directly unhe modify na kar sake. Access sirf controlled **`public` methods (Getters/Setters ya Properties)** ke through milta hai, jahan hum validation logic laga sakte hain.
- **Real-World Analogy:** Ek **Capsule (medicine)** ki tarah—uske andar alag-alag chemicals (data + methods) ek protective shell (Class) ke andar safe band rehte hain.

---

### Example: Trading System (`TradingAccount` Class)
- Trading window par client apna **`availableBalance`** dekh sakta hai (`GetBalance()`).
- Lekin client directly screen par jaakar `account.availableBalance = 500000` set nahi kar sakta.
- Balance update karne ke liye client ko proper controlled methods (`DepositFunds()` ya `PlaceOrder()`) call karne padte hain, jahan system pehle check karta hai ki amount valid hai ya nahi aur sufficient funds hain ya nahi.

### Code Example (C#)
```csharp
class TradingAccount
{
    // Private field: Bahar se directly access/modify nahi ho sakta
    private decimal _availableBalance;

    public TradingAccount(decimal initialDeposit)
    {
        if (initialDeposit > 0)
            _availableBalance = initialDeposit;
    }

    // Controlled Read Access (Getter)
    public decimal GetAvailableBalance()
    {
        return _availableBalance;
    }

    // Controlled Write Access with Validation (Setter / Business Method)
    public void DepositFunds(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Invalid deposit amount!");
            return;
        }
        _availableBalance += amount;
    }

    public bool DeductMargin(decimal marginRequired)
    {
        if (marginRequired > _availableBalance)
        {
            Console.WriteLine("Insufficient margin!");
            return false;
        }
        _availableBalance -= marginRequired;
        return true;
    }
}
```

## Q18: How is Encapsulation implemented in a programming language?

Programming languages (jaise C#, Java, C++) mein Encapsulation ko implement karne ke liye mainly **2 core mechanisms** ka use hota hai:
1. **Access Modifiers** (Data ko hide aur restrict karne ke liye)
2. **Controlled Access Methods / Properties** (Getters & Setters ke through validated access dene ke liye)

---

### Step-by-Step Implementation Process

#### Step 1: Class ke andar Data aur Methods ko Bundle karna
- Sabse pehle ek `Class` banate hain jismein related variables (state) aur un par kaam karne wale functions (behavior) ek hi jagah rakhe jaate hain.

#### Step 2: Fields / Variables ko `private` banana (Data Hiding)
- Class ke sensitive variables ko **`private`** access modifier ke saath declare karte hain.
- Iska matlab hai ki koi bhi external class ya user in variables ko directly read ya modify nahi kar sakta.

#### Step 3: `public` Getters aur Setters (ya Properties) dena
- Private data ko safely access karne ke liye **`public` methods** (jaise `GetBalance()`) ya **Properties (`get; set;`)** banate hain.
- **Validation Logic:** Setter ya business method ke andar hum `if-else` rules lagate hain taaki sirf valid data hi save ho. *(Agar kisi field ko sirf read-only rakhna ho, toh sirf `get` dete hain aur `set` hata dete hain.)*

---

### Code Example (C# - Trading System)

C# mein Encapsulation ko **Properties (`get` / `set`)** aur **Business Methods** dono tareekon se implement kiya jaata hai:

```csharp
class Order
{
    // 1. Private fields (Direct bahar se access blocked)
    private string _orderId;
    private int _quantity;
    private decimal _limitPrice;

    // 2. Read-Only Property (Sirf 'get' hai, bahar se koi OrderId change nahi kar sakta)
    public string OrderId
    {
        get { return _orderId; }
    }

    // 3. Property with Validation (Controlled 'set')
    public int Quantity
    {
        get { return _quantity; }
        set
        {
            if (value <= 0)
            {
                Console.WriteLine("Error: Quantity 0 se zyada honi chahiye!");
                return;
            }
            _quantity = value;
        }
    }

    // Constructor
    public Order(string orderId, int quantity, decimal limitPrice)
    {
        _orderId = orderId;
        Quantity = quantity; // Setter ke through validation check hogi
        _limitPrice = limitPrice;
    }

    // 4. Controlled Business Method (Direct price edit ki jagah proper method)
    public void ModifyLimitPrice(decimal newPrice, bool isMarketOpen)
    {
        if (!isMarketOpen)
        {
            Console.WriteLine("Market band hai, price modify nahi ho sakta.");
            return;
        }
        if (newPrice > 0)
        {
            _limitPrice = newPrice;
        }
    }
}
```

## Q19: What is the difference between Encapsulation and Data Hiding?

Log aksar **Encapsulation** aur **Data Hiding** ko ek hi samajh lete hain, lekin dono mein ek clear difference hai:
- **Encapsulation** ek **packaging/bundling mechanism** hai (Data + Methods ko ek Class mein band karna).
- **Data Hiding** ek **security technique** hai (Data ko unauthorized direct access se chhupana, jo Encapsulation ka ek part/outcome hai).

> **One-Line Rule:** **Encapsulation** = *Data ko wrap karna* | **Data Hiding** = *Data ko restrict/protect karna*.

---

### Side-by-Side Comparison

| Feature | Encapsulation | Data Hiding |
| :--- | :--- | :--- |
| **Core Purpose** | Related variables (data) aur methods (code) ko ek single unit (`Class`) mein bundle karna. | Sensitive data ko external code ke direct access se protect karna. |
| **Focus** | **Code Organization & Modularity** par focus karta hai. | **Data Security & Privacy** par focus karta hai. |
| **How it Works** | `Class` banakar data aur functions ko ek saath group kiya jaata hai. | Access modifiers (`private`, `protected`) lagakar direct access block kiya jaata hai. |
| **Access Modifiers** | Encapsulated class ke andar members `public`, `private`, ya `protected` kuch bhi ho sakte hain. | Data hiding specifically `private` (ya `protected`) access modifiers par depend karti hai. |
| **Relationship** | Ye ek broader concept (umbrella) hai. | Ye Encapsulation ko achieve karne ka ek hissa (subset) hai. |

---

### Example: Trading System (`MarginAccount` Class)

1. **Encapsulation (Bundling):**
   - Humne ek `MarginAccount` class banayi jismein `availableCash`, `usedMargin`, `CalculateMargin()`, aur `AddFunds()` sab ek hi jagah bundle hain. Ye **Encapsulation** hai.
2. **Data Hiding (Security):**
   - Humne `_availableCash` ko **`private`** rakha taaki koi external code directly `account._availableCash = 999999` na kar sake, aur access sirf `AddFunds()` method ke through diya. Ye **Data Hiding** hai.

### Code Example (C#)

```csharp
// ENCAPSULATION: Data aur methods ko ek single Class mein bundle kiya
class MarginAccount
{
    // DATA HIDING: 'private' lagakar direct access se chhupaya
    private decimal _availableCash;

    // Public member (Encapsulation ka part hai, par Data Hiding nahi)
    public string AccountType = "FnO Margin";

    public void AddFunds(decimal amount)
    {
        if (amount > 0)
        {
            _availableCash += amount; // Controlled access
        }
    }

    public decimal GetBalance()
    {
        return _availableCash;
    }
}
```

## Q20: What are Access Modifiers? Explain public, private, protected, and default.

- **Core Definition:** **Access Modifiers** OOP languages mein special keywords hote hain jo ye control karte hain ki kisi **Class**, uske **Fields (variables)**, **Constructors**, aur **Methods** ko code ke kaunse hisse se access kiya ja sakta hai.
- **Main Purpose:** Ye **Encapsulation** aur **Data Hiding** ko implement karne ka main tool hain—taaki sensitive data secure rahe aur sirf wahi cheezein bahar dikhein jo zaroori hain.

---

### 1. `public` (Open to Everyone)
- **Scope:** Sabse kam restrictive. `public` members ko **poore program mein kahin se bhi** (same class, child class, ya kisi doosri class/project se) access kiya ja sakta hai.
- **Trading System Example:** `PlaceOrder()` method ya `OrderId` property—jinhe trading UI aur external services se call karna zaroori hota hai.

---

### 2. `private` (Strictly Within Same Class)
- **Scope:** Sabse zyada restrictive. `private` members ko **sirf usi Class ke andar** access kiya ja sakta hai jismein wo declare hue hain. Child classes ya bahar ki koi bhi class unhe directly access nahi kar sakti.
- **Trading System Example:** `_availableBalance` ya `_apiSecretKey`—taaki koi external code directly balance ya secret key ko change na kar sake.

---

### 3. `protected` (Same Class + Child Classes)
- **Scope:** `protected` members ko **usi Class ke andar** aur uski **Derived (Child) classes** ke andar access kiya ja sakta hai (bhale hi child class doosre package/project mein ho). Lekin unrelated external classes unhe access nahi kar saktin.
- **Trading System Example:** Base `Account` class mein `CalculateBaseBrokerage()` method—jise sirf child classes (`RetailAccount`, `NRIAccount`) use ya override kar sakti hain, bahar ka UI directly nahi.

---

### 4. `default` (No Modifier Specified)
Jab hum kisi class ya member ke aage koi access modifier nahi likhte, toh compiler ek **default access level** apply karta hai. *(Note: C# aur Java mein default behavior thoda alag hota hai)*:

- **In C# (Default Behavior):**
  - **Class members** (fields, methods) ke liye default **`private`** hota hai.
  - **Top-level Class / Struct** ke liye default **`internal`** hota hai (matlab sirf same project/assembly ke andar accessible).
- **In Java (Package-Private):**
  - Java mein jab koi modifier nahi likhte, toh use **`default` (package-private)** kehte hain—ye **same package** ki sabhi classes ke liye accessible hota hai, par doosre package ke liye nahi.

---

### Quick Comparison Table

| Access Modifier | Same Class | Child Class (Same Package/Project) | Non-Child Class (Same Package/Project) | Child Class (Different Package/Project) | Anywhere Else (Outside) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`public`** | Yes | Yes | Yes | Yes | Yes |
| **`protected`** | Yes | Yes | Yes (Java) / No (C#) | Yes | No |
| **`default` (Java)** | Yes | Yes | Yes | No | No |
| **`internal` (C#)** | Yes | Yes | Yes | No | No |
| **`private`** | Yes | No | No | No | No |

---

### Code Example (C# - Trading System)

```csharp
class BaseTradingAccount
{
    // 1. private: Sirf BaseTradingAccount ke andar accessible
    private string _kycDocumentId = "PAN1234X";

    // 2. protected: BaseTradingAccount aur iski Child classes mein accessible
    protected decimal BaseBrokerageRate = 20.0m;

    // 3. default (No modifier on member -> C# mein automatic 'private' hota hai)
    int _internalAuditCount = 0;

    // 4. public: Kahin se bhi accessible
    public string ClientName { get; set; }

    public void ShowKycStatus()
    {
        // Same class mein private aur default members access ho sakte hain
        _internalAuditCount++;
        Console.WriteLine($"KYC Verified with ID: {_kycDocumentId}");
    }
}

class NRITradingAccount : BaseTradingAccount
{
    public void ApplyNriCharges()
    {
        // Allowed: 'protected' member child class mein accessible hai
        decimal nriBrokerage = BaseBrokerageRate + 50.0m;

        // Error: '_kycDocumentId' private hai, child class mein bhi accessible nahi hai
        // Console.WriteLine(_kycDocumentId);
    }
}

class Program
{
    static void Main()
    {
        NRITradingAccount acc = new NRITradingAccount();

        // Allowed: 'public' member har jagah accessible hai
        acc.ClientName = "Amit";
        acc.ShowKycStatus();

        // Error: 'protected' member unrelated class mein accessible nahi hai
        // Console.WriteLine(acc.BaseBrokerageRate);
    }
}
```

## Q21: Why should class variables generally be declared private?

OOP mein class variables (fields) ko generally **`private`** declare karna best practice maana jaata hai taaki **Encapsulation** aur **Data Integrity** maintain rahe. Agar variables `public` honge, toh program ka koi bhi hissa unhe bina kisi check ya rule ke directly badal sakta hai.

---

### Top 5 Reasons to Keep Class Variables `private`

1. **Data Validation & Integrity (Galat Data Rokna):**
   - Agar variable `private` hai, toh bahar ka code use sirf `public` **Setter / Property / Method** ke through hi update kar sakta hai.
   - Wahan hum validation laga sakte hain (e.g., `quantity > 0` ya `balance >= 0`), jisse invalid ya corrupt data object mein store hone se ruk jaata hai.
2. **Preventing Accidental or Unauthorized Modification:**
   - Kuch fields sirf internal logic ke liye hoti hain ya **Read-Only** honi chahiye (jaise `TradeId`, `ExecutedPrice`, `AccountCreatedDate`). `private` rakhne se koi galti se bhi unhe overwrite nahi kar sakta.
3. **Loose Coupling & Easy Maintenance:**
   - Jab variables `private` hote hain, toh external classes aapke internal variable names ya data types par depend nahi kartin.
   - Kal ko agar aap internal variable ka naam ya calculation logic change karte hain (e.g., `decimal` ki jagah custom `Money` struct use karna), toh bahar ki classes ka code break nahi hota—sirf getter/setter update karna padta hai.
4. **Side-Effects, Logging & Auditing:**
   - Real-world systems (especially FinTech/Trading) mein jab bhi koi critical value change hoti hai, toh audit log banana, cache clear karna, ya notification bhejna zaroori hota hai. Setter method ke andar ye triggers easily lagaye ja sakte hain.
5. **Debugging Aasan Hota Hai:**
   - Agar kisi field mein galat value aa gayi hai aur wo `public` hai, toh poora project search karna padega ki kisne value badli. Agar wo `private` hai, toh sirf uske setter method mein breakpoint lagakar turant bug pakda ja sakta hai.

---

### Code Example (C# - Trading System)

```csharp
class ClientWallet
{
    // Private variable: Koi bhi bahar se directly balance corrupt nahi kar sakta
    private decimal _balance;

    // Read-only property: Bahar se sirf balance dekh sakte hain
    public decimal Balance
    {
        get { return _balance; }
    }

    // Controlled method with validation + audit logging
    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Error: Withdrawal amount 0 se zyada hona chahiye.");
            return;
        }

        if (amount > _balance)
        {
            Console.WriteLine("Error: Insufficient balance!");
            return;
        }

        _balance -= amount;
        Console.WriteLine($"Audit Log: Rs.{amount} withdrawn. Remaining: Rs.{_balance}");
    }
}
```

## Q22: How does encapsulation improve security, maintainability, and flexibility?

Encapsulation sirf data ko hide karne ka tareeka nahi hai, balki ye ek software design strategy hai jo aapke codebase ko teen major fayde deti hai: **Security**, **Maintainability**, aur **Flexibility**.

---

### 1. Security (Data Integrity & Controlled Access)
- **Unauthorized Access Rokna:** Sensitive variables ko `private` rakhne se bahar ka koi bhi code unhe directly read ya overwrite nahi kar sakta.
- **Validation Gatekeeper:** Data sirf `public` methods ya properties (getters/setters) ke through access hota hai, jahan hum business rules aur validation checks laga sakte hain.
- **Read-Only / Write-Only Control:** Hum decide kar sakte hain ki kaunsa field sirf dekhne ke liye hai (sirf `get`, jaise `TradeId`) aur kaunsa update ho sakta hai.
- **Trading System Example:** Client apna `AvailableMargin` dekh sakta hai, lekin directly `account.AvailableMargin = 1000000` nahi kar sakta—margin sirf validated `DepositFunds()` ya `PlaceOrder()` method se hi update hoga.

---

### 2. Maintainability (Aasan Debugging & Clean Code)
- **Single Point of Control:** Jab kisi variable ko change karne ka logic sirf ek setter ya method ke andar hota hai, toh bug dhundhna aur fix karna bahut aasan ho jaata hai.
- **Modular & Isolated Code:** Har class apne data aur behavior ko khud manage karti hai. Ek class ke andar koi bug aaye toh poora system nahi toot-ta, aur developer ko sirf usi ek class ko check karna padta hai.
- **Trading System Example:** Agar order quantity galat save ho rahi hai, toh humein poore 50,000 lines ke codebase ko search karne ki zarurat nahi—bas `Order` class ke `Quantity` setter mein breakpoint lagakar check kar sakte hain.

---

### 3. Flexibility (Future Changes Bina Code Break Kiye)
- **Loose Coupling:** External classes ko aapke internal variables ya data structure se koi matlab nahi hota; wo sirf aapke `public` methods/properties ke signature par depend karti hain.
- **Internal Implementation Change:** Kal ko agar aapko internal calculation formula ya data type badalna pade, toh aap class ke andar changes kar sakte hain **bina un classes ko tode jo is class ko use kar rahi hain**.
- **Trading System Example:** Maan lo pehle aap `AvailableBalance` ko ek simple `_cashBalance` variable se return kar rahe the. Baad mein requirement badli ki `AvailableBalance = _cashBalance + _pledgedCollateralMargin` hona chahiye. Encapsulation ki wajah se aap bas `GetAvailableBalance()` method ke andar ka formula badloge, aur frontend/API ka koi bhi code break nahi hoga.

---

### Code Example (C# - Trading System)

```csharp
class MarginCalculator
{
    // Private internal fields (Hidden from outside)
    private decimal _cashBalance;
    private decimal _collateralValue;

    public MarginCalculator(decimal cash, decimal collateral)
    {
        _cashBalance = cash;
        _collateralValue = collateral;
    }

    // FLEXIBILITY: Kal ko formula badal bhi dein, bahar ke callers ko fark nahi padega
    public decimal GetTotalAvailableMargin()
    {
        // Internal logic: 100% cash + 90% collateral (after 10% haircut)
        return _cashBalance + (_collateralValue * 0.90m);
    }

    // SECURITY & MAINTAINABILITY: Single controlled entry point with validation
    public void AddCash(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Error: Amount positive hona chahiye.");
            return;
        }
        _cashBalance += amount;
    }
}
```

## Encapsulation: Important & Practical Follow-Up Questions

### 1. Getters, Setters & C# Properties
1. **Getters aur Setters (C# mein Properties `{ get; set; }`) kya hote hain?** Har private variable ke liye blindly getter-setter bana dene se kya Encapsulation break hota hai?
2. **Read-Only aur Write-Only Properties C# mein kaise banate hain?** Real-world Trading System mein inka use kahan hota hai? *(Hint: `OrderId` read-only hota hai, aur `Password` ya `ApiSecret` write-only ho sakta hai)*
3. **Auto-Implemented Properties (`public string Symbol { get; set; }`) aur Backing Field Properties (`_symbol`) mein kya difference hai?** Kab kaunsa use karna chahiye?

---

### 2. Deep-Dive & Edge-Case Scenarios (Interview Favorites)
4. **Agar ek class mein `private List<Order> _orders` hai aur hum `public List<Order> GetOrders() { return _orders; }` return kar dein, toh kya ye Encapsulation break karta hai?** *(Hint: Reference leak! Bahar ka code `GetOrders().Clear()` karke aapki private list khali kar sakta hai—iska solution `IReadOnlyList` ya copy return karna hota hai.)*
5. **Kya Reflection (C# mein `System.Reflection`) ke through kisi class ke `private` fields ko access ya modify kiya ja sakta hai?** Agar haan, toh phir Encapsulation ko security feature kyun kehte hain?
6. **C# ke sabhi Access Modifiers (`public`, `private`, `protected`, `internal`, `protected internal`, `private protected`) mein exact difference kya hai?**
7. **Encapsulation vs Abstraction mein exact difference kya hai?** Dono ek saath kaise kaam karte hain?
8. **Anemic Domain Model vs Rich Domain Model kya hota hai?** *(Hint: Sirf getters/setters wali data classes vs asli business logic wali encapsulated classes—jaise `account.Balance = account.Balance - 500` vs `account.DeductMargin(500)`)*
9. **Kya `struct` (Value Type) mein bhi Encapsulation implement ki ja sakti hai?** C# mein `class` aur `struct` ke encapsulation behavior mein kya fark hota hai?
10. **Immutability (`readonly` fields / `init` accessor in C#) Encapsulation ko aur strong kaise banati hai?** *(e.g., Ek baar `Trade` execute hone ke baad uska object kabhi change na ho sake)*


# Section 4: Abstraction (Questions 23–28)

23. What is abstraction?
24. How can abstraction be implemented using abstract classes?
25. How can abstraction be implemented using interfaces?
26. What is the difference between abstraction and encapsulation?
27. Can we create an object of an abstract class? Why or why not?
28. What is the difference between an abstract class and a concrete class?

---

# Section 5: Inheritance (Questions 29–37)

29. What is inheritance, and why is it used?
30. What are the different types of inheritance?
31. What is single inheritance?
32. What is multilevel inheritance?
33. What is hierarchical inheritance?
34. What is multiple inheritance?
35. What is hybrid inheritance?
36. What are the advantages and disadvantages of inheritance?
37. What is the difference between inheritance and composition?

---

# Section 6: Polymorphism (Questions 38–47)

38. What is polymorphism?
39. What are the different types of polymorphism?
40. What is compile-time polymorphism?
41. What is runtime polymorphism?
42. What is method overloading?
43. What is method overriding?
44. What is the difference between method overloading and overriding?
45. What is dynamic method dispatch?
46. What is static binding vs dynamic binding?
47. What is the difference between early binding and late binding?

---

# Section 7: Advanced OOPs Concepts (Questions 48–55)

48. What is a virtual function?
49. What is a pure virtual function?
50. What is a virtual destructor, and why is it important?
51. What is the diamond problem in inheritance?
52. How can the diamond problem be resolved?
53. What is the `this` keyword?
54. What is the `super` keyword?
55. What is object slicing?

---

# Section 8: Relationships Between Objects (Questions 56–62)

56. What is association?
57. What is aggregation?
58. What is composition?
59. What is the difference between aggregation and composition?
60. What is the difference between association and inheritance?
61. What is dependency between classes?
62. Explain IS-A and HAS-A relationships with examples.

---

# Section 9: Static, Final & Memory Concepts (Questions 63–69)

63. What is a static variable?
64. What is a static method?
65. What is the difference between static and instance members?
66. What is the `final` keyword?
67. What is the difference between final, finally, and finalize in Java?
68. What is the difference between stack and heap memory?
69. What is object lifecycle and garbage collection?

---