# Classes And Objects

## 1. What is a Class in C#?

### Definition

- Class ek Blueprint ya Template hoti hai jo kisi Real World Entity ko represent karti hai.
- Class ke andar hum kisi Entity ki **State (Data)** aur **Behaviour (Actions)** define karte hain.
- State ko represent karne ke liye Fields aur Properties use hoti hain.
- Behaviour ko represent karne ke liye Methods use hote hain.
- Class ek Reference Type hai.
- Class define karne se automatically uska Instance (Object) create nahi hota.

### Example Samjho:

- Tum ek Trading Application bana rahe ho.
- Tum different Trading Entities ke liye separate Classes create kar sakte ho, jaise:
    - User Class
    - Margin Class
    - Order Class
    - Trade Class

### Code

**Convert To C# Start**

```csharp
public class User
{
    // Fields (Attributes)
    public string Name;
    public int Age;
    public double Capital;

    // Constructor
    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // Methods
    public void CheckKYC()
    {
        Console.WriteLine("Checking KYC...");
    }

    public void CheckAvailableCapital()
    {
        Console.WriteLine($"Available Capital: {Capital}");
    }
}
```

**Convert To C# End**

---

## 2. What is an Object in C#?

### Concept

- Object ek Class ka Instance hota hai.
- Class ek Blueprint hai, jabki Object us Blueprint ke according create kiya gaya actual Instance hai.
- Ek Class se Multiple Objects create kiye ja sakte hain.
- Har Object ki apni Instance State hoti hai.
- Ek Object ke Instance Fields ki value change karne se doosre Object ke Instance Fields par impact nahi padta.

### How To Create Object

**1. Without Parameters:**

```csharp
ClassName obj = new ClassName();
```

**2. With Parameters:**

```csharp
ClassName obj = new ClassName(parameter1, parameter2);
```

### Example

```csharp
User user1 = new User("Amit", 25);
User user2 = new User("Rahul", 28);
```

- `user1` aur `user2` dono User Class ke separate Objects hain.
- Dono Objects ki apni State hogi.

---

## 3. What is the Difference Between a Class and an Object?

| Class | Object |
|---|---|
| Class ek Blueprint ya Template hoti hai. | Object Class ka Instance hota hai. |
| Class define karne se automatically Instance create nahi hota. | Object create karne par Instance memory allocate hoti hai. |
| Class State aur Behaviour define karti hai. | Object us State aur Behaviour ko represent karta hai. |
| Single Class se Multiple Objects create ho sakte hain. | Har Object ki apni Instance State hoti hai. |

**Example:**

- User ek Class hai.
- Amit aur Rahul us Class ke Objects hain.
- Dono Objects ki apni Name, Age aur Capital ho sakti hai.

---

## 4. What are the Different Members of a Class?

C# Class ke andar different types ke Members define kar sakte hain:

1. **Fields:** Object ki State ya Data store karne ke liye.
2. **Properties:** Data ko Read aur Write karne ka controlled mechanism provide karti hain.
3. **Constructors:** Object initialize karne ke liye.
4. **Methods:** Object ka Behaviour define karne ke liye.
5. **Events:** Notifications aur communication handle karne ke liye.
6. **Indexers:** Object ko Array ki tarah access karne ke liye.
7. **Constants:** Fixed values define karne ke liye.
8. **Nested Types:** Class ke andar another Class, Struct, Enum etc. define karne ke liye.

---

## 5. Can We Create Multiple Objects from a Single Class?

Yes, hum ek single Class se jitne chahein utne Objects create kar sakte hain, subject to available system resources.

### Example

```csharp
User user1 = new User("Amit", 25);
User user2 = new User("Rahul", 28);
User user3 = new User("Priya", 24);
```

- Teeno Objects same User Class se create hue hain.
- Lekin teeno ki Instance State alag-alag hogi.
- Ek Object ki Instance Field change karne se doosre Objects ki Instance Field change nahi hogi.

---

## 6. Can a Class Exist Without Creating Its Object?

Yes, Class ko define karne ke liye Object create karna mandatory nahi hai.

**Example:**

1. **Static Class:**
    - Static Class ka Object create nahi kar sakte.
    - Iske Members ko Class Name ke through access karte hain.

2. **Abstract Class:**
    - Abstract Class ka Direct Object create nahi kar sakte.
    - Iski Derived Class create karke uska Object bana sakte hain.

3. **Normal Class:**
    - Normal Class ko define kar sakte hain without creating any Object.

**Example:**

```csharp
public static class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

// Access using Class Name
int result = Calculator.Add(10, 20);
```

---

## 7. What is the Difference Between Instance Members and Static Members?

### Instance Members

- Instance Members vo Members hote hain jo kisi particular Object se associated hote hain.
- Har Object ke Instance Members ki apni separate State hoti hai.
- Inhe access karne ke liye generally Object ki requirement hoti hai.

### Static Members

- Static Members Class Level par associated hote hain.
- Static Members Class ke sabhi Objects ke beech shared hote hain.
- Inhe generally Class Name ke through access kiya jata hai.
- Static Members ko access karne ke liye Object create karna necessary nahi hai.

### Example Samjho:

Ek School hai:

- School ka Name aur Location sabhi Students ke liye same ho sakta hai. Inhe Static Members ke through represent kar sakte hain.
- Student ka Name, Age aur Roll Number har Student ke liye different hoga. Inhe Instance Members ke through represent kar sakte hain.

### Code

```csharp
public class Student
{
    // Static Members
    public static string SchoolName = "ABC School";

    // Instance Members
    public string Name;
    public int Age;

    public Student(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

---

## 8. What is the Difference Between Instance Variables and Static Variables?

### Instance Variables

- Instance Variables vo Fields hoti hain jo kisi particular Object se associated hoti hain.
- Har Object ke paas Instance Variable ki apni separate copy hoti hai.
- Ek Object ki Instance Variable change karne se doosre Object ki value change nahi hoti.

### Static Variables

- Static Variables vo Fields hoti hain jo Class Level par associated hoti hain.
- Static Variable ki single shared copy hoti hai.
- Iski value Class ke sabhi Objects ke beech shared hoti hai.

### Example

```csharp
public class Student
{
    // Static Variable
    public static string SchoolName = "ABC School";

    // Instance Variables
    public string Name;
    public int Age;
}
```

- `SchoolName` sabhi Students ke liye shared hai.
- `Name` aur `Age` har Student Object ke liye separate hain.

---

## 9. What is the Difference Between a Field and a Property?

### Field

- Field ek Variable hota hai jo Class ya Struct ke andar declare kiya jata hai.
- Field actual Data ya State store karta hai.
- Field ko directly access kiya ja sakta hai, depending on its Access Modifier.

### Property

- Property ek Member hoti hai jo Data ko Read aur Write karne ka mechanism provide karti hai.
- Property ke through hum Data Access par Control aur Validation laga sakte hain.
- Property ke andar `get` aur `set` Accessors hote hain.
- Property ke liye Backing Field automatically ya manually use ho sakta hai.
- Property ka Field hona mandatory nahi hai. Iske andar Custom Logic bhi likh sakte hain.

### Example

```csharp
public class User
{
    // Field
    private int age;

    // Property
    public int Age
    {
        get
        {
            return age;
        }
        set
        {
            if (value >= 18)
            {
                age = value;
            }
        }
    }
}
```

**Key Difference:**

- Field directly Data Store karta hai.
- Property Data Access karne ka Controlled Interface provide karti hai.

---

## 10. What is an Auto-Implemented Property?

### Concept

- Auto-Implemented Property ek aisi Property hoti hai jisme hum manually `get` aur `set` Accessors ki Implementation nahi likhte.
- Compiler Automatically ek Hidden Backing Field Generate karta hai.
- Iska use tab karte hain jab Property ke andar Custom Logic ya Validation ki requirement nahi hoti.

### Example

```csharp
public class User
{
    public string Name { get; set; }

    public int Age { get; set; }
}
```

- Compiler Automatically Backing Fields Generate karta hai.
- `get` Value Read karne ke liye use hota hai.
- `set` Value Assign karne ke liye use hota hai.

### Read-Only Auto-Implemented Property

```csharp
public class User
{
    public string Name { get; }

    public User(string name)
    {
        Name = name;
    }
}
```

- Read-Only Auto-Implemented Property ko Constructor ke andar initialize kar sakte hain.
- Iske baad Isko Normally Assign nahi kar sakte.

---

## 11. What is the Difference Between a Method and a Property?

### Method

- Method Object ya Class ka Behaviour represent karta hai.
- Method ek Set of Instructions hota hai jo particular Task Perform karta hai.
- Method Parameters Accept kar sakta hai aur Value Return bhi kar sakta hai.
- Method ko Call karne ke liye Parentheses `()` use hote hain.

### Property

- Property Object ya Class ki State ko Represent ya Expose karti hai.
- Property ke through hum Data ko Read ya Modify kar sakte hain.
- Property ke andar Validation aur Custom Logic bhi Implement kar sakte hain.
- Property ko Access karte waqt Parentheses `()` use nahi hote.

### Example

```csharp
public class User
{
    private int age;

    // Property
    public int Age
    {
        get { return age; }
        set
        {
            if (value >= 18)
                age = value;
        }
    }

    // Method
    public void CheckEligibility()
    {
        if (Age >= 18)
            Console.WriteLine("Eligible");
        else
            Console.WriteLine("Not Eligible");
    }
}
```

**Key Difference:**

- Property ka primary purpose Data ko Access aur Control karna hai.
- Method ka primary purpose Koi Operation ya Task Perform karna hai.

---

## 12. What is the Difference Between a Static Method and an Instance Method?

### Static Method

- Static Method Class Level par associated hota hai.
- Isko Access karne ke liye Object create karna necessary nahi hai.
- Isko Generally Class Name ke through Call karte hain.
- Static Method Directly Instance Members ko Access nahi kar sakta, kyunki uske paas kisi particular Object ka Reference nahi hota.
- Static Method Directly `this` aur `base` Keywords use nahi kar sakta.

### Instance Method

- Instance Method kisi Particular Object se associated hota hai.
- Isko Call karne ke liye Generally Object ki Requirement hoti hai.
- Instance Method Directly Instance aur Static Dono Members ko Access kar sakta hai.
- Instance Method ke andar `this` Keyword use kar sakte hain.

### Example

```csharp
public class Calculator
{
    // Static Method
    public static int Add(int a, int b)
    {
        return a + b;
    }

    // Instance Method
    public int Multiply(int a, int b)
    {
        return a * b;
    }
}
```

### Calling Methods

```csharp
// Calling Static Method
int sum = Calculator.Add(10, 20);

// Calling Instance Method
Calculator obj = new Calculator();

int result = obj.Multiply(10, 20);
```

**Key Difference:**

- Static Method ko Class Name ke through Call karte hain.
- Instance Method ko Object Reference ke through Call karte hain.

---

## 13. Can We Access Static Members Using an Object?

### Concept

- C# mein Static Members ko Object Reference ke through Access karna allowed nahi hai.
- Static Members ko Access karne ka Recommended aur Correct Way Class Name use karna hai.
- Instance Method ke andar Static Members ko Directly Access kar sakte hain.

### Example

```csharp
public class Student
{
    public static string SchoolName = "ABC School";

    public string Name;
}
```

### Correct Way

```csharp
string school = Student.SchoolName;
```

### Incorrect Way

```csharp
Student obj = new Student();

// Compile-time Error
// obj.SchoolName;
```

**Note:** C# mein Java ki tarah Object Reference ke through Static Members Access karna allowed nahi hai.

---

## 14. What is the Difference Between `this` and `base` Keywords?

### `this` Keyword

- `this` Current Class ke Current Object ko Refer karta hai.
- Iska use Current Object ke Instance Members ko Access karne ke liye hota hai.
- Jab Local Variable aur Instance Variable ka Name Same hota hai, tab `this` Keyword se Instance Variable ko Refer kar sakte hain.
- Iska use Same Class ke Another Constructor ko Call karne ke liye bhi hota hai.

### Example

```csharp
public class User
{
    private string name;

    public User(string name)
    {
        this.name = name;
    }
}
```

- `this.name` Current Object ke Instance Field ko Refer karta hai.
- `name` Constructor ke Parameter ko Refer karta hai.

### `base` Keyword

- `base` Keyword Current Class ki Parent Class (Base Class) ke Members ko Access karne ke liye use hota hai.
- Iska use Parent Class ke Constructor ko Call karne ke liye hota hai.
- Iska use Parent Class ke Overridden Method ko Call karne ke liye bhi hota hai.

### Example

```csharp
public class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Animal Sound");
    }
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        base.MakeSound();

        Console.WriteLine("Dog Barks");
    }
}
```

**Key Difference:**

- `this` Current Class ke Current Object ko Refer karta hai.
- `base` Parent Class ke Members ko Refer karta hai.

---

## 15. Where are Objects and their References Stored in Memory?

### Concept

C# mein Objects aur Unke References ko Samajhne ke liye Stack aur Heap ka Concept Samajhna Important hai.

### 1. Object Memory

- Generally, Class ke Objects Managed Heap par Allocate hote hain.
- Jab hum `new` Keyword use karke Object Create karte hain, to Runtime Object ke liye Memory Allocate karta hai.
- Object ke Instance Fields aur Unki Values Object ke andar Store hoti hain.
- Object ki Memory ko .NET Garbage Collector Manage karta hai.

### 2. Object Reference

- Reference Variable Object ko Refer karta hai.
- Agar Reference Variable Local Variable hai, to Generally Uski Storage Stack Frame mein hoti hai.
- Agar Reference Variable kisi Another Object ka Instance Field hai, to Woh Containing Object ke andar Store hota hai.
- Static Reference Field Class ki Static Storage se Associated hota hai.

### Example

```csharp
public class User
{
    public string Name;
}

public class Program
{
    public static void Main()
    {
        User user = new User();

        user.Name = "Amit";
    }
}
```

### Memory Understanding

- `new User()` Heap par User Object Create karta hai.
- `user` ek Reference Variable hai jo Us Object ko Refer karta hai.
- `Name` Instance Field Object ke andar Store hota hai.
- `user` Reference ke through hum Object ke Members Access karte hain.

### Important Points

- Object aur Object Reference Dono Different Concepts hain.
- Multiple Reference Variables Same Object ko Refer kar sakte hain.
- Ek Reference Variable ko `null` Assign karne se Object Immediately Destroy nahi hota.
- Jab Object ke liye Koi Reachable Reference nahi Bachta, Tab Garbage Collector Usko Eventually Collect Kar Sakta Hai.
- Garbage Collection ka Exact Time Guaranteed nahi hota.

**Important Note:**

Stack aur Heap ka Explanation Conceptual Understanding ke liye Useful hai. Actual Memory Placement JIT Compiler, Runtime aur Implementation Details par Depend Kar Sakti Hai. Isliye Har Reference Variable Hamesha Stack par Store Hota Hai, Aisa Kehna Correct Nahi Hai.

# Enums

## 1. What is an Enum in C#?

### Definition

- Enum ka Full Form **Enumeration** hai.
- Enum ek Value Type hai jo Related Named Constants ka Group Define karne ke liye use hota hai.
- Enum ka use tab karte hain jab kisi Variable ki Value Limited Predefined Options mein se ek honi chahiye.
- Enum Code ko Readable, Maintainable aur Type-Safe banata hai.
- By Default, Enum ka Underlying Data Type `int` hota hai.

### Example Samjho:

Tum ek Trading Application bana rahe ho.

Ek Order ki Different States ho sakti hain:

- Pending
- Processing
- Executed
- Cancelled
- Rejected

In sabhi Predefined States ko Represent karne ke liye Enum use kar sakte hain.

### Code

```csharp
public enum OrderStatus
{
    Pending,
    Processing,
    Executed,
    Cancelled,
    Rejected
}
```

---

## 2. Why Do We Use Enums Instead of String or Integer Constants?

### Concept

- Enum ka use Related Predefined Values ko Meaningful Names ke through Represent karne ke liye hota hai.
- Agar hum String use karte hain, toh Typing Mistakes ho sakti hain.
- Agar Integer Constants use karte hain, toh Code Readability kam ho sakti hai.
- Enum Compile-Time Type Safety provide karta hai.
- Enum ki help se Invalid Values Assign karne ke Chances Reduce hote hain.

### Example Using String

```csharp
string status = "Pending";
status = "Pendding"; // Typing Mistake
```

- String mein koi bhi Text Assign kar sakte hain.
- Compiler `"Pendding"` ko Invalid Order Status ke roop mein Identify nahi karega.

### Example Using Integer Constants

```csharp
const int Pending = 0;
const int Executed = 1;

