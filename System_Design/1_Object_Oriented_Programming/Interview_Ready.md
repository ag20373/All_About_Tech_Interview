# OOPs Fundamentals 
## Q1 : What is Object-Oriented Programming (OOP)?
- **Programming Paradigm:** Ye ek programming paradigm (code likhne ka tareeka ya approach) hai jo **Classes** aur **Objects** par based hota hai.
- **Better than Procedural Programming:** Bade aur complex projects ke liye ye procedural programming se zyada better, clean, aur manageable hota hai.
- **Real-World Systems:** Iska use mostly real-world applications banane ke liye hota hai, jaise:
  - Trading Systems
  - Management Systems (Hospital, School, Bank, etc.)
- **Core Concept:** Procedural programming mein hum saare functions aur logic ek hi jagah (ya scattered way mein) likhte hain. Lekin OOP mein hum pure system ke data (variables) aur logic (functions) ko chhote-chhote **Classes aur Objects** mein divide kar dete hain.

### Example: Trading System
Maan lo aap ek **Trading System** bana rahe ho. Ek trading system mein bahut saare alag-alag components hote hain, jaise:
- **User** ki details (Name, Balance, KYC)
- **Broker** ki details (Brokerage charges, API info)
- **Order** ki details (Buy/Sell, Quantity, Price)
- **Trade** ki details (Executed trades, Profit/Loss)
- **Margin** ki details (Available margin, Used margin)

OOP ki help se hum in sabhi components ke liye alag-alag **Classes** bana sakte hain aur unke **Objects** ke through data ko easily manage aur complex problems ko solve kar sakte hain.

> **Bonus Tip:** Is approach se code reusable, secure, aur maintain karne mein aasan ho jaata hai.

## Q2 : What are the four fundamental pillars of OOP?

- OOP ke total **4 fundamental pillars** hote hain.
- Ye 4 pillars milkar code ko **Modular, Reusable, Secure, aur Scalable** banate hain.

---

### 1. Encapsulation
- **Concept:** Data (variables/fields) aur un par kaam karne wale methods ko ek single unit (Class) mein bind karna, aur data ko direct access dene se rokna.
- **Data Security:** Yahan `private` access modifiers ka use hota hai taaki bahar se koi directly data ko change na kar sake; access sirf controlled methods (getters/setters) ke through milta hai.
- **Example (Trading System):**
  - Trading window par client apna **Available Cash** ya **Margin Charge** dekh sakta hai.
  - Lekin client directly screen par jaakar apna cash balance edit nahi kar sakta.
  - Balance update karne ke liye client ko proper process follow karna padta hai—jaise **Bank se Funds Add** karna, **Order Place** karna, ya **Aadhaar/PAN ke through KYC** request raise karna.

---

### 2. Abstraction
- **Concept:** System ki complex internal implementation details ko user se hide karna aur sirf zaroori (essential) functionality dikhana.
- **How to Achieve:** Abstraction ko **Abstract Classes** aur **Interfaces** ke through achieve kiya jaata hai (aur Encapsulation ismein data hide karne mein help karta hai).
- **Example (Trading System):**
  - Trading window par client simply **FnO Order** place karta hai aur screen par use **SPAN** aur **Exposure Margin** dikh jaata hai.
  - Backend mein exchange ke algorithms se wo SPAN aur Exposure margin kaise calculate hua, ye complex logic client se hidden rehta hai—client ko sirf final output se matlab hota hai.

---

### 3. Inheritance
- **Concept:** Ek existing **Base Class (Parent)** ki help se nayi **Derived Class (Child)** banana.
- **Properties:** Child class apne khud ke naye features rakh sakti hai + saath hi Parent class ki `public` aur `protected` properties/methods ko bhi inherit (use) kar sakti hai.
- **Benefit:** Isse **Code Reusability** aur **Scalability** badhti hai.
- **Example (Trading System):**
  - Ek trading system mein alag-alag users ho sakte hain: **Local Client, NRI Client, Staff Client, aur Dealers**.
  - Sabhi users ki common details (Name, Email, UserID, Login) ko hum ek **Base `User` Class** mein rakh sakte hain.
  - Phir har user type ke liye alag **Child Class** banakar unki specific properties add kar sakte hain (jaise NRI client ke liye PIS Account details, ya Dealer ke liye Terminal ID).

---

