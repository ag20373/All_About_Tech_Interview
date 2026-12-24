# 1. Classes and Objects

## Understanding the Problem

- Socho tum ek **Parking Lot Management System** bana rahe ho.
- Parking Lot mein 100s of Parking Spots hain.
- Har Parking Spot ko ek Unique ID se represent kiya jata hai.
- Har Parking Spot ki kuch information hoti hai:

  - **ID:** Unique identification of Parking Spot.
  - **Type:** COMPACT, LARGE, etc.
  - **Occupancy Status:** Spot occupied hai ya available.
  - **Vehicle:** Currently kaunsa vehicle parked hai.

- Jab bhi koi Vehicle Parking Lot mein enter hota hai, toh usko ek Available Parking Spot assign kiya jata hai.
- Jab Vehicle parking se leave karta hai, toh us Parking Spot ko Available mark kar diya jata hai.

**Parking Lot Visualization:**

![Parking Lot Management System](https://images.unsplash.com/photo-1590674899484-d5640e854abe?w=1200)

## How Can We Represent This Problem in Code?

Now, hum is Parking Management System ko code mein kaise represent karenge?

### Approach 1: Using Separate Arrays

One approach is to maintain separate Arrays or Collections for Spot IDs, Types and Occupancy Status.

```csharp
string[] spotIds =
{
    "A-01",
    "A-02",
    "A-03",
    "A-04"
};

string[] spotTypes =
{
    "COMPACT",
    "COMPACT",
    "LARGE",
    "COMPACT"
};

bool[] occupied =
{
    false,
    true,
    false,
    true
};

// To park a car in A-03,
// first find which index belongs to A-03.

int index = -1;

for (int i = 0; i < spotIds.Length; i++)
{
    if (spotIds[i] == "A-03")
    {
        index = i;
        break;
    }
}

// Then update the matching slot in the right array.

if (index != -1 && !occupied[index])
{
    occupied[index] = true;
}
```

### Problems With This Approach

- **Multiple Arrays:** Har Parking Spot ki information different arrays mein maintain karni padti hai.
- **Data Consistency:** Hume ensure karna padta hai ki same index par correct Parking Spot ki information ho.
- **Complex Management:** Jab bhi koi Vehicle park ya leave karega, hume correct Spot find karke corresponding array update karni hogi.
- **Scalability:** Jaise-jaise Parking Spots increase honge, information manage karna aur difficult hota jayega.
- **Code Maintainability:** Agar future mein Parking Spot ke andar additional information add karni ho, toh multiple arrays ko modify karna padega.

**Problem:** Hum ek hi Parking Spot ki related information ko alag-alag places par maintain kar rahe hain.

Is problem ko solve karne ke liye hum OOP ka ek important concept use karte hain: **Classes and Objects.**

---

## What is a Class?

**A Class is a Blueprint or Template of a Real-World Object.**

Class define karti hai ki ek Object:

1. Kya Information Hold karega?
2. Kya Behaviours ya Operations perform kar sakta hai?

### Example: Parking Lot System

Consider karo humare paas ek Class hai called `ParkingSpot`.

```text
             ParkingSpot
        -----------------------
        Attributes / Properties

        id       : string
        type     : SpotType
        vehicle  : Vehicle

        -----------------------
        Methods / Behaviours

        isAvailable() : boolean
        park(vehicle) : boolean
        vacate()      : void
```

### 1. Attributes / State

- Class ke andar jo information ya data maintain kiya jata hai, usko Attributes ya State kaha jata hai.
- Example:

  - `id` : Parking Spot ki unique identity.
  - `type` : Parking Spot ka type.
  - `vehicle` : Currently parked Vehicle.

### 2. Methods / Behaviours

- Methods define karte hain ki Object kya operations perform kar sakta hai.
- Example:

  - `isAvailable()` : Check karega ki Parking Spot available hai ya nahi.
  - `park(vehicle)` : Parking Spot mein Vehicle park karega.
  - `vacate()` : Parked Vehicle ko remove karke Spot available karega.

### So, A Class Brings Two Things Together

1. **State:** Object ke paas kya information hai.
2. **Behaviour:** Object kya operations perform kar sakta hai.

**Important:** Class sirf Blueprint define karti hai. Actual data aur independent state Objects ke paas hoti hai.

---

## What is an Object?

**An Object is an Instance of a Class.**

- Jab hum kisi Class ka Instance create karte hain, toh usko Object kaha jata hai.
- Har Object ki apni Identity aur State hoti hai.
- Same Class se hum multiple Objects create kar sakte hain.

### Example: ParkingSpot Class and Its Objects

Consider karo humare paas ek Class hai:

`ParkingSpot`

Ab is Class se hum do Objects create karte hain:

**Object 1: spotA**

```text
spotA
-----------------------
id       : A-01
type     : COMPACT
vehicle  : Car
-----------------------
```

**Object 2: spotB**

```text
spotB
-----------------------
id       : A-02
type     : LARGE
vehicle  : null
-----------------------
```

### Class and Objects Relationship

```text
                 CLASS
              ParkingSpot
          ---------------------
          id       : string
          type     : SpotType
          vehicle  : Vehicle
          ---------------------
          isAvailable()
          park(vehicle)
          vacate()
                   |
          Creates Instances
                   |
           ________________
          |                |
          v                v

       OBJECT A          OBJECT B
       spotA             spotB
    ------------       ------------
    id: A-01           id: A-02
    type: COMPACT      type: LARGE
    vehicle: Car       vehicle: null
    ------------       ------------
    Occupied           Available
```

**Explanation:**

- `ParkingSpot` ek Class hai jo define karti hai ki har Parking Spot ke paas kya information aur behaviours honge.
- `spotA` aur `spotB` usi Class ke Objects hain.
- Dono Objects same Class se belong karte hain.
- Isliye dono same Methods aur Properties support karte hain.
- Lekin dono apni independent State maintain karte hain.

### Important: Objects Maintain Their Own State

Consider karo:

- `spotA` mein ek Car parked hai.
- `spotB` abhi Available hai.

Ab agar hum `spotA` mein Vehicle park karte hain ya usko vacate karte hain, toh `spotB` ki State par koi impact nahi padega.

Similarly, agar `spotB` mein Vehicle park hota hai, toh `spotA` ki State change nahi hogi.

**Reason:** Dono Objects ki apni independent State hoti hai.

---

## 2. Enums 

## 3. Interface

## 4. Encapsulation

## 5. Abstraction

## 6. Inheritance