int status = 5;
```

- Integer Variable mein koi bhi Integer Assign kar sakte hain.
- Isliye Invalid Status Assign hone ka Risk hota hai.

### Example Using Enum

```csharp
public enum OrderStatus
{
    Pending,
    Executed,
    Cancelled
}

OrderStatus status = OrderStatus.Pending;

// Compile-Time Error
// status = 5;
```

**Key Benefits:**

- Better Readability.
- Compile-Time Type Safety.
- Easy Maintenance.
- Related Constants ka Logical Group.

---

## 3. How Do You Declare and Use an Enum?

### Concept

- Enum Declare karne ke liye `enum` Keyword use karte hain.
- Enum ke andar Members Define karte hain.
- Enum ke Members ko Access karne ke liye Enum Name aur Member Name use karte hain.
- Enum Variable mein Sirf Us Enum ke Valid Members Assign kar sakte hain.

### Syntax

```csharp
enum EnumName
{
    Value1,
    Value2,
    Value3
}
```

### Example

```csharp
public enum OrderType
{
    Market,
    Limit,
    StopLoss,
    StopLimit
}

public class Order
{
    public OrderType Type { get; set; }
}

public class Program
{
    public static void Main()
    {
        Order order = new Order();

        order.Type = OrderType.Market;

        Console.WriteLine(order.Type);
    }
}
```

**Output:**

```text
Market
```

---

## 4. What is the Default Underlying Data Type of an Enum?

### Concept

- C# mein Enum ka Default Underlying Data Type `int` hota hai.
- Underlying Data Type ka matlab hai ki Enum ke Members ki Actual Numeric Values kis Data Type mein Store hoti hain.
- Agar Hum Explicitly Underlying Data Type Specify Nahi Karte, Toh Compiler Automatically `int` Use Karta Hai.

### Example

```csharp
public enum OrderStatus
{
    Pending,
    Executed,
    Cancelled
}
```

Internally Values:

```text
Pending   = 0
Executed  = 1
Cancelled = 2
```

### Check Underlying Data Type

```csharp
Type type = Enum.GetUnderlyingType(typeof(OrderStatus));

Console.WriteLine(type);
```

**Output:**

```text
System.Int32
```

---

## 5. What is the Default Value Assigned to the First Enum Member?

### Concept

- By Default, Enum ke First Member ki Value `0` hoti hai.
- Uske Baad Har Next Member ki Value Previous Member se `1` Increment hoti hai.
- Agar Hum Explicit Value Assign Nahi Karte, Toh Compiler Automatically Values Assign Karta Hai.

### Example

```csharp
public enum OrderStatus
{
    Pending,
    Processing,
    Executed,
    Cancelled
}
```

Internally Values:

```text
Pending    = 0
Processing = 1
Executed   = 2
Cancelled  = 3
```

### Important Point

Enum ka Default Value `0` hota hai, chahe `0` kisi Named Member ke saath Explicitly Assign na kiya gaya ho.

Example:

```csharp
public enum OrderStatus
{
    Pending = 1,
    Executed = 2,
    Cancelled = 3
}

OrderStatus status = default;

Console.WriteLine((int)status);
```

**Output:**

```text
0
```

- Yahan `0` kisi Named Member ko Represent nahi karta.
- Lekin Enum Variable ki Default Value Phir Bhi `0` hi hogi.

---

## 6. Can We Explicitly Assign Values to Enum Members?

### Concept

- Yes, Hum Enum Members ko Explicitly Numeric Values Assign Kar Sakte Hain.
- Default Values Automatically Assign Hoti Hain, Lekin Hum Apni Requirement ke According Values Define Kar Sakte Hain.
- Agar Kisi Member ko Explicit Value Assign Karte Hain, Toh Next Member ki Value Previous Member ki Value se `1` Increment Hoti Hai.

### Example

```csharp
public enum OrderStatus
{
    Pending = 10,
    Processing = 20,
    Executed = 30,
    Cancelled = 40
}
```

### Mixed Assignment

```csharp
public enum OrderStatus
{
    Pending = 1,
    Processing,
    Executed = 10,
    Cancelled
}
```

Internally Values:

```text
Pending    = 1
Processing = 2
Executed   = 10
Cancelled  = 11
```

---

## 7. Can Multiple Enum Members Have the Same Underlying Value?

### Concept

- Yes, C# mein Multiple Enum Members ko Same Underlying Value Assign Kar Sakte Hain.
- Is Concept ko Enum Value Aliasing Kehte Hain.
- Iska Use Tab Hota Hai Jab Different Names Same Logical Value ko Represent Karte Hain.
- Dono Members ki Underlying Numeric Value Same Hoti Hai.

### Example

```csharp
public enum PaymentStatus
{
    Pending = 0,
    Processing = 1,
    Completed = 2,
    Success = 2,
    Failed = 3
}
```

### Usage

```csharp
PaymentStatus status = PaymentStatus.Completed;

Console.WriteLine((int)PaymentStatus.Completed);
Console.WriteLine((int)PaymentStatus.Success);

Console.WriteLine(
    PaymentStatus.Completed == PaymentStatus.Success
);
```

**Output:**

```text
2
2
True
```

### Important Point

- `Enum.GetName()` Same Numeric Value ke liye Ek Matching Name Return Karta Hai, Lekin Kaunsa Alias Return Hoga Ye Guaranteed Nahi Hai.
- `Enum.GetNames()` Sabhi Names Return Karta Hai, Including Aliases.
- `Enum.IsDefined()` Check Karta Hai ki Koi Numeric Value Enum mein Defined Hai Ya Nahi.

---

## 8. Can We Change the Underlying Data Type of an Enum?

### Concept

- Yes, C# mein Enum ka Underlying Data Type Change Kar Sakte Hain.
- Default Underlying Data Type `int` hota hai.
- Hum Enum ke liye Different Integral Data Types Specify Kar Sakte Hain.
- Enum ka Underlying Data Type `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long` ya `ulong` ho sakta hai.
- Floating Point Data Types jaise `float` aur `double` Allowed Nahi Hote.

### Syntax

```csharp
enum EnumName : DataType
{
    Value1,
    Value2
}
```

### Example

```csharp
public enum TradingMode : byte
{
    Live = 1,
    Paper = 2,
    Backtesting = 3
}
```

### Check Underlying Data Type

```csharp
Type type = Enum.GetUnderlyingType(typeof(TradingMode));

Console.WriteLine(type);
```

**Output:**

```text
System.Byte
```

### Important Point

- Underlying Data Type Change Karne se Enum Members ki Values ki Range Change Ho Jati Hai.
- Example: `byte` ki Range 0 se 255 tak hoti hai.
- Isliye `byte` Enum mein 255 se Greater Value Assign Nahi Kar Sakte.

---

## 9. What is the Difference Between Enum and Constant?

### Enum

- Enum Related Named Constants ka Group Define karta hai.
- Enum Type-Safe hota hai.
- Enum ke Members Generally Ek Common Logical Category ko Represent Karte Hain.
- Enum ka Use Limited Predefined Options Represent Karne ke Liye Hota Hai.

### Constant

- Constant Ek Fixed Value Hoti Hai Jo Compile-Time par Define Hoti Hai.
- Constant Declare Karne ke Liye `const` Keyword Use Karte Hain.
- Constant ki Value Declare Karne ke Baad Change Nahi Kar Sakte.
- Constant ka Use Fixed Values Represent Karne ke Liye Hota Hai.

### Example Using Enum

```csharp
public enum OrderStatus
{
    Pending,
    Executed,
    Cancelled
}
```

### Example Using Constant

```csharp
public class TradingConstants
{
    public const int MaxOrderQuantity = 1000;

    public const double MinimumCapital = 5000;
}
```

### Key Differences

| Enum | Constant |
|---|---|
| Related Named Values ka Group hota hai. | Ek Fixed Value Define karta hai. |
| Enum Type-Safe hota hai. | Constant ka Type Uski Declaration par Depend karta hai. |
| Multiple Related Options Represent karta hai. | Fixed Value Represent karta hai. |
| `enum` Keyword use hota hai. | `const` Keyword use hota hai. |

### When To Use?

- Order Status, Payment Status, User Role jaise Predefined Options ke liye Enum Use Karo.
- Maximum Quantity, Minimum Capital, Tax Rate jaise Fixed Values ke liye Constant Use Karo.

---

## 10. What is the [Flags] Attribute in Enum, and When Do We Use It?

### Concept

- `[Flags]` ek Attribute hai jo Enum ko Bitwise Flags ke Roop Mein Use Karne ke Intent ko Indicate Karta Hai.
- Iska Use Tab Hota Hai Jab Ek Variable ke Andar Multiple Options ya Permissions Combine Karni Hoti Hain.
- Flags Enum mein Generally Har Member ko Powers of 2 ki Value Assign Karte Hain.
- Isse Har Flag ka Unique Bit Represent Hota Hai.
- Multiple Flags Combine Karne ke Liye Bitwise OR (`|`) Operator Use Karte Hain.
- Kisi Specific Flag ko Check Karne ke Liye Bitwise AND (`&`) Operator Use Karte Hain.

### Example

```csharp
[Flags]
public enum OrderPermission
{
    None = 0,
    View = 1,
    Create = 2,
    Modify = 4,
    Cancel = 8
}
```

### 1. Assign Multiple Permissions

```csharp
OrderPermission permission =
    OrderPermission.View |
    OrderPermission.Create;

Console.WriteLine(permission);
```

**Output:**

```text
View, Create
```

### 2. Check Specific Permission

```csharp
bool hasViewPermission =
    (permission & OrderPermission.View) == OrderPermission.View;

Console.WriteLine(hasViewPermission);
```

**Output:**

```text
True
```

### 3. Add New Permission

```csharp
permission |= OrderPermission.Modify;

Console.WriteLine(permission);
```

**Output:**

```text
View, Create, Modify
```

### 4. Remove Existing Permission

```csharp
permission &= ~OrderPermission.Create;

Console.WriteLine(permission);
```

**Output:**

```text
View, Modify
```

### 5. Check Multiple Permissions

```csharp
OrderPermission required =
    OrderPermission.View |
    OrderPermission.Modify;

bool hasAllPermissions =
    (permission & required) == required;

Console.WriteLine(hasAllPermissions);
```

**Output:**

```text
True
```

### Important Points

- `[Flags]` Attribute Lagana Technically Mandatory Nahi Hai, Lekin Combined Bitwise Values ko Represent Karne ke Liye Recommended Hai.
- Flags Enum mein Values ko Generally Powers of 2 Assign Karte Hain.
- `None = 0` ka Matlab Koi Permission Nahi.
- `|` Operator Multiple Permissions Combine Karta Hai.
- `&` Operator Specific Permission Check Karne Mein Help Karta Hai.
- `~` Operator Bits Invert Karta Hai, Jiska Use Permission Remove Karne Mein Hota Hai.


# Interfaces (12 Questions)

## 1. What is an Interface in C#?

### Real World Example

Samjho tum ek Trading Application build kar rahe ho.

Tumhari application mein Different Types ke Orders Place kiye jaate hain:

1. **Equity Order:** Iske liye Equity Margin Required hota hai.
2. **Equity F&O Order:** Iske liye SPAN Margin aur Exposure Margin Required hota hai.
3. **Commodity F&O Order:** Iske liye SPAN Margin, Exposure Margin aur Additional Margin Required hota hai.

Ab in sabhi Orders ke Margin Requirements Different hain.

Lekin Ek Common Point Hai:

- Har Order ko Process karne se Pehle Margin Calculate aur Validate karna Required hai.
- Har Order ko Apni Requirement ke According Margin Calculation Perform karni hai.
- Sabhi Margin Calculators ko Ek Common Contract Follow Karna Chahiye.

### Approach 1: Without Interface

Suppose Hum Ek `MarginCalculator` Class Create Karte Hain.

Is Class ke Andar Different Order Types ke According Margin Calculation ka Logic Likhenge.

```csharp
public class MarginCalculator
{
    public void CalculateMargin(string orderType)
    {
        if (orderType == "Equity")
        {
            Console.WriteLine("Calculating Equity Margin");
        }
        else if (orderType == "EquityFNO")
        {
            Console.WriteLine("Calculating SPAN + Exposure Margin");
        }
        else if (orderType == "CommodityFNO")
        {
            Console.WriteLine("Calculating Commodity Margin");
        }
    }
}
```

### Problem With This Approach

- Agar Future Mein New Order Type Add Hota Hai, Toh Existing Class Modify Karni Padegi.
- Different Margin Calculation Logics Ek Hi Class Mein Accumulate Ho Jayenge.
- Code Maintain Karna Difficult Ho Sakta Hai.
- New Implementations Add Karne Ke Liye Existing Code Mein Changes Karne Pad Sakte Hain.

### Approach 2: Using Interface

Ab Hum Ek Interface Define Karenge Jiska Naam `IMarginCalculator` Hoga.

Is Interface Ke Andar Ek Common Contract Define Karenge:

`CalculateMargin()`

Jo Bhi Class Is Interface Ko Implement Karegi, Usko Apni Margin Calculation Implementation Provide Karni Hogi.

### Visualization

```mermaid
flowchart TD
    A["IMarginCalculator Interface"]
    A --> B["EquityMarginCalculator"]
    A --> C["EquityFnoMarginCalculator"]
    A --> D["CommodityMarginCalculator"]
    B --> E["Equity Margin Logic"]
    C --> F["SPAN + Exposure Logic"]
    D --> G["SPAN + Exposure + Additional Logic"]
```

### Code

```csharp
public interface IMarginCalculator
{
    double CalculateMargin(double orderValue);
}

public class EquityMarginCalculator : IMarginCalculator
{
    public double CalculateMargin(double orderValue)
    {
        return orderValue * 0.20;
    }
}

public class EquityFnoMarginCalculator : IMarginCalculator
{
    public double CalculateMargin(double orderValue)
    {
        return orderValue * 0.15;
    }
}

public class CommodityMarginCalculator : IMarginCalculator
{
    public double CalculateMargin(double orderValue)
    {
        return orderValue * 0.25;
    }
}
```

### How Interface Works?

- `IMarginCalculator` Ek Contract Define Karta Hai.
- Jo Class Is Interface Ko Implement Karegi, Usko `CalculateMargin()` Implement Karna Hoga.
- Har Class Apni Requirement Ke According Margin Calculation Logic Provide Karegi.
- Future Mein New Margin Type Add Karne Ke Liye New Class Create Karke Same Interface Implement Kar Sakte Hain.

### Definition

- Interface Ek Contract Hota Hai Jo Define Karta Hai Ki Implementing Class Ke Paas Kaunse Members Hone Chahiye.
- Interface Common Functionality Ka Structure Define Karta Hai.
- Implementing Class Apni Requirement Ke According Implementation Provide Karti Hai.

---

## 2. Why Do We Need Interfaces?

### Real World Example

Samjho Tumhari Trading Application Mein Different Services Available Hain:

1. Margin Service
2. Logging Service
3. Notification Service

Har Class Ko Ye Saari Services Required Nahi Hain.

- `OrderProcessor` Ko Margin Calculation Aur Logging Dono Required Hain.
- `MarginCalculator` Ko Sirf Margin Calculation Required Hai.
- `NotificationService` Ko Sirf Notification Send Karna Hai.

Agar Hum Ek Common Base Class Bana Dein Jisme Ye Saare Methods Hon, Toh Classes Ko Unnecessary Members Inherit Karne Pad Sakte Hain.

Interface Is Problem Ko Solve Karne Mein Help Karta Hai.

### 1. Loose Coupling

- Loose Coupling Ka Matlab Hai Ki Ek Class Dusri Class Ki Concrete Implementation Par Directly Depend Na Kare.
- Instead, Class Ek Common Interface Par Depend Kare.
- Isse Different Implementations Ko Replace Karna Easy Ho Jata Hai.

**Example:**

```csharp
public class OrderProcessor
{
    private readonly IMarginCalculator _marginCalculator;