### 4. Polymorphism
- **Concept:** Ek hi method ya function ka alag-alag situations ya objects ke hisaab se alag-alag behaviour dikhana ("One name, many forms").
- **Example (Trading System):**
  - Trading system mein ek common method hai: `calculateMargin()`.
  - Jab ye method **Equity Delivery** order ke liye call hota hai, toh ye 100% cash margin calculate karta hai.
  - Jab wahi same `calculateMargin()` method **Options Selling** ya **Intraday** ke liye call hota hai, toh ye alag rules (SPAN + Exposure / Leverage) ke hisaab se margin calculate karta hai.

## Q3 : What is a Class? Explain with an example.

- **Blueprint / Template:** OOP mein **Class** kisi bhi real-world entity ya object ka ek **blueprint (naksha)** ya template hota hai.
- **Members of a Class:** Ek class ke andar data aur logic dono define kiye jaate hain, jaise:
  - **Fields / Properties** (Variables jo data store karte hain)
  - **Constructors** (Object create karte waqt initial values set karne ke liye)
  - **Methods / Functions** (Jo us data par operations perform karte hain)
- **Logical Entity (No Memory Allocation):** Class sirf ek **logical entity** hai, physical nahi. Iska matlab hai ki jab tak hum class ka **Object** create nahi karte, tab tak class **RAM mein koi memory nahi leti** (sirf class metadata load hota hai).

### Example: Trading System
Maan lo aap ek **Trading System** bana rahe ho, toh usmein alag-alag entities ke liye hum pehle unke **Blueprints (Classes)** banayenge:

- **`Order` Class (Blueprint):** Ye decide karega ki har order mein kya-kya details hongi (jaise `orderId`, `symbol`, `quantity`, `price`, `orderType`) aur kaunse actions honge (jaise `placeOrder()`, `cancelOrder()`, `modifyOrder()`).
- **`Trade` Class (Blueprint):** Executed trade ka structure (jaise `tradeId`, `executionTime`, `executedPrice`, `calculatePnL()`).
- **`ClientKYC` Class (Blueprint):** Client ki verification details ka structure (jaise `panNumber`, `aadhaarNumber`, `kycStatus`, `verifyKYC()`).

> **Key Takeaway:** `Order` class sirf ek design hai; jab koi user actually buy/sell order daalta hai, tab us blueprint se ek real **Object** banta hai aur RAM mein memory allocate hoti hai.

## Q4 : What is an Object? Explain with an example.

- **Real-World Entity / Instance of a Class:** OOP mein **Object** kisi Class ka ek actual **instance (real copy)** hota hai. Agar Class ek blueprint (naksha) hai, toh Object us blueprint se bani hui real cheez hai.
- **Physical Entity (Memory Allocation):** Class ke opposite, Object ek **physical entity** hai. Jaise hi hum `new` keyword (ya kisi language ke equivalent) se Object create karte hain, usse **RAM (Heap memory)** mein real space allocate ho jaati hai.
- **3 Core Characteristics of an Object:** Har object ki 3 main cheezein hoti hain:
  1. **State (Data/Attributes):** Object ki properties aur unki values (jaise `symbol = "RELIANCE"`, `quantity = 50`).
  2. **Behavior (Methods/Actions):** Wo actions jo object perform kar sakta hai (jaise `placeOrder()`, `cancelOrder()`).
  3. **Identity (Unique Reference):** Har object ka memory mein ek unique address/reference hota hai jisse wo doosre objects se alag pehchana jaata hai (even agar unka data same ho).

### Example: Trading System
Maan lo hamare paas **`Order` Class** (blueprint) pehle se bana hua hai. Ab jab live market mein users actual orders daalte hain, toh us class ke **Objects** create hote hain:

- **`order1` (Object 1):**
  - **State:** `orderId = 101`, `symbol = "TCS"`, `quantity = 10`, `price = 4100`, `type = "BUY"`
  - **Behavior:** `order1.placeOrder()` -> TCS ka buy order exchange par bhejega.
- **`order2` (Object 2):**
  - **State:** `orderId = 102`, `symbol = "INFY"`, `quantity = 25`, `price = 1850`, `type = "SELL"`
  - **Behavior:** `order2.cancelOrder()` -> INFY ka sell order cancel karega.

Yahan `order1` aur `order2` dono ek hi **`Order` Class** se bane hain, lekin dono ka data (State) aur RAM mein memory location (Identity) bilkul alag hai.

> **Key Takeaway:** Ek hi **Class** (blueprint) se hum memory mein hazaaron alag-alag **Objects** (actual orders, clients, ya trades) create kar sakte hain.
    
 
## Q5 : What are State, Behavior, and Identity of an Object?