    public OrderProcessor(IMarginCalculator marginCalculator)
    {
        _marginCalculator = marginCalculator;
    }

    public void ProcessOrder(double orderValue)
    {
        double margin = _marginCalculator.CalculateMargin(orderValue);

        Console.WriteLine($"Required Margin: {margin}");
    }
}
```

Ab Different Implementations Pass Kar Sakte Hain.

```csharp
IMarginCalculator calculator = new EquityMarginCalculator();

OrderProcessor processor = new OrderProcessor(calculator);

processor.ProcessOrder(10000);
```

### 2. Extensibility

- Extensibility Ka Matlab Hai Existing System Mein New Functionality Add Karna Without Unnecessary Changes In Existing Code.
- Interface Ek Common Contract Provide Karta Hai.
- Future Mein New Implementation Add Karne Ke Liye Existing Interface Implement Karke New Class Create Kar Sakte Hain.

**Example:**

Future Mein Commodity Margin Calculator Add Karna Ho, Toh `IMarginCalculator` Implement Karke New Class Create Kar Sakte Hain.

### 3. Abstraction

- Interface Implementation Details Hide Karta Hai.
- Interface Define Karta Hai Ki Kya Functionality Available Honi Chahiye.
- Actual Implementation Implementing Class Provide Karti Hai.

**Example:**

`OrderProcessor` Ko Sirf `CalculateMargin()` Method Call Karna Hai. Usko Ye Pata Hone Ki Requirement Nahi Hai Ki Margin Internally Kaise Calculate Ho Raha Hai.

### 4. Polymorphism

- Interface Ki Help Se Different Implementations Ko Same Interface Reference Ke Through Handle Kar Sakte Hain.
- Ek Common Interface Reference Different Implementing Objects Ko Refer Kar Sakta Hai.

**Example:**

```csharp
IMarginCalculator calculator;

calculator = new EquityMarginCalculator();

calculator = new CommodityMarginCalculator();
```

### 5. Maintainability

- Different Implementations Separate Classes Mein Maintain Hoti Hain.
- Ek Implementation Mein Changes Karne Se Generally Dusri Implementations Ko Modify Karne Ki Requirement Nahi Hoti.
- Isse Code Manage Aur Test Karna Easy Hota Hai.

### Visualization

```mermaid
flowchart TD
    A["OrderProcessor"] --> B["IMarginCalculator"]
    B --> C["EquityMarginCalculator"]
    B --> D["EquityFnoMarginCalculator"]
    B --> E["CommodityMarginCalculator"]
```

### Important Points

Interfaces Mainly Following Benefits Provide Karte Hain:

- Loose Coupling
- Extensibility
- Abstraction
- Polymorphism
- Maintainability
- Testability

---

## 3. What is the Difference Between an Interface and a Class?

### Real World Example

Samjho Tum Ek Payment Application Build Kar Rahe Ho.

Tumhare Application Mein Different Payment Methods Available Hain:

- Credit Card
- Debit Card
- UPI
- Net Banking

Ab Tum Chahte Ho Ki Har Payment Method Mein Ek Common Functionality Honi Chahiye:

`ProcessPayment()`

Iske Liye Tum Ek `IPayment` Interface Create Kar Sakte Ho.

Lekin Har Payment Method Ki Apni Implementation Hogi.

```csharp
public interface IPayment
{
    void ProcessPayment(double amount);
}

public class UpiPayment : IPayment
{
    public void ProcessPayment(double amount)
    {
        Console.WriteLine("Processing UPI Payment");
    }
}

public class CardPayment : IPayment
{
    public void ProcessPayment(double amount)
    {
        Console.WriteLine("Processing Card Payment");
    }
}
```

### Concept

**Interface:**

- Interface Ka Main Purpose Related Classes Ke Liye Common Contract Define Karna Hai.
- Interface Define Karta Hai Ki Implementing Class Ko Kaunse Members Provide Karne Hain.
- Interface Ka Instance Directly Create Nahi Kar Sakte.
- Interface Multiple Interfaces Inherit Kar Sakta Hai.
- Interface Ka Use Abstraction Aur Loose Coupling Achieve Karne Ke Liye Hota Hai.

**Class:**

- Class Ek Blueprint Ya Template Hoti Hai.
- Class State Aur Behaviour Define Kar Sakti Hai.
- Class Fields, Properties, Constructors Aur Methods Contain Kar Sakti Hai.
- Class Ka Object Create Kar Sakte Hain, Agar Class Abstract Nahi Hai.
- Class Dusri Class Se Inherit Kar Sakti Hai Aur Multiple Interfaces Implement Kar Sakti Hai.

### Key Differences

| Interface | Class |
|---|---|
| Contract Define Karta Hai. | Object Ka Blueprint Define Karti Hai. |
| Direct Object Create Nahi Kar Sakte. | Non-Abstract Class Ka Object Create Kar Sakte Hain. |
| Instance Fields Declare Nahi Kar Sakte. | Fields Declare Kar Sakte Hain. |
| Constructors Nahi Hote. | Constructors Hote Hain. |
| Multiple Interfaces Inherit Kar Sakta Hai. | Sirf Ek Direct Base Class Inherit Kar Sakti Hai. |
| Multiple Classes Implement Kar Sakti Hain. | Class Ka Object State Aur Behaviour Hold Karta Hai. |

### Important Point

Modern C# Interfaces Default Implementations Aur Static Members Bhi Support Karte Hain. Isliye Interface Ko Sirf Methods Ki Definition Tak Limited Samajhna Correct Nahi Hai.

---

## 4. Can an Interface Contain Fields?

### Real World Example

Samjho Tum Ek Trading Application Bana Rahe Ho.

Tumhare Paas Ek `IMarginCalculator` Interface Hai.

Har Margin Calculator Ko Margin Calculate Karna Hai.

Ab Tum Chahte Ho Ki Interface Ke Andar Ek Instance Field Ho:

`double marginAmount;`

Lekin C# Interfaces Mein Instance Fields Declare Karna Allowed Nahi Hai.

### Concept

- C# Interface Ke Andar Instance Fields Declare Nahi Kar Sakte.
- Interface Ka Purpose Contract Define Karna Hai, Object Ki Instance State Store Karna Nahi.
- Interface Ke Andar Properties Declare Kar Sakte Hain.
- Interface Constants (`const`) Declare Kar Sakta Hai.
- Modern C# Mein Static Fields Aur Static Properties Ke Kuch Forms Bhi Supported Hain, Subject To Language Rules.

### Incorrect Example

```csharp
public interface IMarginCalculator
{
    // Not Allowed
    // double marginAmount;
}
```

### Correct Approach Using Property

```csharp
public interface IMarginCalculator
{
    double MarginAmount { get; set; }
}

public class EquityMarginCalculator : IMarginCalculator
{
    public double MarginAmount { get; set; }
}
```

### Important Point

Java Aur C# Ke Interface Rules Different Hain. Java Interfaces Mein Bhi Normal Instance Fields Allowed Nahi Hote; Interface Fields Automatically Public Static Final Hote Hain.

---

## 5. Can an Interface Contain Properties and Methods?

### Real World Example

Samjho Tum Ek Trading Application Mein `IOrder` Interface Create Kar Rahe Ho.

Har Order Ke Paas Following Information Honi Chahiye:

- OrderId
- Quantity
- Price

Aur Har Order Ko Ek Common Behaviour Perform Karna Chahiye:

- PlaceOrder()
- CancelOrder()

Iske Liye Interface Properties Aur Methods Define Kar Sakta Hai.

### Concept

- Yes, C# Interface Properties Aur Methods Define Kar Sakta Hai.
- Interface Members Contract Define Karte Hain.
- Traditional Interface Members Ki Implementation Implementing Class Provide Karti Hai.
- Interface Properties Ke Andar `get` Aur `set` Accessors Declare Kar Sakte Hain.
- Interface Methods Parameters Aur Return Types Bhi Define Kar Sakte Hain.

### Code

```csharp
public interface IOrder
{
    int OrderId { get; set; }

    double Price { get; set; }

    void PlaceOrder();

    void CancelOrder();
}

public class EquityOrder : IOrder
{
    public int OrderId { get; set; }

    public double Price { get; set; }

    public void PlaceOrder()
    {
        Console.WriteLine("Equity Order Placed");
    }

    public void CancelOrder()
    {
        Console.WriteLine("Equity Order Cancelled");
    }
}
```

### Important Point

Interface Property Ka Matlab Ye Nahi Hai Ki Interface Automatically Backing Field Create Karega. Implementing Class Apni Property Implementation Aur Storage Decide Karti Hai.

---

## 6. Can We Create an Object of an Interface?

### Real World Example

Samjho Tumhare Paas Ek `IPayment` Interface Hai.

Aur Isko Implement Karne Wali Two Classes Hain:

- `UpiPayment`
- `CardPayment`

Ab Tum Directly `IPayment` Ka Object Create Nahi Kar Sakte, Kyunki Interface Ek Contract Hai, Complete Concrete Implementation Nahi.

Lekin Interface Reference Create Karke Implementing Class Ka Object Assign Kar Sakte Ho.

### Concept

- Interface Ka Direct Object Create Karna Allowed Nahi Hai.
- Interface Reference Variable Create Kar Sakte Hain.
- Interface Reference Us Class Ke Object Ko Refer Kar Sakta Hai Jo Interface Implement Karti Hai.
- Is Concept Ka Use Polymorphism Achieve Karne Ke Liye Hota Hai.

### Incorrect Example

```csharp
public interface IPayment
{
    void Pay();
}

// Not Allowed
// IPayment payment = new IPayment();
```

### Correct Example

```csharp
public interface IPayment
{
    void Pay();
}

public class UpiPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("UPI Payment");
    }
}

public class Program
{
    public static void Main()
    {
        IPayment payment = new UpiPayment();

        payment.Pay();
    }
}
```

**Output:**

```text
UPI Payment
```

### Important Point

Interface Reference Create Kar Sakte Hain, Lekin Interface Ka Direct Instance Create Nahi Kar Sakte.

---

## 7. Can a Class Implement Multiple Interfaces?

### Real World Example

Samjho Tum Ek Trading Application Build Kar Rahe Ho.

Tumhare Paas Ek `OrderProcessor` Class Hai.

Is Class Ko Following Responsibilities Perform Karni Hain:

1. Margin Calculate Karna.
2. Transaction Log Karna.
3. Notification Send Karna.

Ab In Responsibilities Ke Liye Separate Interfaces Define Kar Sakte Ho:

- `IMarginCalculator`
- `ILogger`
- `INotificationService`

Ek Single Class In Teeno Interfaces Ko Implement Kar Sakti Hai.

### Concept

- C# Mein Ek Class Multiple Interfaces Implement Kar Sakti Hai.
- Isse Class Different Contracts Follow Kar Sakti Hai.
- Har Interface Ke Required Members Implement Karne Padte Hain.
- Ye C# Mein Multiple Inheritance Of Interface Contracts Achieve Karne Ka Way Hai.

### Code

```csharp
public interface IMarginCalculator
{
    void CalculateMargin();
}

public interface ILogger
{
    void LogTransaction();
}

public interface INotificationService
{
    void SendNotification();
}

public class OrderProcessor :
    IMarginCalculator,
    ILogger,
    INotificationService
{
    public void CalculateMargin()
    {
        Console.WriteLine("Calculating Margin");
    }

    public void LogTransaction()
    {
        Console.WriteLine("Logging Transaction");
    }

    public void SendNotification()
    {
        Console.WriteLine("Sending Notification");
    }
}
```

### Visualization

```mermaid
flowchart TD
    A["IMarginCalculator"]
    B["ILogger"]
    C["INotificationService"]
    A --> D["OrderProcessor"]
    B --> D
    C --> D
```

### Important Point

Ek Class Multiple Interfaces Implement Kar Sakti Hai, Lekin Ek Class Directly Multiple Classes Se Inherit Nahi Kar Sakti.

---

## 8. Can an Interface Inherit From Another Interface?

### Real World Example

Samjho Tum Ek Trading Application Mein Different Types Ke Trading Services Define Kar Rahe Ho.

Ek Basic Interface Hai:

`ITrading`

Iske Andar Common Functionality Hai:

- Connect()
- Disconnect()

Ab Tum Ek Advanced Interface Banana Chahte Ho:

`IAdvancedTrading`

Isme Basic Trading Ke Saare Members Ke Saath Additional Functionality Bhi Honi Chahiye:

- ExecuteOrder()
- CancelOrder()

Toh `IAdvancedTrading` Interface `ITrading` Interface Ko Inherit Kar Sakta Hai.

### Concept

- Yes, Ek Interface Another Interface Ko Inherit Kar Sakta Hai.
- Interface Multiple Interfaces Se Bhi Inherit Kar Sakta Hai.
- Derived Interface Apne Base Interfaces Ke Members Bhi Inherit Karta Hai.
- Jo Class Derived Interface Implement Karegi, Usko Sabhi Required Members Implement Karne Honge.

### Code

```csharp
public interface ITrading
{
    void Connect();

    void Disconnect();
}

public interface IAdvancedTrading : ITrading
{
    void ExecuteOrder();

    void CancelOrder();
}

public class TradingService : IAdvancedTrading
{
    public void Connect()
    {
        Console.WriteLine("Connected");
    }

    public void Disconnect()
    {
        Console.WriteLine("Disconnected");
    }

    public void ExecuteOrder()
    {
        Console.WriteLine("Order Executed");
    }

    public void CancelOrder()
    {
        Console.WriteLine("Order Cancelled");
    }
}
```

### Visualization

```mermaid
flowchart TD
    A["ITrading"]
    A --> B["IAdvancedTrading"]
    B --> C["TradingService"]
```

### Multiple Interface Inheritance

```csharp
public interface ILogger
{
    void Log();
}

public interface INotification
{
    void Notify();
}

public interface ITradingService : ILogger, INotification
{
    void ExecuteTrade();
}
```

### Important Point

Interface Multiple Interfaces Inherit Kar Sakta Hai, Jabki Class Sirf Ek Direct Base Class Inherit Kar Sakti Hai.

---

## 9. What Happens When a Class Does Not Implement All the Interface Members?

### Real World Example

Samjho Tumne Ek `IPayment` Interface Create Kiya.

Is Interface Mein Two Methods Define Kiye:

- ProcessPayment()
- RefundPayment()

Ab Tumhari `UpiPayment` Class Is Interface Ko Implement Karti Hai.

Lekin Tumne Sirf `ProcessPayment()` Implement Kiya Aur `RefundPayment()` Implement Nahi Kiya.

Ab Problem Ye Hai Ki Class Ne Interface Ka Complete Contract Follow Nahi Kiya.

### Concept

- Agar Ek Non-Abstract Class Interface Implement Karti Hai, Toh Usko Interface Ke Saare Required Abstract Members Implement Karne Padte Hain.
- Agar Koi Required Member Implement Nahi Kiya, Toh Compile-Time Error Aata Hai.
- Lekin Abstract Class Interface Implement Karke Kuch Members Unimplemented Chhod Sakti Hai.
- Derived Concrete Class Ko Remaining Members Implement Karne Honge.
- Modern C# Default Interface Implementations Bhi Support Karta Hai, Isliye Har Interface Member Ke Liye Class Implementation Mandatory Nahi Hoti.

### Incorrect Example

```csharp
public interface IPayment
{
    void ProcessPayment();

    void RefundPayment();
}

public class UpiPayment : IPayment
{
    public void ProcessPayment()
    {
        Console.WriteLine("Payment Processed");
    }

    // RefundPayment() Missing
    // Compile-Time Error
}
```

### Correct Example

```csharp
public class UpiPayment : IPayment
{
    public void ProcessPayment()
    {
        Console.WriteLine("Payment Processed");
    }

    public void RefundPayment()
    {
        Console.WriteLine("Payment Refunded");
    }
}
```

### Important Point

Compiler Ensure Karta Hai Ki Concrete Class Interface Ke Required Contract Ko Fulfill Kare.

---

## 10. What is Explicit Interface Implementation?

### Real World Example

Samjho Tum Ek All-In-One Machine Build Kar Rahe Ho.

Is Machine Mein Two Functionalities Hain:

1. Printer
2. Scanner

Dono Interfaces Mein Same Method Name Hai:

`Print()`

Lekin Dono Methods Ka Behaviour Different Hona Chahiye.

- Printer Ka Print() Actual Document Print Karega.
- Scanner Ka Print() Scan Preview Generate Karega.

Ab Problem Ye Hai Ki Ek Class Mein Same Signature Wale Dono Methods Ko Normally Implement Karne Par Conflict Ho Sakta Hai.

Is Problem Ko Solve Karne Ke Liye Explicit Interface Implementation Use Karte Hain.

### Concept

- Explicit Interface Implementation Mein Interface Ka Name Method Ke Saath Specify Karte Hain.
- Iska Use Tab Hota Hai Jab Multiple Interfaces Mein Same Member Name Ho Aur Different Implementations Required Hon.
- Explicitly Implemented Members Ko Class Object Ke Through Directly Access Nahi Kar Sakte.
- In Members Ko Access Karne Ke Liye Interface Reference Required Hota Hai.
- Explicit Implementation Mein `public` Modifier Specify Nahi Kar Sakte.

### Code

```csharp
public interface IPrinter
{
    void Print();
}

public interface IScanner
{
    void Print();
}

public class AllInOneMachine : IPrinter, IScanner
{
    void IPrinter.Print()
    {
        Console.WriteLine("Printing Document...");
    }

    void IScanner.Print()
    {
        Console.WriteLine("Scanning Document...");
    }
}
```

### Calling Explicit Implementations

```csharp
AllInOneMachine machine = new AllInOneMachine();

IPrinter printer = machine;

IScanner scanner = machine;

printer.Print();

scanner.Print();
```

**Output:**

```text
Printing Document...
Scanning Document...
```

### Important Point

Explicit Interface Implementation Members Class Ke Public Interface Ka Part Nahi Hote. Unhe Corresponding Interface Reference Ke Through Access Kiya Jata Hai.

---

## 11. What is the Difference Between Abstract Class and Interface?

### Real World Example

Samjho Tum Ek Trading Application Develop Kar Rahe Ho.

Tumhare Application Mein Different Types Ke Orders Hain:

- Equity Order
- Commodity Order
- F&O Order

Ab Tumhe Common Functionality Define Karni Hai.

**Approach 1: Abstract Class**

Tum Ek `Order` Abstract Class Create Kar Sakte Ho.

Isme Common Properties Aur Methods Define Kar Sakte Ho:

- OrderId
- Quantity
- Price
- ValidateOrder()

Kuch Common Implementations Parent Class Mein Provide Kar Sakte Ho.

**Approach 2: Interface**

Tum Ek `ITradable` Interface Create Kar Sakte Ho.

Isme Common Contract Define Kar Sakte Ho:

- PlaceOrder()
- CancelOrder()

Ab Different Classes Apni Requirement Ke According In Members Ko Implement Kar Sakti Hain.

### Concept: Abstract Class

- Abstract Class Ek Base Class Hoti Hai Jiska Direct Object Create Nahi Kar Sakte.
- Isme Abstract Aur Normal Dono Types Ke Methods Ho Sakte Hain.
- Isme Fields, Properties Aur Constructors Ho Sakte Hain.
- Abstract Class Instance State Maintain Kar Sakti Hai.
- Ek Class Sirf Ek Direct Base Class Inherit Kar Sakti Hai.

### Concept: Interface

- Interface Ek Contract Define Karta Hai.
- Iska Direct Object Create Nahi Kar Sakte.
- Interface Instance Fields Aur Constructors Support Nahi Karta.
- Interface Properties, Methods, Events Aur Indexers Define Kar Sakta Hai.
- Ek Class Multiple Interfaces Implement Kar Sakti Hai.
- Modern C# Default Method Implementations Support Karta Hai.

### Code: Abstract Class

```csharp
public abstract class Order
{
    public int OrderId { get; set; }

    public double Price { get; set; }

    public void DisplayOrder()
    {
        Console.WriteLine($"Order ID: {OrderId}");
    }

    public abstract void ExecuteOrder();
}

public class EquityOrder : Order
{
    public override void ExecuteOrder()
    {
        Console.WriteLine("Executing Equity Order");
    }
}
```

### Code: Interface

```csharp
public interface ITradable
{
    void PlaceOrder();

    void CancelOrder();
}

public class CommodityOrder : ITradable
{
    public void PlaceOrder()
    {
        Console.WriteLine("Placing Commodity Order");
    }

    public void CancelOrder()
    {
        Console.WriteLine("Cancelling Commodity Order");
    }
}
```

### Key Differences

| Abstract Class | Interface |
|---|---|
| Abstract Class Ek Base Class Hai. | Interface Ek Contract Hai. |
| Direct Object Create Nahi Kar Sakte. | Direct Object Create Nahi Kar Sakte. |
| Fields Declare Kar Sakte Hain. | Instance Fields Declare Nahi Kar Sakte. |
| Constructors Hote Hain. | Constructors Nahi Hote. |
| Abstract Aur Normal Methods Dono Ho Sakte Hain. | Abstract Members Aur Default Implementations Dono Ho Sakte Hain. |
| Instance State Maintain Kar Sakti Hai. | Instance State Maintain Nahi Karta. |
| Ek Class Sirf Ek Base Class Inherit Kar Sakti Hai. | Ek Class Multiple Interfaces Implement Kar Sakti Hai. |

### When To Use?

**Abstract Class:**

- Jab Related Classes Ke Beech Common State Aur Common Implementation Share Karni Ho.
- Jab Parent Class Mein Shared Functionality Provide Karni Ho.

**Interface:**

- Jab Different Classes Ke Liye Common Contract Define Karna Ho.
- Jab Multiple Independent Classes Ko Same Capability Provide Karni Ho.
- Jab Loose Coupling Aur Polymorphism Achieve Karna Ho.

### Important Point

Abstract Class Aur Interface Dono Abstraction Achieve Karne Mein Help Karte Hain, Lekin Dono Ka Purpose Aur Design Different Hota Hai.

---

## 12. Can an Interface Contain Default Implementations of Methods?

### Real World Example

Samjho Tumhari Trading Application Mein Ek Interface Hai:

`ITradingService`

Initially Isme Sirf Ek Method Tha:

`ExecuteOrder()`

Ab Multiple Classes Is Interface Ko Implement Kar Rahi Hain.

Future Mein Tumhe Ek New Common Method Add Karna Hai:

`LogTransaction()`

Agar Tum Normal Abstract Interface Method Add Karoge, Toh Existing Implementing Classes Ko Bhi Is Method Ki Implementation Provide Karni Padegi.

Agar Bahut Saari Classes Hain, Toh Har Class Mein Changes Karne Pad Sakte Hain.

Is Problem Ko Solve Karne Ke Liye C# 8.0 Mein Default Interface Implementations Introduce Ki Gayi.

### Concept

- Yes, C# Interface Default Implementation Support Karta Hai.
- Default Implementation Mein Interface Ke Andar Method Ki Body Define Kar Sakte Hain.
- Implementing Class Ko Default Method Implement Karna Mandatory Nahi Hota.
- Class Apni Requirement Ke According Default Implementation Override Ya Reimplement Kar Sakti Hai.
- Default Interface Methods Ko Normally Interface Reference Ke Through Access Kiya Jata Hai.

### Code

```csharp
public interface ITradingService
{
    void ExecuteOrder();

    void LogTransaction()
    {
        Console.WriteLine("Default Transaction Logging");
    }
}

public class EquityTradingService : ITradingService
{
    public void ExecuteOrder()
    {
        Console.WriteLine("Executing Equity Order");
    }
}

public class CommodityTradingService : ITradingService
{
    public void ExecuteOrder()
    {
        Console.WriteLine("Executing Commodity Order");
    }

    public void LogTransaction()
    {
        Console.WriteLine("Custom Commodity Logging");
    }
}
```

### Calling Default Implementation

```csharp
ITradingService service = new EquityTradingService();

service.ExecuteOrder();

service.LogTransaction();
```

**Output:**

```text
Executing Equity Order
Default Transaction Logging
```

### Calling Custom Implementation

```csharp
ITradingService service = new CommodityTradingService();

service.ExecuteOrder();

service.LogTransaction();
```

**Output:**

```text
Executing Commodity Order
Custom Commodity Logging
```

### Important Points

- Default Interface Implementations C# 8.0 Mein Introduce Hui Thi.
- Default Method Implementation Interface Ke Andar Provide Hoti Hai.
- Implementing Class Ko Is Method Ko Implement Karna Mandatory Nahi Hai.
- Class Apni Implementation Provide Kar Sakti Hai.
- Default Interface Methods Ko Implementing Class Ke Object Se Directly Access Nahi Kar Sakte, Agar Class Ne Unhe Apne Public Members Ke Roop Mein Expose Nahi Kiya Hai.
- Default Interface Implementations Existing Interfaces Ko Extend Karne Mein Help Karti Hain Without Forcing Every Implementing Class To Add A New Implementation.



# 4. Encapsulation (10 Questions)

## 1. What is Encapsulation in C#?

### Real-World Example

Samjho tum ek Trading Application bana rahe ho. Har User ke paas Trading
Capital hai. User ko apni Capital deposit aur withdraw karne ki
permission hai, lekin User ko directly Capital ki value change karne ki
permission nahi deni chahiye.

Agar `capital` public field hai, toh koi bhi invalid value assign kar
sakta hai, jaise negative amount. Isliye data ko private rakhkar
controlled methods ya properties ke through access denge.

### Concept

-   Encapsulation ka matlab hai Data aur us Data par operate karne wale
    Methods ko ek Class ke andar bundle karna.
-   Encapsulation internal state ko direct, uncontrolled access se
    protect karta hai.
-   Access Modifiers aur Properties ki help se controlled access provide
    karte hain.
-   Iska main goal data integrity aur controlled modification hai.

### Code

``` csharp
public class TradingAccount
{
    private decimal capital;

    public decimal Capital
    {
        get { return capital; }
        private set { capital = value; }
    }

    public TradingAccount(decimal openingCapital)
    {
        if (openingCapital < 0)
            throw new ArgumentException("Capital cannot be negative.");

        Capital = openingCapital;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Deposit must be positive.");

        Capital += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > Capital)
            return false;

        Capital -= amount;
        return true;
    }
}
```

### Important Points

-   Data ko private rakhna encapsulation ka common technique hai.
-   Public methods aur properties controlled access provide karte hain.
-   Encapsulation sirf getters/setters likhne ka naam nahi; meaningful
    validation aur rules enforce karna bhi important hai.

------------------------------------------------------------------------

## 2. Why do we need Encapsulation?

### Real-World Example

Banking Application mein Account Balance ko consider karo. Agar customer
directly balance update kar sake, toh woh invalid ya unauthorized
changes kar sakta hai. Bank ko ensure karna hota hai ki deposit aur
withdrawal valid rules follow karein.

### Concept

Encapsulation ki need:

1.  **Data Protection:** Internal data ko uncontrolled access se protect
    karta hai.
2.  **Validation:** Invalid values ko reject kar sakte hain.
3.  **Maintainability:** Internal implementation change karne par
    external code ko zaroori nahi ki change karna pade.
4.  **Controlled Access:** Decide kar sakte hain kaun data read ya
    modify kar sakta hai.
5.  **Data Integrity:** Object ko invalid state mein jaane se rokne mein
    help karta hai.

### Code

``` csharp
public class BankAccount
{
    private decimal balance;

    public decimal Balance => balance;

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive.");

        balance += amount;
    }
}
```

### Important Point

Encapsulation security ka complete replacement nahi hai. Ye application
ke andar object state ko controlled banata hai; authentication,
authorization aur infrastructure security alag concerns hain.

------------------------------------------------------------------------

## 3. How do Access Modifiers help in achieving Encapsulation?

### Real-World Example

Trading Application mein User ka password hash, account balance aur
public profile information hoti hai. Har information sabhi classes ko
expose nahi karni chahiye.

-   Password hash ko sirf account-related internal logic access kare.
-   Balance ko controlled operations se update kiya jaye.
-   Display name ko public read access diya ja sakta hai.

### Concept

-   Access Modifiers define karte hain ki Class ke Members ko kahan se
    access kiya ja sakta hai.
-   `private` members sirf containing type ke andar accessible hote
    hain.
-   `public` members accessible API ka part hote hain.
-   `protected` members containing class aur derived classes mein
    accessible hote hain.
-   Appropriate access modifiers internal implementation hide karke
    controlled access provide karte hain.

### Code

``` csharp
public class TradingUser
{
    private string passwordHash;
    protected decimal internalLimit;

    public string DisplayName { get; private set; }

    public TradingUser(string displayName, string hash)
    {
        DisplayName = displayName;
        passwordHash = hash;
    }
}
```

### Important Point

Default access level bhi yaad rakho: Class ke members default `private`
hote hain, jabki top-level types default `internal` hote hain.

------------------------------------------------------------------------

## 4. What are the different Access Modifiers in C#?

### Real-World Example

Ek Trading Platform mein kuch members sirf current class ke liye, kuch
derived account classes ke liye, kuch same assembly ke liye aur kuch
external application ke liye available hone chahiye.

### Concept

C# ke main access modifiers:

  -----------------------------------------------------------------------
  Modifier                            Access
  ----------------------------------- -----------------------------------
  `public`                            Har jagah, subject to containing
                                      type accessibility

  `private`                           Sirf containing type ke andar

  `protected`                         Containing type aur derived types

  `internal`                          Same assembly ke andar

  `protected internal`                Same assembly **ya** derived type
                                      (including outside assembly)

  `private protected`                 Same assembly ke andar derived
                                      types
  -----------------------------------------------------------------------

### Code

``` csharp
public class Account
{
    public string AccountName;
    private decimal balance;
    protected decimal riskLimit;
    internal int internalCode;
    protected internal string category;
    private protected string auditNote;
}
```

### Important Points

-   `protected internal` ka meaning **OR** hai: same assembly ya derived
    class.
-   `private protected` ka meaning **AND** hai: derived class aur same
    assembly dono.
-   Top-level class par `private` aur `protected` normally apply nahi
    hote; nested types ke rules different hain.

------------------------------------------------------------------------

## 5. What is the difference between private, protected, and public?

### Real-World Example

Trading Account mein:

-   `balance` ko sirf Account class manage kare --- private.
-   `riskLimit` ko Account aur uski derived classes access karein ---
    protected.
-   `AccountNumber` ko external application read kar sake --- public.

### Concept and Code

``` csharp
public class Account
{
    private decimal balance = 10000;

    protected decimal riskLimit = 5000;

    public string AccountNumber = "ACC-101";

    public decimal GetBalance()
    {
        return balance;
    }
}

public class MarginAccount : Account
{
    public void CheckRisk()
    {
        // Accessible: protected member
        Console.WriteLine(riskLimit);

        // Not accessible directly: private member
        // Console.WriteLine(balance);

        // Accessible: public member
        Console.WriteLine(AccountNumber);
    }
}
```

### Key Difference

-   `private`: Sirf same containing class.
-   `protected`: Same class aur derived classes.
-   `public`: Accessible wherever the containing type itself is
    accessible.

------------------------------------------------------------------------

## 6. What is the difference between private protected and protected internal?

### Real-World Example

Suppose ek financial application mein `BaseAccount` class hai aur uski
derived classes hain.

-   Kuch members same assembly ki derived account classes ko hi access
    dene hain --- `private protected`.
-   Kuch members same assembly ke code ko ya kisi bhi assembly ki
    derived class ko access dene hain --- `protected internal`.

### Concept

**protected internal** - Same assembly ke kisi accessible code se access
ho sakta hai. - Another assembly mein derived class se bhi access ho
sakta hai. - Dono conditions mein se koi ek sufficient hai.

**private protected** - Sirf derived class access kar sakti hai, aur
derived class same assembly mein honi chahiye. - Dono conditions
required hain.

### Code

``` csharp
public class BaseAccount
{
    protected internal decimal SharedRiskLimit = 10000;