Har Object ki teen fundamental characteristics hoti hain: **State**, **Behavior**, aur **Identity**.

---

### 1. State (Data / Properties)
- **Concept:** Object ke attributes (fields/variables) aur unmein store ki gayi current **values** ko us object ki **State** kehte hain.
- **Dynamic Nature:** Object ki state fixed nahi rehti; jab object ke methods execute hote hain, toh ye values update hoti rehti hain.
- **Example (Trading System):**
  - Maan lo ek client ka **`Margin` Object** hai jiski initial state hai: `availableCash = 1,00,000` aur `usedMargin = 0`.
  - Jab client koi order place karta hai, toh is `Margin` object ki state update hokar `availableCash = 80,000` aur `usedMargin = 20,000` ho jaati hai.

---

### 2. Behavior (Methods / Actions)
- **Concept:** Object ke **methods (functions)** aur unmein define kiye gaye tasks ko **Behavior** kehte hain. Ye batata hai ki object kya actions perform kar sakta hai.
- **State Modification:** Behavior hi wo mechanism hai jiske through object ki **State** change ya update hoti hai.
- **Example (Trading System):**
  - `placeOrder()` ya `deductMargin()` object ke **behaviors** hain.
  - Jab client order place karta hai, toh `deductMargin()` method execute hota hai aur `Margin` object ki state ko update kar deta hai.

---

### 3. Identity (Unique Reference)
- **Concept:** Har object ki ek **unique identity** hoti hai jo usse memory mein baaki sabhi objects se alag (differentiate) karti hai—bhale hi do objects ki **State** (values) bilkul same kyun na ho.
- **Technical vs. Real-World View:** Memory level par runtime (jaise JVM/CLR) har object ko ek unique **memory reference/address** deta hai, aur real-world database/business logic mein hum ise `orderId` jaisi unique property se pehchante hain.
- **Example (Trading System):**
  - Maan lo ek hi client ne same scrip (**RELIANCE**) ke 10 shares kharidne ke liye ek ke baad ek **do alag orders** place kiye.
  - Dono `Order` objects ka data (`symbol`, `quantity`, `price`) bilkul same hai, lekin memory mein dono ke references alag hain aur dono ko ek unique **`orderId`** (`ORD101` aur `ORD102`) milta hai jisse system unhe separately track aur cancel/modify kar sakta hai.

## Q6 : Advantage Of OOPs ?
1. Code Reusability (Inheritance aur Composition)
2. Modularity & Maintainability
3. Data Security (Encapsulation aur Abstraction)
4. Scalability & Flexibility (Polymorphism)

## Q7 : Disadvantages Of OOPs ?
1. Steeper Learning Curve - Difficult to understand.
2. Larger Code Base Only.
3. Higher Memory & Performance Overhead
4. Not Ideal for All Problems

## Q8 : What is the difference between procedural programming and object-oriented programming?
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

## Q9 : What are the differences between a real-world object and a programming object?
1. Real-World Object: Ek physical ya conceptual entity jo hamare aas-paas ki duniya mein exist karti hai (e.g., Car, Chef, Table, Oven). Yeh tangible hota hai, physical space occupy karta hai, aur iske attributes/behaviors practically unlimited aur complex hote hain.

2. Programming Object: Real-world object ka ek simplified software representation (abstraction) hota hai jo kisi Class se instantiate hota hai. Yeh computer ki RAM (Heap memory) mein exist karta hai, sirf unhi selected properties (variables) aur methods (functions) ko rakhta hai jo application ke business logic ke liye zaroori hain, aur garbage collector ya program termination par destroy ho jata hai.

## Q10: Kya hum ek hi Class ke multiple Objects bana sakte hain? Agar haan, toh kya har object ke liye memory alag-alag allocate hoti hai?

- **Multiple Objects:** **Haan**, hum ek hi Class (blueprint) se jitne chahein utne Objects create kar sakte hain.
- **Separate Memory Allocation:** **Haan**, jab bhi `new` keyword se naya object banta hai, uske instance variables ke liye **RAM (Heap Memory)** mein alag-alag memory space allocate hoti hai—taaki ek object ka data change karne par doosre object par koi effect na pade.
  *(Note: Class ke methods ka code memory mein ek hi baar load hota hai, sabhi objects usse share karte hain.)*
- **Example (Trading System):**
  - Ek hi **`Order` Class** se hum 10,000 alag-alag clients ke orders (`order1`, `order2`, ..., `order10000`) create kar sakte hain. Har order ka price aur quantity apni alag memory mein store hota hai.

---

## Q11: Kya do Objects ki State (data) bilkul same hone par bhi unki Identity alag hoti hai? Isko code/memory mein kaise verify karte hain?

- **Unique Identity:** **Haan**, do objects ki State (attributes aur unki values) bilkul 100% same hone par bhi unki **Identity** alag hoti hai.
- **Memory & Business Level:** Memory level par runtime (jaise JVM/CLR) har object ko ek unique **memory reference/address** deta hai, aur real-world database/business logic mein hum ise `orderId` jaisi unique property se pehchante hain.
- **Code mein kaise verify karein?**
  - Java ya C# mein reference equality operator **`==`** use karke (e.g., `order1 == order2` hamesha `false` return karega, bhale hi dono mein `"RELIANCE"` aur `qty = 10` ho).
  - Python mein **`is`** operator ya **`id(obj)`** function use karke dono ka memory address check kar sakte hain.

---

## Q12: Kya bina Object banaye hum kisi Class ke members (variables ya methods) ko access kar sakte hain?

- **Answer:** **Haan**, **`static`** keyword ki help se hum bina object banaye directly `ClassName.memberName` likhkar variables aur methods ko access kar sakte hain.
- **Why & When:** `static` members kisi ek object ke nahi balki poori **Class** ke hote hain aur memory mein sirf ek hi baar bante hain.
- **Example (Trading System):**
  - `BrokerConfig.EXCHANGE_NAME` (e.g., `"NSE"`) ya `MarginCalculator.calculateGST(brokerage)`—ye sabhi users ke liye common hain, isliye inke liye har baar naya object banane ki zarurat nahi padti.

---

## Q13: Agar ek Class mein sirf variables (data) hon aur koi methods (behavior) na hon, toh kya wo valid Class hai?

- **Answer:** **Haan**, wo bilkul ek **valid Class** hai. OOP mein aisi classes ko commonly **DTO (Data Transfer Object)**, **Model**, **Entity**, ya **POJO (Plain Old Java Object)** kaha jaata hai.
- **Real-World Use:** Inka main kaam sirf ek layer se doosri layer (jaise Frontend se Backend API, ya Database se Application) tak structured data carry karna hota hai.
- **Example (Trading System):**
  - **`OrderRequestDTO`** class jismein sirf `symbol`, `quantity`, `price`, aur `orderType` variables hote hain—jab user frontend par "Buy" dabata hai toh ye data packet server tak jaata hai.

---

## Q14: Jab ek Object ka kaam khatam ho jaata hai, toh RAM se uski memory kaise free hoti hai?

- **Automatic Memory Management (Garbage Collector):** Modern languages (jaise Java, C#, Python, Go) mein **Garbage Collector (GC)** background mein chalta hai. Jab kisi object ka koi active reference nahi bachta (unreferenced ho jaata hai), toh GC automatically uski Heap memory free kar deta hai.
- **Manual / Destructor Based:** C++ jaisi languages mein **Destructor** (`~ClassName()`) ya `delete` keyword ke through developer ko manually memory free karni padti hai taaki memory leak na ho.

---

## Q15: Agar main kisi Class ke saare fields `public` rakh doon (getters/setters na banaun), toh real-world Trading System mein kya nuksan ho sakta hai?

Saare fields `public` rakhne se **Encapsulation break** ho jaata hai aur system mein serious bugs aur security risks aa sakte hain:

1. **Invalid / Negative Data Entry:** Koi bhi external code directly `account.availableBalance = -50000` ya `order.quantity = 0` set kar sakta hai. Getter/Setter (ya methods) hone par hum validation laga sakte hain (`if (qty <= 0) throw Error`).
2. **Unauthorized Modification:** Read-only data (jaise `tradeId`, `executedPrice`, ya `marginUsed`) ko koi bhi accidentally overwrite kar sakta hai.
3. **Audit & Logging Loss:** Trading systems mein har balance change ka audit log banna zaroori hota hai. Agar koi directly field update karega, toh system ko pata hi nahi chalega ki balance kab aur kisne badla.
4. **Future Maintenance Nightmare:** Kal ko agar business rule badla (jaise balance update hone par SMS alert bhejna), toh aapko poore codebase mein har us jagah change karna padega jahan wo `public` variable directly use hua hai.