    private protected decimal InternalRiskLimit = 5000;
}

public class DerivedAccount : BaseAccount
{
    public void CheckLimits()
    {
        Console.WriteLine(SharedRiskLimit);
        Console.WriteLine(InternalRiskLimit);
    }
}
```

### Important Point

`protected internal` = protected OR internal access.\
`private protected` = protected AND internal access.

------------------------------------------------------------------------

## 7. How can we achieve Encapsulation using Properties?

### Real-World Example

Trading Account ki Quantity zero ya negative nahi honi chahiye. Agar
`Quantity` public field hai, toh koi bhi invalid value assign kar sakta
hai. Property ke `set` accessor mein validation laga sakte hain.

### Concept

-   Property ek controlled access mechanism provide karti hai.
-   `get` value read karne ke liye aur `set` value assign karne ke liye
    hota hai.
-   `set` ke andar `value` keyword incoming value represent karta hai.
-   Accessors ke access levels different rakh sakte hain.

### Code

``` csharp
public class Order
{
    private int quantity;

    public int Quantity
    {
        get { return quantity; }
        set
        {
            if (value <= 0)
                throw new ArgumentException("Quantity must be positive.");

            quantity = value;
        }
    }
}
```

### Important Point

Property ke through validation, read-only access, restricted write
access aur computed values provide kar sakte hain.

------------------------------------------------------------------------

## 8. What is the difference between get, set, and init accessors?

### Real-World Example

Jab Trading Order create hota hai, uska `OrderId` assign hota hai aur
baad mein change nahi hona chahiye. Lekin `Status` ko order processing
ke dauran update karna padta hai.

### Concept

-   `get`: Property ki value read karta hai.
-   `set`: Property ki value create hone ke baad bhi assign ya update
    karne deta hai.
-   `init`: Property ko object initialization ke time set karne deta
    hai; normal later assignment allowed nahi hoti.
-   `set` aur `init` ke andar `value` keyword incoming value hota hai.

### Code

``` csharp
public class Order
{
    public int OrderId { get; init; }

    public string Symbol { get; set; }

    public string Status { get; private set; } = "Pending";

    public void Execute()
    {
        Status = "Executed";
    }
}
```

### Usage

``` csharp
var order = new Order
{
    OrderId = 101,
    Symbol = "RELIANCE"
};

// Allowed
order.Symbol = "TCS";

// Not allowed after initialization
// order.OrderId = 102;
```

### Important Points

-   `init` C# 9.0 mein introduce hua.
-   `init` property object initializer ya constructor ke initialization
    context mein set ki ja sakti hai.
-   `private set` ka matlab property ko containing class ke andar update
    kar sakte hain, external callers nahi.

------------------------------------------------------------------------

## 9. What is the difference between a Read-Only Property and a Property with a Private Setter?

### Real-World Example

Trading Order ka `OrderId` create hone ke baad kabhi change nahi hona
chahiye. Lekin `Status` ko sirf Order class ke internal methods update
kar sakein.

### Concept

**Read-Only Property** - Sirf `get` accessor hota hai. - Value
constructor ya initializer ke through initialize ki ja sakti hai,
depending on declaration. - Property ko normally baad mein assign nahi
kar sakte.

**Private Setter Property** - `get` public ho sakta hai aur `set`
private. - External code value read kar sakta hai. - Containing class ke
methods value update kar sakte hain.

### Code

``` csharp
public class Order
{
    public int OrderId { get; }

    public string Status { get; private set; }

    public Order(int orderId)
    {
        OrderId = orderId;
        Status = "Pending";
    }

    public void Execute()
    {
        Status = "Executed";
    }
}
```

### Key Difference

-   `get` only: Property ke paas setter hi nahi hota.
-   `private set`: Setter exist karta hai, lekin sirf containing class
    ke andar accessible hota hai.

------------------------------------------------------------------------

## 10. How does Encapsulation help in Data Validation and Data Security?

### Real-World Example

Banking Application mein Customer withdrawal request karta hai. System
ko check karna hai:

-   Amount positive hai ya nahi.
-   Account mein sufficient balance hai ya nahi.
-   Withdrawal allowed hai ya nahi.

Agar balance ko directly public bana diya, toh ye business rules bypass
ho sakte hain.

### Concept

-   Encapsulation data ko controlled methods aur properties ke through
    expose karta hai.
-   Validation invalid input ko reject kar sakti hai.
-   Business rules ko ek central place par enforce kar sakte hain.
-   Internal data ko direct modification se protect kar sakte hain.

### Code

``` csharp
public class BankAccount
{
    private decimal balance;

    public decimal Balance => balance;

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Invalid deposit amount.");

        balance += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > balance)
            return false;

        balance -= amount;
        return true;
    }
}
```

### Important Point

Encapsulation application-level data integrity improve karta hai. Ye
apne aap encryption, authentication ya authorization provide nahi karta.

------------------------------------------------------------------------

# 5. Abstraction (10 Questions)

## 1. What is Abstraction in C#?

### Real-World Example

Samjho tum ek Trading Application use kar rahe ho. User ko sirf
`PlaceOrder()` button press karna hota hai. User ko ye jaanne ki
zaroorat nahi hoti ki internally broker connection kaise establish hua,
margin kaise calculate hua, order exchange tak kaise gaya.

User ko required functionality expose hoti hai aur unnecessary
implementation details hide rehti hain.

### Concept

-   Abstraction ka matlab hai essential features expose karna aur
    unnecessary implementation details hide karna.
-   User ko batate hain ki object kya kar sakta hai, bina har internal
    step expose kiye.
-   C# mein abstraction achieve karne ke liye abstract classes aur
    interfaces use kar sakte hain.

### Code

``` csharp
public interface IOrderService
{
    void PlaceOrder();
}

public class TradingService : IOrderService
{
    public void PlaceOrder()
    {
        ValidateOrder();
        CalculateMargin();
        SendToExchange();
    }

    private void ValidateOrder() { }
    private void CalculateMargin() { }
    private void SendToExchange() { }
}
```

### Important Point

Abstraction ka focus **what an object does** par hota hai, jabki
encapsulation ka focus **data aur implementation ko controlled boundary
ke andar rakhne** par hota hai.

------------------------------------------------------------------------

## 2. Why do we need Abstraction?

### Real-World Example

Trading Application mein User ko order place karna hai. Agar User ko
validation, margin calculation, broker API aur exchange communication ke
saare internal steps manually handle karne padein, toh system use karna
complex ho jayega.

### Concept

Abstraction ki need:

1.  **Complexity Hide Karna:** Internal implementation details user se
    hide rehti hain.
2.  **Simple Interface:** User ko limited aur meaningful operations
    milte hain.
3.  **Maintainability:** Internal implementation change karne par caller
    ka code same reh sakta hai.
4.  **Loose Coupling:** Caller implementation details ke bajaye contract
    par depend kar sakta hai.
5.  **Reusability:** Common abstraction ke through different
    implementations use kar sakte hain.

### Example

``` csharp
IOrderService orderService = new TradingService();

orderService.PlaceOrder();
```

Caller ko `PlaceOrder()` call karna hai. Internal processing class
handle karti hai.

------------------------------------------------------------------------

## 3. How can we achieve Abstraction in C#?

### Real-World Example

Payment Application mein UPI, Card aur Net Banking ke through payment ho
sakti hai. Customer ko common `Pay()` operation chahiye, lekin har
payment method ka internal process different hai.

### Concept

C# mein abstraction mainly in ways se achieve kar sakte hain:

1.  **Interface:** Common contract define karta hai.
2.  **Abstract Class:** Common contract ke saath shared state aur
    implementation bhi provide kar sakti hai.
3.  **Access Modifiers:** Internal implementation details ko hide karne
    mein help karte hain.

### Code Using Interface

``` csharp
public interface IPayment
{
    void Pay(decimal amount);
}

public class UpiPayment : IPayment
{
    public void Pay(decimal amount)
    {
        Console.WriteLine($"UPI Payment: {amount}");
    }
}
```

### Code Using Abstract Class

``` csharp
public abstract class Payment
{
    public abstract void Pay(decimal amount);

    protected void ValidateAmount(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Invalid amount.");
    }
}
```

------------------------------------------------------------------------

## 4. What is an Abstract Class?

### Real-World Example

Trading Application mein har Order ke paas OrderId, Quantity aur Price
hota hai. Lekin Equity Order aur Commodity Order ki execution logic
different ho sakti hai.

Hum ek common `Order` abstract class bana sakte hain jo shared data aur
common functionality provide kare, aur child classes apni execution
logic implement karein.

### Concept

-   Abstract Class ek aisi class hoti hai jise `abstract` keyword se
    declare karte hain.
-   Iska direct object create nahi kar sakte.
-   Isme Abstract Methods aur Normal Methods dono ho sakte hain.
-   Isme Fields, Properties aur Constructors bhi ho sakte hain.
-   Derived Class abstract members implement karti hai, unless derived
    class bhi abstract ho.

### Code

``` csharp
public abstract class Order
{
    public int OrderId { get; set; }

    public decimal Price { get; set; }

    public void DisplayOrder()
    {
        Console.WriteLine($"Order ID: {OrderId}");
    }

    public abstract void Execute();
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Executing Equity Order");
    }
}
```

------------------------------------------------------------------------

## 5. Can we create an Object of an Abstract Class?

### Real-World Example

`Order` ek general concept hai. Actual application mein Equity Order ya
Commodity Order create karte hain. Direct generic Order create karne ka
koi complete execution behaviour defined nahi hai.

### Concept

-   Abstract Class ka direct instance create nahi kar sakte.
-   Abstract Class ka reference variable create kar sakte hain.
-   Us reference mein derived concrete class ka object assign kar sakte
    hain.
-   Isse runtime polymorphism achieve kar sakte hain.

### Code

``` csharp
public abstract class Order
{
    public abstract void Execute();
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Order Executed");
    }
}

Order order = new EquityOrder();

order.Execute();
```

**Output:**

``` text
Equity Order Executed
```

------------------------------------------------------------------------

## 6. Can an Abstract Class contain Normal Methods?

### Real-World Example

Har Trading Order ko execute karna hota hai, lekin sabhi Orders ke liye
Order Details display karne ka logic same ho sakta hai.

Toh common `DisplayDetails()` method abstract class mein implement kar
sakte hain, aur `Execute()` ko abstract rakh sakte hain.

### Concept

-   Yes, Abstract Class Normal Methods contain kar sakti hai.
-   Normal Method ki complete implementation Abstract Class mein hoti
    hai.
-   Derived Classes Normal Method ko directly inherit karke use kar
    sakti hain.
-   Zaroorat ho toh virtual method bana kar override bhi kar sakte hain.

### Code

``` csharp
public abstract class Order
{
    public int OrderId { get; set; }

    public void DisplayDetails()
    {
        Console.WriteLine($"Order ID: {OrderId}");
    }

    public abstract void Execute();
}
```

------------------------------------------------------------------------

## 7. Can an Abstract Class contain Constructors?

### Real-World Example

Har Order ke paas OrderId aur Creation Date honi chahiye. Ye common
values parent abstract class ke constructor mein initialize kar sakte
hain.

Jab EquityOrder ka object create hoga, parent Order constructor bhi
execute hoga.

### Concept

-   Yes, Abstract Class Constructors contain kar sakti hai.
-   Abstract Class ka direct object nahi ban sakta, lekin uska
    constructor derived class ke object creation ke time execute hota
    hai.
-   Derived Class constructor `base()` ke through parent constructor
    call kar sakta hai.
-   Constructor ka use common state initialize karne ke liye hota hai.

### Code

``` csharp
public abstract class Order
{
    public int OrderId { get; }

    protected Order(int orderId)
    {
        OrderId = orderId;
    }
}

public class EquityOrder : Order
{
    public EquityOrder(int orderId) : base(orderId)
    {
    }
}
```

------------------------------------------------------------------------

## 8. What is an Abstract Method?

### Real-World Example

Trading Application mein Equity Order aur Commodity Order dono execute
hote hain, lekin execution ka process different ho sakta hai.

Parent `Order` class ye require kar sakti hai ki har concrete Order
class apna `Execute()` method provide kare.

### Concept

-   Abstract Method ek aisa method hota hai jiska declaration hota hai,
    lekin uski implementation abstract class mein provide nahi hoti.
-   Abstract Method ko `abstract` keyword se declare karte hain.
-   Abstract Method ke paas method body nahi hoti.
-   Abstract Method sirf Abstract Class mein declare kar sakte hain.
-   Concrete Derived Class ko Abstract Method override karna mandatory
    hota hai.

### Code

``` csharp
public abstract class Order
{
    public abstract void Execute();
}

public class CommodityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Executing Commodity Order");
    }
}
```

------------------------------------------------------------------------

## 9. What happens if a Derived Class does not implement an Abstract Method?

### Real-World Example

Suppose `Order` abstract class mein `Execute()` abstract method hai.
`EquityOrder` concrete class hai, lekin usne `Execute()` implement nahi
kiya.

Toh EquityOrder incomplete rahegi aur compiler error aayega.

### Concept

-   Agar Derived Class Abstract Method implement nahi karti, toh Derived
    Class ko bhi `abstract` declare karna padega.
-   Agar Derived Class concrete hai, toh saare inherited abstract
    members implement karne mandatory hain.
-   Implementation missing hone par compile-time error aata hai.

### Code

``` csharp
public abstract class Order
{
    public abstract void Execute();
}

// Valid: Derived class is also abstract
public abstract class BaseOrder : Order
{
}

// Valid: Concrete class implements the method
public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Order Executed");
    }
}
```

------------------------------------------------------------------------

## 10. What is the Difference Between Abstraction and Encapsulation?

### Real-World Example

Trading Application mein User `PlaceOrder()` call karta hai.

-   User ko order placement ka simple operation dikhana Abstraction hai.
-   Order ki internal fields, jaise quantity aur price, ko validation ke
    through controlled rakhna Encapsulation hai.

### Concept

**Abstraction** - Unnecessary implementation details hide karta hai. -
Essential functionality expose karta hai. - Focus hota hai object kya
karta hai.

**Encapsulation** - Data aur related methods ko class ke andar bundle
karta hai. - Internal state ko controlled access deta hai. - Focus hota
hai data ko kaise protect aur manage karna hai.

### Key Differences

  -----------------------------------------------------------------------
  Abstraction                         Encapsulation
  ----------------------------------- -----------------------------------
  Implementation Complexity Hide      Data Aur State Ko Controlled Rakhta
  Karta Hai.                          Hai.

  Focus: What an Object Does.         Focus: How Data Is Protected.

  Interfaces Aur Abstract Classes     Access Modifiers Aur Properties
  Common Tools Hain.                  Common Tools Hain.

  User Ko Simple Contract Deta Hai.   Internal Data Par Controlled Access
                                      Deta Hai.
  -----------------------------------------------------------------------

### Important Point

Abstraction aur Encapsulation Related Concepts Hain, Lekin Same Nahi
Hain. Ek Class Dono Concepts Use Kar Sakti Hai.

------------------------------------------------------------------------

# 6. Inheritance (15 Questions)

## 1. What is Inheritance in C#?

### Real-World Example

Trading Application mein Different Account Types hain:

-   Regular Account
-   Margin Account
-   Premium Account

In Sabhi Accounts Mein Common Information Hai, Jaise AccountId,
OwnerName Aur Balance. Lekin Har Account Type Ki Kuch Additional
Functionality Bhi Ho Sakti Hai.

Common Members Ek Base Class mein define karke specific classes mein
inherit kar sakte hain.

### Concept

-   Inheritance OOP ka Concept hai jisme Ek Class Dusri Class ke Members
    Inherit Karti Hai.
-   Jis Class Se Members Inherit Hote Hain Use Base Class ya Parent
    Class Kehte Hain.
-   Jo Class Inherit Karti Hai Use Derived Class ya Child Class Kehte
    Hain.
-   Inheritance Code Reusability aur Extensibility mein Help Karta Hai.
-   C# Class Inheritance mein Derived Class Ek Direct Base Class Inherit
    Kar Sakti Hai.

### Code

``` csharp
public class Account
{
    public string OwnerName { get; set; }

    public decimal Balance { get; set; }
}

public class MarginAccount : Account
{
    public decimal MarginLimit { get; set; }
}
```

------------------------------------------------------------------------

## 2. Why do we need Inheritance?

### Real-World Example

Agar RegularAccount, MarginAccount aur PremiumAccount sabhi mein
OwnerName, AccountNumber aur Balance separately likhenge, toh same code
repeat hoga.

Inheritance se common members ek Base Class mein rakh sakte hain.

### Concept

Inheritance ki need:

1.  **Code Reusability:** Common code ko repeat karne ki zaroorat kam
    hoti hai.
2.  **Extensibility:** Derived Class Base Class ki functionality extend
    kar sakti hai.
3.  **Maintainability:** Common logic ek central place par maintain hota
    hai.
4.  **Polymorphism:** Base Class Reference se Derived Class Objects
    handle kar sakte hain.
5.  **Logical Hierarchy:** Related Types ke beech Is-A relationship
    represent kar sakte hain.

### Important Point

Inheritance tab use karo jab genuine Is-A relationship ho. Sirf code
reuse ke liye inheritance force karna sahi design nahi hota; Composition
kabhi-kabhi better choice hoti hai.

------------------------------------------------------------------------

## 3. What are the different Types of Inheritance?

### Real-World Example

Trading Application mein Account hierarchy consider karo:

-   Account se MarginAccount derive hota hai.
-   MarginAccount se PremiumMarginAccount derive hota hai.
-   Account se SavingsAccount aur CurrentAccount alag-alag derive hote
    hain.

### Concept

Common inheritance structures:

1.  **Single Inheritance:** Ek Derived Class ek Base Class inherit karti
    hai.
2.  **Multilevel Inheritance:** Ek Class se Derived Class aur usse
    further Derived Class banti hai.
3.  **Hierarchical Inheritance:** Multiple Derived Classes ek hi Base
    Class inherit karti hain.
4.  **Multiple Inheritance:** Ek Class multiple Base Classes inherit
    karti hai. C# Classes ke through support nahi karta, lekin multiple
    Interfaces implement kar sakti hain.
5.  **Hybrid Inheritance:** Multiple inheritance structures ka
    combination. C# mein interfaces ki help se supported designs ban
    sakte hain.

### Visualization

``` mermaid
flowchart TD
    A["Single: Account"] --> B["MarginAccount"]
    C["Multilevel: Account"] --> D["MarginAccount"] --> E["PremiumMarginAccount"]
    F["Hierarchical: Account"] --> G["SavingsAccount"]
    F --> H["CurrentAccount"]
```

------------------------------------------------------------------------

## 4. Does C# support Multiple Inheritance using Classes?

### Real-World Example

Suppose ek Trading Class ko `Broker` aur `Logger` dono Classes se
inherit karna hai.

C# mein ek Class directly do Base Classes inherit nahi kar sakti.

Lekin Class multiple Interfaces implement kar sakti hai.

### Concept

-   C# Multiple Inheritance Through Classes Support Nahi Karta.
-   Ek Class Sirf Ek Direct Base Class Inherit Kar Sakti Hai.
-   Ek Class Multiple Interfaces Implement Kar Sakti Hai.
-   Common functionality share karne ke liye Composition bhi use kar
    sakte hain.

### Incorrect Code

``` csharp
// Not allowed in C#
public class TradingService : Broker, Logger
{
}
```

### Correct Code Using Interfaces

``` csharp
public interface IBroker
{
    void Connect();
}

public interface ILogger
{
    void Log();
}

public class TradingService : IBroker, ILogger
{
    public void Connect()
    {
        Console.WriteLine("Broker Connected");
    }

    public void Log()
    {
        Console.WriteLine("Transaction Logged");
    }
}
```

------------------------------------------------------------------------

## 5. Why does C# not support Multiple Inheritance using Classes?

### Real-World Example

Suppose `ClassA` aur `ClassB` dono mein `Calculate()` method hai. Ab
`ClassC` dono classes inherit kare toh `ClassC` ke liye ambiguity ho
sakti hai ki inherited `Calculate()` kaunsa use karna hai.

Isse commonly Diamond Problem ke through explain kiya jata hai.

### Visualization

``` mermaid
flowchart TD
    A["Base Class"] --> B["Class A"]
    A --> C["Class B"]
    B --> D["Class C"]
    C --> D
```

### Concept

-   Multiple Class Inheritance se Same Member Names aur Conflicting
    Implementations ki Ambiguity Create Ho Sakti Hai.
-   Constructor Execution Aur Base State Management Complex Ho Sakta
    Hai.
-   C# Language Design Simplicity Aur Predictability Ke Liye Multiple
    Class Inheritance Allow Nahi Karta.
-   Interfaces Multiple Contracts Implement Karne Ka Alternative Provide
    Karte Hain.

### Important Point

Diamond Problem Ek Important Reason Hai, Lekin C# Ka Design Decision
Sirf Isi Ek Reason Tak Limited Nahi Hai.

------------------------------------------------------------------------

## 6. What is the difference between Single and Multilevel Inheritance?

### Real-World Example

**Single Inheritance:** `MarginAccount`, `Account` se inherit karta hai.

**Multilevel Inheritance:** `PremiumMarginAccount`, `MarginAccount` se
inherit karta hai, aur `MarginAccount`, `Account` se inherit karta hai.

### Concept

**Single Inheritance** - Ek Derived Class Directly Ek Base Class Inherit
Karti Hai.

**Multilevel Inheritance** - Inheritance Ki Chain Create Hoti Hai. -
Derived Class Kisi Dusri Derived Class Ki Base Class Ban Sakti Hai.

### Code

``` csharp
public class Account
{
    public void OpenAccount()
    {
        Console.WriteLine("Account Opened");
    }
}

// Single inheritance
public class MarginAccount : Account
{
    public void EnableMargin()
    {
        Console.WriteLine("Margin Enabled");
    }
}

// Multilevel inheritance
public class PremiumMarginAccount : MarginAccount
{
    public void EnablePremiumBenefits()
    {
        Console.WriteLine("Premium Benefits Enabled");
    }
}
```

------------------------------------------------------------------------

## 7. What is Hierarchical Inheritance?

### Real-World Example

Banking Application mein Ek Common `Account` Class Hai. Isse Different
Account Types Derive Hote Hain:

-   SavingsAccount
-   CurrentAccount
-   SalaryAccount

Teeno Classes Common Account Members Inherit Karti Hain, Lekin Apna
Specific Behaviour Bhi Define Kar Sakti Hain.

### Concept

-   Jab Multiple Derived Classes Ek Same Base Class Inherit Karti Hain,
    Use Hierarchical Inheritance Kehte Hain.
-   Common Functionality Parent Class Mein Define Hoti Hai.
-   Har Child Class Apni Additional Functionality Define Kar Sakti Hai.

### Code

``` csharp
public class Account
{
    public decimal Balance { get; set; }
}

public class SavingsAccount : Account
{
    public decimal InterestRate { get; set; }
}

public class CurrentAccount : Account
{
    public decimal OverdraftLimit { get; set; }
}

public class SalaryAccount : Account
{
    public bool IsSalaryCredited { get; set; }
}
```

------------------------------------------------------------------------

## 8. What is the difference between this and base keywords?

### Real-World Example

Trading Application mein `Order` Parent Class hai aur `EquityOrder`
Child Class hai.

-   `this` Current EquityOrder Object ko refer karta hai.
-   `base` Parent Order Class ke accessible members ko refer karta hai.

### Concept

**this** - Current Object ko refer karta hai. - Current Class ke Members
Access Karne Mein Use Hota Hai. - Constructor Chaining Mein `this()` Use
Hota Hai.

**base** - Immediate Base Class ke accessible Members ko refer karta
hai. - Base Class Constructor Call Karne Mein `base()` Use Hota Hai. -
Overridden Base Method Call Karne Mein Use Hota Hai.

### Code

``` csharp
public class Order
{
    public virtual void Display()
    {
        Console.WriteLine("Base Order");
    }
}

public class EquityOrder : Order
{
    private int orderId;

    public EquityOrder(int orderId)
    {
        this.orderId = orderId;
    }

    public override void Display()
    {
        base.Display();
        Console.WriteLine($"Order ID: {this.orderId}");
    }
}
```

------------------------------------------------------------------------

## 9. What is Method Overriding?

### Real-World Example

Trading Application mein Base `Order` Class ka `Execute()` method
general execution behaviour define karta hai.

EquityOrder aur CommodityOrder ki execution process different ho sakti
hai. Derived Classes Parent Method ko apne according redefine kar sakti
hain.

### Concept

-   Method Overriding mein Derived Class Base Class ke `virtual` ya
    `abstract` Method ki Apni Implementation Provide Karti Hai.
-   Base Method `virtual` ya `abstract` hona chahiye.
-   Derived Class `override` keyword use karti hai.
-   Runtime par Actual Object Type ke According Method Execute Hota Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Executing General Order");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Executing Equity Order");
    }
}
```

------------------------------------------------------------------------

## 10. What is the role of virtual, override, and new keywords?

### Real-World Example

Base `Order` Class ek common `Execute()` method provide karti hai.

-   `virtual`: Derived Class ko method override karne ki permission deta
    hai.
-   `override`: Parent ke virtual ya abstract method ki implementation
    replace karta hai.
-   `new`: Parent member ko hide karta hai; ye overriding nahi hoti.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base Execute");
    }

    public void Display()
    {
        Console.WriteLine("Base Display");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Execute");
    }

    public new void Display()
    {
        Console.WriteLine("Equity Display");
    }
}
```

### Important Point

-   `virtual` Base Class mein use hota hai.
-   `override` Derived Class mein use hota hai.
-   `new` Member Hiding ke liye use hota hai.
-   `new` use karne se Runtime Polymorphism override jaisa behaviour
    nahi deta.

------------------------------------------------------------------------

## 11. Can a Constructor be Inherited?

### Real-World Example

`Account` Class ka Constructor AccountId initialize karta hai.
`MarginAccount` Account se derive hota hai. MarginAccount ko parent
constructor automatically inherit nahi hota, lekin woh `base()` ke
through parent constructor call kar sakta hai.

### Concept

-   C# mein Constructors Inherit Nahi Hote.
-   Derived Class Apna Constructor Define Karti Hai.
-   Derived Constructor `base()` ke through Base Class Constructor Call
    Kar Sakta Hai.
-   Agar Explicit Base Constructor Call Nahi Likha, Toh Compiler
    Accessible Parameterless Base Constructor Call Karne Ki Koshish
    Karta Hai.

### Code

``` csharp
public class Account
{
    public int AccountId { get; }

    public Account(int accountId)
    {
        AccountId = accountId;
    }
}

public class MarginAccount : Account
{
    public MarginAccount(int accountId)
        : base(accountId)
    {
    }
}
```

------------------------------------------------------------------------

## 12. Can Private Members be Inherited?

### Real-World Example

Base `Account` Class mein private `balance` field hai. `MarginAccount`
derived class hai.

MarginAccount ko Base Class ke private field ko directly access karne ki
permission nahi hoti. Lekin Base Class ke public ya protected methods ke
through balance-related functionality use kar sakti hai.

### Concept

-   Private Members Derived Class Se Directly Accessible Nahi Hote.
-   Base Class Ka Private State Base Object Ka Part Rehta Hai.
-   Derived Class Public Ya Protected Members Ke Through Us State Ke
    Saath Interact Kar Sakti Hai.
-   Isliye kehna ki private members bilkul inherit nahi hote,
    oversimplification hai. Important Point Ye Hai Ki Derived Class Unhe
    Directly Access Nahi Kar Sakti.

### Code

``` csharp
public class Account
{
    private decimal balance = 10000;

    protected decimal GetBalance()
    {
        return balance;
    }
}

public class MarginAccount : Account
{
    public void DisplayBalance()
    {
        Console.WriteLine(GetBalance());

        // Not accessible directly:
        // Console.WriteLine(balance);
    }
}
```

------------------------------------------------------------------------

## 13. What is the difference between sealed Class and sealed Method?

### Real-World Example

Trading Application mein `FinalSettlement` Class ka behaviour fixed
rakhna hai. Hum nahi chahte ki koi aur class isse inherit karke
behaviour change kare.

Dusri Situation mein `Account` class inheritable honi chahiye, lekin
uska `CalculateRisk()` overridden behaviour further derived classes mein
change nahi hona chahiye.

### Concept: Sealed Class

-   `sealed` Class ko Inherit Nahi Kar Sakte.
-   Sealed Class Ka Object Create Kar Sakte Hain, Agar Uske Constructors
    Accessible Hain.
-   Iska Use Further Inheritance Prevent Karne Ke Liye Hota Hai.

### Code

``` csharp
public sealed class FinalSettlement
{
    public void Settle()
    {
        Console.WriteLine("Settlement Completed");
    }
}

// Not allowed
// public class CustomSettlement : FinalSettlement { }
```

### Concept: Sealed Method

-   Sealed Method Further Overriding Prevent Karta Hai.
-   Method Ko `sealed override` Declare Karna Hota Hai.
-   Ye Sirf Override Method Par Use Hota Hai.

### Code

``` csharp
public class Account
{
    public virtual void CalculateRisk()
    {
        Console.WriteLine("Base Risk");
    }
}

public class MarginAccount : Account
{
    public sealed override void CalculateRisk()
    {
        Console.WriteLine("Margin Risk");
    }
}
```

### Important Point

Sealed Class Inheritance Prevent Karti Hai, Jabki Sealed Override Method
Further Overriding Prevent Karta Hai.

------------------------------------------------------------------------

## 14. What is the difference between abstract and virtual Methods?

### Real-World Example

Har Trading Order ko Execute karna mandatory hai, lekin har Order ki
execution logic different hai. Isliye Base Class `Execute()` ko abstract
rakh sakti hai.

Lekin `DisplayOrderDetails()` ka common default behaviour ho sakta hai,
jise derived classes optionally change kar sakti hain. Isliye woh
virtual ho sakta hai.

### Concept: Abstract Method

-   Abstract Method Ki Base Class Mein Implementation Nahi Hoti.
-   Abstract Class Mein Declare Hota Hai.
-   Concrete Derived Class Ko Override Karna Mandatory Hota Hai.

### Concept: Virtual Method

-   Virtual Method Ki Base Class Mein Implementation Hoti Hai.
-   Derived Class Isko Override Kar Sakti Hai, Lekin Mandatory Nahi Hai.
-   Agar Override Nahi Kiya, Toh Base Implementation Use Hoti Hai.

### Code

``` csharp
public abstract class Order
{
    public abstract void Execute();

    public virtual void DisplayDetails()
    {
        Console.WriteLine("Order Details");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Order Executed");
    }
}
```

### Key Differences

  -----------------------------------------------------------------------
  Abstract                            Virtual
  ----------------------------------- -----------------------------------
  Base Implementation Nahi Hoti.      Base Implementation Hoti Hai.

  Override Required For Concrete      Override Optional Hai.
  Derived Class.                      

  Abstract Class Mein Declare Hota    Non-Abstract Ya Abstract Class Mein
  Hai.                                Declare Ho Sakta Hai.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. What is Constructor Execution Order in Inheritance?

### Real-World Example

`Account` Parent Class hai aur `MarginAccount` Child Class hai.

Jab MarginAccount ka object create hota hai, toh pehle Base Class
constructor execute hota hai, phir Derived Class constructor ka body
execute hota hai.

### Concept

-   Object Creation Ke Time Base Class Constructor Derived Class
    Constructor Body Se Pehle Execute Hota Hai.
-   Agar Multiple Inheritance Levels Hain, Toh Constructors Base Se
    Derived Order Mein Execute Hote Hain.
-   Derived Constructor `base()` ke Through Specific Base Constructor
    Select Kar Sakta Hai.
-   Object Initialization Aur Field Initializers Ka Exact Order C#
    Language Rules Ke According Hota Hai.

### Code

``` csharp
public class Account
{
    public Account()
    {
        Console.WriteLine("Account Constructor");
    }
}

public class MarginAccount : Account
{
    public MarginAccount()
    {
        Console.WriteLine("MarginAccount Constructor");
    }
}

public class PremiumAccount : MarginAccount
{
    public PremiumAccount()
    {
        Console.WriteLine("PremiumAccount Constructor");
    }
}
```

### Output

``` text
Account Constructor
MarginAccount Constructor
PremiumAccount Constructor
```

### Important Point

Constructor execution order inheritance chain mein Base Class se Derived
Class ki taraf hota hai.

------------------------------------------------------------------------

# 7. Polymorphism (15 Questions)

## 1. What is Polymorphism in C#?

### Real-World Example

Trading Application mein Different Order Types hain:

-   Equity Order
-   Commodity Order
-   F&O Order

Teeno ke paas `Execute()` operation hai, lekin execution ka behaviour
different hai.

Same method call different objects ke liye different behaviour perform
kar sakti hai. Isi ko Polymorphism kehte hain.

### Concept

-   Polymorphism ka meaning hai One Interface, Many Forms.
-   Same Method Name ya Common Contract Different Situations Mein
    Different Behaviour Provide Kar Sakta Hai.
-   C# Mein Polymorphism Mainly Overloading Aur Overriding Ke Through
    Achieve Hota Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Executing Order");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Executing Equity Order");
    }
}

public class CommodityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Executing Commodity Order");
    }
}
```

------------------------------------------------------------------------

## 2. What are the different Types of Polymorphism?

### Real-World Example

Trading Application mein `CalculateMargin()` method different input
parameters ke basis par overload ho sakta hai. Aur different Order
Objects ke liye overridden `Execute()` method different behaviour de
sakta hai.

### Concept

Polymorphism ke Two Common Types:

1.  **Compile-Time Polymorphism:** Method Overloading ke through achieve
    hota hai. Compiler Compile Time Par Appropriate Method Select Karta
    Hai.
2.  **Runtime Polymorphism:** Method Overriding ke through achieve hota
    hai. Runtime Par Actual Object Type Ke According Method Select Hota
    Hai.

### Important Point

Operator Overloading bhi C# mein Compile-Time Polymorphism ka ek form
hai.

------------------------------------------------------------------------

## 3. What is Compile-Time Polymorphism?

### Real-World Example

Trading Application mein Margin Calculate karne ke liye kabhi Order
Value pass karte hain, kabhi Order Value aur Margin Rate dono pass karte
hain.

Same `CalculateMargin()` method ke different parameter lists ho sakte
hain.

### Concept

-   Compile-Time Polymorphism Mein Method Selection Compile Time Par
    Hota Hai.
-   Method Overloading Iska Common Example Hai.
-   Same Method Name Ke Multiple Methods Different Parameter Lists Ke
    Saath Define Kar Sakte Hain.

### Code

``` csharp
public class MarginCalculator
{
    public decimal CalculateMargin(decimal orderValue)
    {
        return orderValue * 0.20m;
    }

    public decimal CalculateMargin(decimal orderValue, decimal rate)
    {
        return orderValue * rate;
    }
}
```

------------------------------------------------------------------------

## 4. What is Runtime Polymorphism?

### Real-World Example

Trading Application mein `Order` Base Class Reference ke andar
EquityOrder ya CommodityOrder ka object store ho sakta hai.

Jab `Execute()` call hota hai, toh actual object ke according method
execute hota hai.

### Concept

-   Runtime Polymorphism Method Overriding Ke Through Achieve Hota Hai.
-   Base Method `virtual` Ya `abstract` Hona Chahiye.
-   Derived Class `override` Use Karti Hai.
-   Runtime Par Actual Object Type Ke According Implementation Select
    Hoti Hai.

### Code

``` csharp
Order order = new EquityOrder();

order.Execute();
```

------------------------------------------------------------------------

## 5. What is Method Overloading?

### Real-World Example

Trading Application mein Order place karne ke different ways ho sakte
hain:

-   Sirf Symbol aur Quantity se.
-   Symbol, Quantity aur Price se.
-   Symbol, Quantity, Price aur OrderType se.

Same `PlaceOrder()` method name different parameter lists ke saath use
kar sakte hain.

### Concept

-   Method Overloading Mein Same Class Mein Same Name Ke Multiple
    Methods Hote Hain.
-   Unke Parameter Lists Different Hone Chahiye.
-   Parameters Ki Number, Types Ya Order Different Ho Sakta Hai.
-   Return Type Alone Change Karna Overloading Ke Liye Sufficient Nahi
    Hai.

### Code

``` csharp
public class OrderService
{
    public void PlaceOrder(string symbol)
    {
        Console.WriteLine("Market Order");
    }

    public void PlaceOrder(string symbol, int quantity)
    {
        Console.WriteLine("Order With Quantity");
    }

    public void PlaceOrder(string symbol, int quantity, decimal price)
    {
        Console.WriteLine("Limit Order");
    }
}
```

------------------------------------------------------------------------

## 6. What are the Rules of Method Overloading?

### Real-World Example

Ek Trading Service mein `CalculateMargin()` ko different input
combinations ke saath call karna hai. Compiler parameters dekhkar
appropriate method select karega.

### Concept

Method Overloading Rules:

1.  Method Name Same Hona Chahiye.
2.  Parameter Count Different Ho Sakta Hai.
3.  Parameter Types Different Ho Sakte Hain.
4.  Parameter Order Different Ho Sakta Hai, Agar Types Ka Sequence
    Different Ho.
5.  Sirf Return Type Change Karne Se Overloading Nahi Hoti.
6.  Sirf `ref` Aur `out` Ka Difference Use Karke Overload Nahi Bana
    Sakte.
7.  `ref`, `in` Aur `out` Ke Combination Ke Specific Language Rules
    Hain; Inhe Arbitrary Different Overloads Samajhna Sahi Nahi.

### Code

``` csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```

------------------------------------------------------------------------

## 7. Can We Overload Methods by Changing Only the Return Type?

### Real-World Example

Suppose Trading Application mein do methods hain:

-   `CalculateMargin()` returning `decimal`
-   `CalculateMargin()` returning `double`

Agar Dono Methods Ke Parameters Same Hain, Toh Compiler Sirf Return Type
Dekhkar Decide Nahi Kar Sakta Ki Kaunsa Method Call Karna Hai.

### Concept

-   No, C# Mein Sirf Return Type Change Karke Method Overload Nahi Kar
    Sakte.
-   Overloaded Methods Ki Parameter Lists Different Honi Chahiye.
-   Return Type Method Signature Overloading Ko Distinguish Karne Ke
    Liye Sufficient Nahi Hai.

### Incorrect Code

``` csharp
// Not allowed
public int Calculate()
{
    return 10;
}

// Same parameters; only return type differs
// public double Calculate()
// {
//     return 10.5;
// }
```

------------------------------------------------------------------------

## 8. Can We Overload Static Methods?

### Real-World Example

Trading Application mein Static `CalculateFee()` method kabhi fixed
transaction amount ke liye aur kabhi amount plus fee percentage ke liye
call karna hai.

### Concept

-   Yes, Static Methods Overload Kar Sakte Hain.
-   Same Class Mein Same Static Method Name Ke Multiple Versions
    Different Parameters Ke Saath Define Kar Sakte Hain.
-   Overloading Static Aur Instance Methods Ke Beech Bhi Possible Hai,
    Provided Signatures Valid Aur Distinguishable Hon.

### Code

``` csharp
public class FeeCalculator
{
    public static decimal CalculateFee(decimal amount)
    {
        return amount * 0.01m;
    }

    public static decimal CalculateFee(decimal amount, decimal rate)
    {
        return amount * rate;
    }
}
```

------------------------------------------------------------------------

## 9. What is Method Overriding?

### Real-World Example

Base Order Class mein `Execute()` method hai. EquityOrder aur
CommodityOrder ko apni execution logic provide karni hai.

### Concept

-   Method Overriding Mein Derived Class Base Class Ke Virtual Ya
    Abstract Method Ki Implementation Provide Karti Hai.
-   Base Method `virtual`, `abstract` Ya Already Overridden Virtual
    Method Hona Chahiye.
-   Derived Class `override` Keyword Use Karti Hai.
-   Runtime Par Actual Object Type Ke According Method Execute Hota Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base Order Execution");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Execution");
    }
}
```

------------------------------------------------------------------------

## 10. What are the Rules of Method Overriding?

### Real-World Example

Agar Base `Order` Class ka `Execute()` method virtual hai, toh
EquityOrder usko override kar sakta hai. Lekin normal non-virtual method
ko override nahi kar sakte.

### Concept

1.  Base Method `virtual`, `abstract` Ya Overridable Method Hona
    Chahiye.
2.  Derived Method `override` Keyword Use Karega.
3.  Overridden Method Ka Name Same Hona Chahiye.
4.  Parameter List Compatible Aur Same Signature Wali Honi Chahiye.
5.  Return Type C# Ke Overriding Rules Follow Karega; Covariant Return
    Types Bhi Supported Hain.
6.  Static Methods Override Nahi Hote.
7.  Private Methods Directly Override Nahi Kiye Ja Sakte.
8.  Sealed Override Further Override Nahi Ho Sakta.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity");
    }
}
```

------------------------------------------------------------------------

## 11. What is the difference between Method Overloading and Method Overriding?

### Real-World Example

**Overloading:** Margin Calculator mein same `CalculateMargin()` method
different input parameters ke saath use hota hai.

**Overriding:** Different Order Classes same `Execute()` method ka apna
behaviour provide karti hain.

### Key Differences

  -----------------------------------------------------------------------
  Overloading                         Overriding
  ----------------------------------- -----------------------------------
  Same Class Mein Multiple Method     Base Aur Derived Class Ke Beech
  Versions Ho Sakte Hain.             Hota Hai.

  Parameter List Different Hoti Hai.  Method Signature Compatible Same
                                      Hoti Hai.

  Compile-Time Polymorphism.          Runtime Polymorphism.

  `virtual` Required Nahi.            Base Method Overridable Hona
                                      Chahiye.

  `override` Required Nahi.           `override` Keyword Use Hota Hai.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. What is the difference between Method Hiding and Method Overriding?

### Real-World Example

Base Order Class mein `Display()` method hai.

EquityOrder Class bhi same name ka method define karti hai.

-   Agar `override` use hota hai, toh runtime object type ke according
    method call hota hai.
-   Agar `new` use hota hai, toh base member hide hota hai aur method
    selection reference type ke according hoti hai.

### Concept

**Method Overriding** - Base Method `virtual` ya `abstract` hota hai. -
Derived Class `override` use karti hai. - Runtime Polymorphism achieve
hota hai.

**Method Hiding** - Derived Class `new` keyword use karke Base Member
Hide karti hai. - Ye Override Nahi Hota. - Method Selection Reference
Type Par Depend Karti Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base Execute");
    }

    public void Display()
    {
        Console.WriteLine("Base Display");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Execute");
    }

    public new void Display()
    {
        Console.WriteLine("Equity Display");
    }
}
```

### Usage

``` csharp
Order order = new EquityOrder();

order.Execute(); // Equity Execute
order.Display(); // Base Display
```

------------------------------------------------------------------------

## 13. What is the difference between Early Binding and Late Binding?

### Real-World Example

Trading Application mein `CalculateMargin()` overloaded method hai.
Compiler arguments dekhkar compile time par method select kar sakta hai
--- Early Binding.

Lekin `Order` reference ke andar EquityOrder ka object ho aur
`Execute()` virtual ho, toh runtime par actual object ke according
method select hota hai --- Late Binding.

### Concept

**Early Binding** - Method Selection Compile Time Par Resolve Hoti
Hai. - Method Overloading Iska Example Hai. - Generally Static Binding
Bhi Kaha Jata Hai.

**Late Binding** - Method Implementation Runtime Par Resolve Hoti Hai. -
Virtual Method Overriding Iska Example Hai. - Actual Object Type
Important Hota Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base Order");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Order");
    }
}

Order order = new EquityOrder();

order.Execute();
```

------------------------------------------------------------------------

## 14. What is Dynamic Method Dispatch?

### Real-World Example

Trading Application mein OrderProcessor ko nahi pata ki user Equity
Order place karega ya Commodity Order.

Processor Base `Order` reference receive karta hai. Runtime par actual
object ke according correct `Execute()` method call hota hai.

### Concept

-   Dynamic Method Dispatch Runtime Polymorphism Ka Mechanism Hai.
-   Base Class Reference Derived Class Object Ko Refer Karta Hai.
-   Virtual Method Call Runtime Par Actual Object Type Ke According
    Resolve Hota Hai.
-   Isse Caller Different Derived Objects Ko Common Base Type Ke Through
    Handle Kar Sakta Hai.

### Code

``` csharp
public class Order
{
    public virtual void Execute()
    {
        Console.WriteLine("Base Order");
    }
}

public class EquityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Equity Order Executed");
    }
}

public class CommodityOrder : Order
{
    public override void Execute()
    {
        Console.WriteLine("Commodity Order Executed");
    }
}

Order order;

order = new EquityOrder();
order.Execute();

order = new CommodityOrder();
order.Execute();
```

### Output

``` text
Equity Order Executed
Commodity Order Executed
```

------------------------------------------------------------------------

## 15. Can Static Methods be Overridden?

### Real-World Example

Base `TradingService` Class mein Static `ShowPlatform()` method hai.
Derived Service Class same name ka Static Method declare kar sakti hai,
lekin woh actual overriding nahi hogi.

### Concept

-   No, Static Methods Override Nahi Hote.
-   Static Methods Class Se Associated Hote Hain, Particular Object Se
    Nahi.
-   Derived Class Same Name Ka Static Method Declare Karke Base Static
    Method Hide Kar Sakti Hai.
-   Method Hiding Ke Liye `new` Keyword Use Kar Sakte Hain.

### Code

``` csharp
public class TradingService
{
    public static void ShowPlatform()
    {
        Console.WriteLine("Base Platform");
    }
}

public class EquityTradingService : TradingService
{
    public new static void ShowPlatform()
    {
        Console.WriteLine("Equity Platform");
    }
}
```

### Usage

``` csharp
TradingService.ShowPlatform();

EquityTradingService.ShowPlatform();
```

### Important Point

Static Method Hiding Aur Instance Method Overriding Different Concepts
Hain. Static Methods Runtime Polymorphism Through Overriding Support
Nahi Karte.

------------------------------------------------------------------------

# 8. Constructors (13 Questions)

## 1. What is a Constructor in C#?

### Real-World Example

Trading Application mein jab New User Account Create hota hai, toh User
ka Name, Age aur Initial Capital Set Karna Hota Hai.

Object Create Hote Hi Constructor Automatically Execute Hota Hai Aur
Object Initialize Karta Hai.

### Concept

-   Constructor Ek Special Member Hota Hai Jo Object Initialize Karne Ke
    Liye Use Hota Hai.
-   Constructor Ka Name Class Ke Name Ke Same Hota Hai.
-   Constructor Ka Koi Return Type Nahi Hota, `void` Bhi Nahi.
-   Object Create Hote Time Constructor Automatically Call Hota Hai.
-   Constructor Overload Ho Sakta Hai.

### Code

``` csharp
public class User
{
    public string Name;
    public int Age;

    public User()
    {
        Name = "Unknown";
        Age = 18;
    }
}
```

------------------------------------------------------------------------

## 2. What is the purpose of a Constructor?

### Real-World Example

Jab Trading Account Create Hota Hai, Toh Account Ko Valid Initial State
Mein Hona Chahiye. Constructor Account Number, Owner Name Aur Opening
Balance Initialize Kar Sakta Hai.

### Concept

Constructor ke main purposes:

1.  Object Initialize Karna.
2.  Initial Values Assign Karna.
3.  Required Dependencies Provide Karna.
4.  Object Ki Initial State Validate Karna.
5.  Object Ko Valid State Mein Create Karna.

### Code

``` csharp
public class TradingAccount
{
    public int AccountId { get; }
    public string OwnerName { get; }
    public decimal Balance { get; }

    public TradingAccount(int accountId, string ownerName, decimal balance)
    {
        if (balance < 0)
            throw new ArgumentException("Invalid balance.");

        AccountId = accountId;
        OwnerName = ownerName;
        Balance = balance;
    }
}
```

------------------------------------------------------------------------

## 3. What are the different Types of Constructors in C#?

### Real-World Example

Trading Application mein User Object Different Ways Se Create Ho Sakta
Hai:

-   Default Initial Values Ke Saath.
-   User Details Pass Karke.
-   Existing User Se Copy Karke.
-   Class-Level Static Initialization Ke Through.

### Concept

Common Constructor Categories:

1.  **Default Constructor:** No Parameters Wala Constructor.
2.  **Parameterized Constructor:** Parameters Accept Karta Hai.
3.  **Copy Constructor:** Existing Object Se Values Copy Karta Hai; C#
    Isko User-Defined Pattern Ke Roop Mein Support Karta Hai.
4.  **Static Constructor:** Static State Initialize Karta Hai.
5.  **Private Constructor:** Object Creation Ko Class Ke Bahar Se
    Restrict Karne Ke Liye Use Ho Sakta Hai.

### Important Point

Default, Parameterized Aur Copy Constructors Instance Constructors Ke
Forms Hain. Static Constructor Alag Rules Follow Karta Hai.

------------------------------------------------------------------------

## 4. What is a Default Constructor?

### Real-World Example

Suppose Trading Application mein User Object Create karna hai aur abhi
User Details Available Nahi Hain. Default Constructor Initial Values
Assign Kar Sakta Hai.

### Concept

-   Default Constructor Ek Parameterless Constructor Hota Hai.
-   Agar Class Mein Koi Instance Constructor Declare Nahi Kiya, Toh
    Compiler Automatically Public Parameterless Constructor Generate
    Karta Hai, Class Ki Accessibility Ke According.
-   Agar Hum Khud Koi Constructor Declare Kar Dete Hain, Toh Compiler
    Automatically Default Constructor Provide Nahi Karta.
-   Default Constructor Object Ki Initial State Set Kar Sakta Hai.

### Code

``` csharp
public class User
{
    public string Name { get; set; }

    public User()
    {
        Name = "Unknown";
    }
}
```

### Important Point

Compiler-Generated Default Constructor Aur Programmer-Defined
Parameterless Constructor Dono Alag Situations Hain.

------------------------------------------------------------------------

## 5. What is a Parameterized Constructor?

### Real-World Example

Trading Application mein New User Create Karte Time Name, Age Aur
Capital Provide Karni Hai.

Parameterized Constructor Ye Values Accept Karke Object Initialize
Karega.

### Concept

-   Parameterized Constructor Parameters Accept Karta Hai.
-   Iska Use Object Create Hote Time Initial Values Assign Karne Ke Liye
    Hota Hai.
-   Isse Object Ko Required Data Ke Saath Initialize Kar Sakte Hain.

### Code

``` csharp
public class User
{
    public string Name { get; set; }
    public int Age { get; set; }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

### Usage

``` csharp
User user = new User("Amit", 25);
```

------------------------------------------------------------------------

## 6. What is a Copy Constructor?

### Real-World Example

Trading Application mein Existing User Ke Account Configuration Se Ek
New Account Create Karna Hai.

Copy Constructor Existing User Object Ko Receive Karke Uski Values New
Object Mein Copy Kar Sakta Hai.

### Concept

-   Copy Constructor Ek User-Defined Constructor Pattern Hai Jo Same
    Class Ka Object Parameter Ke Roop Mein Accept Karta Hai.
-   Iska Use Existing Object Ki State Se New Object Initialize Karne Ke
    Liye Hota Hai.
-   C# Automatically Copy Constructor Provide Nahi Karta.
-   Shallow Copy Ya Deep Copy Ka Decision Class Ki Requirements Par
    Depend Karta Hai.

### Code

``` csharp
public class User
{
    public string Name { get; set; }
    public int Age { get; set; }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }

    public User(User existingUser)
    {
        Name = existingUser.Name;
        Age = existingUser.Age;
    }
}
```

### Usage

``` csharp
User user1 = new User("Amit", 25);

User user2 = new User(user1);
```

### Important Point

Agar Class Ke Andar Reference-Type Members Hain, Toh Simple Assignment
Reference Share Kar Sakta Hai. Deep Copy Ke Liye Nested Objects Ko Bhi
Separately Copy Karna Pad Sakta Hai.

------------------------------------------------------------------------

## 7. What is a Static Constructor?

### Real-World Example

Trading Application mein `TradingConfiguration` Class Ke Static Members
Hain, Jaise Platform Name Aur Default Trading Mode.

Static Constructor In Class-Level Values Ko Initialize Kar Sakta Hai.

### Concept

-   Static Constructor Class Ke Static Members Initialize Karne Ke Liye
    Use Hota Hai.
-   Iska Name Class Ke Name Ke Same Hota Hai Aur Iske Aage `static`
    Keyword Hota Hai.
-   Static Constructor Parameters Accept Nahi Karta.
-   Iske Access Modifiers Specify Nahi Kar Sakte.
-   Ye Automatically Runtime Ke Through Execute Hota Hai.
-   Normally Ek Type Ke Liye Ek Hi Static Constructor Declare Kar Sakte
    Hain.
-   Ye Explicitly Direct Call Nahi Kiya Ja Sakta.

### Code

``` csharp
public class TradingConfiguration
{
    public static string PlatformName;

    static TradingConfiguration()
    {
        PlatformName = "Algo Trading";
        Console.WriteLine("Static Constructor Executed");
    }
}
```

### Important Point

Static Constructor Type Initialization Ke Time Execute Hota Hai,
Generally First Static Member Access Ya First Instance Creation Se
Pehle.

------------------------------------------------------------------------

## 8. What is a Private Constructor?

### Real-World Example

Suppose Trading Application mein `ConfigurationManager` Class Hai Jisme
Sirf Static Configuration Methods Hain. Tum Nahi Chahte Ki External Code
Is Class Ka Object Create Kare.

Private Constructor Object Creation Ko Restrict Kar Sakta Hai.

### Concept

-   Private Constructor Ko Sirf Containing Class Ke Andar Access Kar
    Sakte Hain.
-   External Classes Directly Is Constructor Ko Call Karke Object Create
    Nahi Kar Sakti.
-   Private Constructor Ka Use Static Utility Classes, Singleton
    Patterns Aur Controlled Object Creation Mein Ho Sakta Hai.
-   Agar Class Mein Sirf Private Constructors Hain, Toh External Code
    Uska Object Directly Create Nahi Kar Sakta.

### Code

``` csharp
public class ConfigurationManager
{
    private ConfigurationManager()
    {
    }

    public static void LoadConfiguration()
    {
        Console.WriteLine("Configuration Loaded");
    }
}
```

### Important Point

Private Constructor Automatically Singleton Pattern Implement Nahi
Karta. Singleton Ke Liye Instance Management Ka Additional Logic
Required Hota Hai.

------------------------------------------------------------------------

## 9. What is Constructor Overloading?

### Real-World Example

Trading Application mein User Account Different Ways Se Create Ho Sakta
Hai:

-   Sirf Name Ke Saath.
-   Name Aur Age Ke Saath.
-   Name, Age Aur Capital Ke Saath.

Same Class Mein Different Parameter Lists Wale Constructors Define Kar
Sakte Hain.

### Concept

-   Constructor Overloading Mein Same Class Ke Multiple Constructors
    Hote Hain.
-   Har Constructor Ki Parameter List Different Honi Chahiye.
-   Constructor Overloading Compile-Time Polymorphism Ka Example Hai.
-   Object Create Karte Time Arguments Ke According Appropriate
    Constructor Select Hota Hai.

### Code

``` csharp
public class User
{
    public string Name { get; set; }
    public int Age { get; set; }

    public User()
    {
        Name = "Unknown";
        Age = 18;
    }

    public User(string name)
    {
        Name = name;
        Age = 18;
    }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

------------------------------------------------------------------------

## 10. Can a Constructor be Inherited?

### Real-World Example

`Account` Parent Class Ka Constructor AccountId Initialize Karta Hai.
`MarginAccount` Child Class Hai.

MarginAccount Parent Constructor Inherit Nahi Karta, Lekin `base()` Use
Karke Parent Constructor Call Kar Sakta Hai.

### Concept

-   No, Constructors Inherit Nahi Hote.
-   Derived Class Apne Constructors Define Karti Hai.
-   Derived Constructor Base Class Constructor Ko `base()` Ke Through
    Call Kar Sakta Hai.
-   Parent Constructor Accessible Hona Chahiye.

### Code

``` csharp
public class Account
{
    public int AccountId { get; }

    public Account(int accountId)
    {
        AccountId = accountId;
    }
}

public class MarginAccount : Account
{
    public MarginAccount(int accountId) : base(accountId)
    {
    }
}
```

------------------------------------------------------------------------

## 11. Can a Constructor be Overridden?

### Real-World Example

Suppose `Account` Class Ka Constructor Account Initialize Karta Hai Aur
`MarginAccount` Apna Constructor Define Karta Hai.

Child Constructor Parent Constructor Ko Call Kar Sakta Hai, Lekin Parent
Constructor Ko Override Nahi Kar Sakta.

### Concept

-   No, Constructors Override Nahi Hote.
-   Constructor Virtual Member Nahi Hota.
-   Method Overriding Ke Liye Base Member Virtual Ya Abstract Hona
    Chahiye.
-   Constructors Ka Purpose Object Initialization Hai, Runtime
    Polymorphism Nahi.

### Important Point

Derived Class Constructor Overload Kar Sakti Hai Aur Base Constructor
Call Kar Sakti Hai, Lekin Constructor Override Nahi Kar Sakti.

------------------------------------------------------------------------

## 12. What is Constructor Chaining?

### Real-World Example

User Class Mein Multiple Constructors Hain. Ek Constructor Sirf Name
Accept Karta Hai, Dusra Name Aur Age Accept Karta Hai.

Duplicate Initialization Logic Avoid Karne Ke Liye Ek Constructor Dusre
Constructor Ko Call Kar Sakta Hai.

### Concept

-   Constructor Chaining Ka Matlab Ek Constructor Se Dusre Constructor
    Ko Call Karna.
-   Same Class Ke Constructor Ko Call Karne Ke Liye `this()` Use Hota
    Hai.
-   Base Class Constructor Ko Call Karne Ke Liye `base()` Use Hota Hai.
-   Isse Duplicate Initialization Code Reduce Hota Hai.

### Code

``` csharp
public class User
{
    public string Name { get; }
    public int Age { get; }

    public User() : this("Unknown", 18)
    {
    }

    public User(string name) : this(name, 18)
    {
    }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

------------------------------------------------------------------------

## 13. What is the difference between this() and base() in Constructor Chaining?

### Real-World Example

Trading Application mein `MarginAccount` Class, `Account` Class Se
Derive Hoti Hai.

-   `this()` Current Class Ke Dusre Constructor Ko Call Karne Ke Liye
    Use Hota Hai.
-   `base()` Parent Class Ke Constructor Ko Call Karne Ke Liye Use Hota
    Hai.

### Concept: this()

-   Same Class Ke Another Constructor Ko Call Karta Hai.
-   Constructor Overloading Ke Saath Code Reuse Mein Help Karta Hai.
-   Constructor Initializer Mein Use Hota Hai.

### Concept: base()

-   Immediate Parent Class Ke Constructor Ko Call Karta Hai.
-   Parent Class Ki Initial State Initialize Karne Mein Help Karta Hai.
-   Constructor Initializer Mein Use Hota Hai.

### Code Using this()

``` csharp
public class User
{
    public string Name { get; }
    public int Age { get; }

    public User() : this("Unknown", 18)
    {
    }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

### Code Using base()

``` csharp
public class Account
{
    public int AccountId { get; }

    public Account(int accountId)
    {
        AccountId = accountId;
    }
}

public class MarginAccount : Account
{
    public decimal MarginLimit { get; }

    public MarginAccount(int accountId, decimal marginLimit)
        : base(accountId)
    {
        MarginLimit = marginLimit;
    }
}
```

### Key Differences

  -----------------------------------------------------------------------
  this()                              base()
  ----------------------------------- -----------------------------------
  Same Class Ka Constructor Call      Parent Class Ka Constructor Call
  Karta Hai.                          Karta Hai.

  Constructor Chaining Within Same    Constructor Chaining Across
  Class.                              Inheritance.

  Duplicate Initialization Logic      Parent State Initialize Karne Mein
  Reuse Karne Mein Help Karta Hai.    Help Karta Hai.
  -----------------------------------------------------------------------

### Important Point

Ek Constructor Initializer Mein `this()` Ya `base()` Mein Se Ek Use Hota
Hai. Dono Ko Ek Hi Constructor Declaration Mein Saath Use Nahi Kar
Sakte.

------------------------------------------------------------------------

# Final Revision Checklist

## Encapsulation

-   [ ] Encapsulation Definition
-   [ ] Need for Encapsulation
-   [ ] Access Modifiers and Encapsulation
-   [ ] All C# Access Modifiers
-   [ ] private vs protected vs public
-   [ ] private protected vs protected internal
-   [ ] Properties for Encapsulation
-   [ ] get vs set vs init
-   [ ] Read-Only vs Private Setter
-   [ ] Validation and Data Security

## Abstraction

-   [ ] Abstraction Definition
-   [ ] Need for Abstraction
-   [ ] Ways to Achieve Abstraction
-   [ ] Abstract Class
-   [ ] Abstract Class Object
-   [ ] Normal Methods in Abstract Class
-   [ ] Constructors in Abstract Class
-   [ ] Abstract Method
-   [ ] Missing Abstract Method Implementation
-   [ ] Abstraction vs Encapsulation

## Inheritance

-   [ ] Inheritance Definition
-   [ ] Need for Inheritance
-   [ ] Types of Inheritance
-   [ ] Multiple Class Inheritance
-   [ ] Why Multiple Class Inheritance Is Not Supported
-   [ ] Single vs Multilevel Inheritance
-   [ ] Hierarchical Inheritance
-   [ ] this vs base
-   [ ] Method Overriding
-   [ ] virtual, override and new
-   [ ] Constructor Inheritance
-   [ ] Private Members in Inheritance
-   [ ] Sealed Class vs Sealed Method
-   [ ] Abstract vs Virtual Methods
-   [ ] Constructor Execution Order

## Polymorphism

-   [ ] Polymorphism Definition
-   [ ] Types of Polymorphism
-   [ ] Compile-Time Polymorphism
-   [ ] Runtime Polymorphism
-   [ ] Method Overloading
-   [ ] Overloading Rules
-   [ ] Return Type and Overloading
-   [ ] Static Method Overloading
-   [ ] Method Overriding
-   [ ] Overriding Rules
-   [ ] Overloading vs Overriding
-   [ ] Hiding vs Overriding
-   [ ] Early Binding vs Late Binding
-   [ ] Dynamic Method Dispatch
-   [ ] Static Method Overriding

## Constructors

-   [ ] Constructor Definition
-   [ ] Purpose of Constructor
-   [ ] Types of Constructors
-   [ ] Default Constructor
-   [ ] Parameterized Constructor
-   [ ] Copy Constructor
-   [ ] Static Constructor
-   [ ] Private Constructor
-   [ ] Constructor Overloading
-   [ ] Constructor Inheritance
-   [ ] Constructor Overriding
-   [ ] Constructor Chaining
-   [ ] this() vs base()
