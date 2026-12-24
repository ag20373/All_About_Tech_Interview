# Part 1 - Stack, Heap, Boxing, Unboxing, Array, ArrayList, Generics, Threading
## Q1 : Explain the Difference Between .NET and C#?

### .NET Concept

- .NET ek Development Platform hai, jo applications ko Build, Run aur Maintain karne ke liye environment provide karta hai.
- Ye Free, Open Source aur Cross-Platform platform hai.
- Iske through hum Windows, Linux aur macOS ke liye applications develop kar sakte hain.
- .NET mein CLR (Common Language Runtime), Base Class Libraries, Runtime Libraries aur Development Tools jaise components hote hain.
- .NET multiple programming languages support karta hai, jaise:
    - C#
    - F#
    - Visual Basic .NET

### C# Concept

- C# ek General-Purpose, Object-Oriented aur Multi-Paradigm Programming Language hai.
- C# ka use .NET platform par applications develop karne ke liye kiya jaata hai.
- C# compiler source code ko IL (Intermediate Language) mein compile karta hai.
- Runtime par .NET IL ko execute karne ke liye required services provide karta hai.

### Main Difference

- C# ek Programming Language hai.
- .NET ek Development Platform hai.
- C# se hum code likhte hain, jabki .NET us code ko build aur execute karne ke liye runtime, libraries aur tools provide karta hai.

### Example

- .NET ek Kitchen ki tarah hai, jahan food prepare karne ke liye required facilities aur resources available hain.
- C# us Kitchen mein available tools use karke food prepare karne ki language / method ki tarah hai.
- Isi tarah C# .NET platform ki facilities aur libraries use karke applications develop karta hai.

---

## Q2 : .NET Framework vs .NET Core vs .NET 5.0

### 1. .NET Framework

- .NET Framework ka first version 2002 mein release hua tha.
- Ye primarily Windows-based platform hai.
- Iska use Windows Desktop aur Web Applications develop karne ke liye hota tha.
- Ye mainly Windows Forms, WPF, ASP.NET Web Forms aur ASP.NET MVC jaise technologies support karta hai.
- Ye modern .NET ke comparison mein legacy applications mein zyada commonly milta hai.
- .NET Framework largely proprietary platform tha, although kuch components ka source code available hai.
- Existing .NET Framework applications ko maintain aur support karna abhi bhi important hai.

### 2. .NET Core

- .NET Core ka first version 2016 mein release hua tha.
- Ye Open Source aur Cross-Platform platform tha.
- Isse .NET Framework ki limitations ko address karne ke liye develop kiya gaya tha.
- Iska focus Performance, Scalability, Lightweight Runtime aur Cross-Platform Development par tha.
- Iske through Windows, Linux aur macOS applications develop aur run kar sakte hain.
- .NET Core ke major versions 1.0 se 3.1 tak release hue.
- .NET Core 3.1 ke baad iska successor .NET 5 bana.

### 3. .NET 5 and Modern .NET

- .NET 5 November 2020 mein release hua tha.
- Iska purpose .NET Framework aur .NET Core ke development platforms ko ek unified platform ki direction mein bring karna tha.
- .NET 5 ke baad naming se "Core" remove kar diya gaya.
- .NET 5 ke baad .NET 6, 7, 8, 9 aur 10 release hue.
- Modern .NET Open Source, Cross-Platform aur High-Performance platform hai.
- Iska use Web APIs, Microservices, Cloud Applications, Desktop Applications, Mobile Applications aur Console Applications develop karne ke liye hota hai.
- Modern .NET mein continuous performance improvements aur runtime optimizations aate rehte hain.

### Main Difference

| Feature | .NET Framework | .NET Core | Modern .NET |
|---|---|---|---|
| First Release | 2002 | 2016 | .NET 5 in 2020 |
| Platform | Mainly Windows | Cross-Platform | Cross-Platform |
| Open Source | Largely Proprietary | Yes | Yes |
| Performance | Older Runtime | High Performance | Continuous Improvements |
| Usage | Legacy Applications | Modern Applications | Current Applications |

### Important Points

- .NET Core 3.1 ke baad .NET 5 introduce hua.
- .NET 5 ke baad .NET ka development continue hai; .NET 5 final version nahi tha.
- .NET Framework aur Modern .NET dono alag implementations hain.
- Existing .NET Framework applications automatically modern .NET par run nahi hoti; migration compatibility check required hota hai.
- Modern .NET ko generally new application development ke liye prefer kiya jaata hai, subject to project requirements.

---

## Q3 : What is IL (Intermediate Language) Code?

### Concept

- IL ka full form Intermediate Language hai.
- Isse CIL (Common Intermediate Language) bhi kaha jaata hai.
- Older terminology mein MSIL (Microsoft Intermediate Language) bhi use hoti thi.
- Jab hum C# ya kisi other .NET language mein code likhte hain, toh compiler source code ko directly native Machine Code mein convert nahi karta.
- Instead, compiler source code ko IL aur Metadata ke form mein compile karta hai.
- Ye IL generally `.dll` ya `.exe` assemblies ke andar store hoti hai.
- Runtime par JIT Compiler IL ko target machine ke Native Machine Code mein convert karta hai.

### Compilation Process

1. Developer C# mein Source Code likhta hai.
2. C# Compiler source code ko IL aur Metadata mein compile karta hai.
3. IL compiled assembly (`.dll` ya `.exe`) mein store hoti hai.
4. CLR assembly load aur execute karne ke liye required runtime services provide karta hai.
5. JIT Compiler required IL methods ko Native Machine Code mein compile karta hai.
6. CPU Native Machine Code execute karta hai.

### Flow

C# Source Code
    ↓
C# Compiler
    ↓
IL + Metadata
    ↓
.NET Assembly (.dll / .exe)
    ↓
CLR / Runtime
    ↓
JIT Compiler
    ↓
Native Machine Code
    ↓
CPU Execution

### Why Does .NET Use IL?

1. **Language Interoperability**
    - Different .NET languages apne source code ko IL mein compile kar sakti hain.
    - Isse C#, F# aur VB.NET ke components ek hi .NET ecosystem mein work kar sakte hain.
    - Example: C# project F# library ko use kar sakta hai, provided required compatibility conditions satisfy hoti hain.

2. **Platform Independence**
    - IL platform-neutral intermediate representation hai.
    - Same compatible assembly ko different operating systems par run kiya ja sakta hai, agar required .NET Runtime aur dependencies available hon.
    - Runtime target platform ke according IL ko execute karta hai.

3. **Runtime Optimization**
    - JIT Compiler target machine ke CPU architecture ko consider karke Native Machine Code generate kar sakta hai.
    - Runtime execution ke time optimizations apply ki ja sakti hain.

### Important Point

- Same `.dll` ya `.exe` har platform par automatically run nahi hoti.
- Required Runtime, Target Framework, Dependencies aur Platform Compatibility available honi chahiye.
- Native dependencies ya platform-specific APIs application ko platform-dependent bana sakte hain.

---

## Q4 : What is the Use of JIT (Just-In-Time Compiler)?

### Concept

- JIT ka full form Just-In-Time Compiler hai.
- JIT Compiler ka purpose IL (Intermediate Language) ko Native Machine Code mein convert karna hai.
- Ye compilation generally runtime par method execution ki requirement ke according hoti hai.
- JIT Compiler ke through CPU directly execute karne layak machine instructions generate hoti hain.

### How Does JIT Compiler Work?

#### 1. On-Demand Compilation

- Application start hone par generally poori application ko ek saath Native Machine Code mein compile nahi kiya jaata.
- Jab kisi method ko execute karne ki requirement hoti hai, toh JIT Compiler us method ki IL ko Native Machine Code mein compile karta hai.
- Isse unnecessary methods ko immediately compile karne ki requirement nahi hoti.

#### 2. Compiled Code Reuse

- Ek baar method JIT compile ho jaaye, toh generated native code current process mein reuse kiya ja sakta hai.
- Har subsequent method call par normally wahi method dobara compile nahi hota.
- Runtime Tiered Compilation jaise features ke through frequently used methods ko later stage mein further optimize bhi kar sakta hai.

#### 3. Hardware-Specific Optimization

- JIT Compiler target machine ke CPU architecture aur supported instruction sets ko consider kar sakta hai.
- Isse generated Native Machine Code ko target hardware ke according optimize kiya ja sakta hai.

### Benefits of JIT

1. **Hardware-Specific Optimization**
    - JIT runtime par target CPU ki capabilities consider kar sakta hai.
    - Isse suitable native instructions generate karne mein help milti hai.

2. **On-Demand Compilation**
    - Application ke methods generally required hone par compile hote hain.
    - Jo methods execute hi nahi hote, unka JIT compilation avoid ho sakta hai.

3. **Runtime Optimization**
    - Runtime execution information ke basis par frequently used code ko further optimize kar sakta hai.
    - Example: Tiered Compilation.

4. **Cross-Platform Execution**
    - Compatible IL ko different supported platforms par unke respective runtimes ke through execute kiya ja sakta hai.
    - Har platform apne target architecture ke according native code generate kar sakta hai.

### Important Points

- JIT Compilation runtime par hoti hai.
- JIT IL ko Native Machine Code mein convert karta hai.
- JIT-generated code generally current process ke liye reuse hota hai.
- JIT compilation aur AOT (Ahead-of-Time) compilation different approaches hain.
- .NET mein ReadyToRun aur Native AOT jaise options bhi available hain.

---

## Q5 : Is It Possible to View IL Code?

- Yes, .NET Assembly ke IL Code ko inspect kiya ja sakta hai.
- Iske liye different tools available hain.

### Common Tools

1. **ILSpy**
    - .NET assemblies inspect aur decompile karne ke liye use hota hai.
    - IL aur decompiled C# code dono view kar sakte hain.

2. **ILDASM (IL Disassembler)**
    - Microsoft ka IL inspection tool hai.
    - Assembly ke andar available IL instructions aur metadata inspect kar sakte hain.

3. **Visual Studio**
    - Debugging aur other supported tools ke through generated code aur assembly information inspect kar sakte hain.

### Important Point

- IL Code aur Decompiled C# Code same cheez nahi hain.
- IL low-level intermediate instructions hoti hain.
- Decompiled C# code original source code ka exact copy hona guaranteed nahi hai.

---

## Q6 : What is the Benefit of Compiling into IL Code?

### 1. Language Interoperability

- Different .NET languages apne source code ko common IL format mein compile kar sakti hain.
- Isse different languages mein written components ek application mein work kar sakte hain.
- Example: C# application F# library ka use kar sakti hai.

### 2. Platform Independence

- IL platform-neutral intermediate representation hai.
- Compatible .NET assemblies ko supported operating systems par run karna possible hota hai.
- Required runtime aur dependencies target platform par available honi chahiye.

### 3. Runtime Optimization

- IL ko runtime par JIT Compiler Native Machine Code mein convert karta hai.
- JIT target CPU architecture aur runtime information ke according optimizations apply kar sakta hai.

### 4. Common Runtime Environment

- Different .NET languages common runtime services use kar sakti hain.
- Example:
    - Garbage Collection
    - Exception Handling
    - Type Safety
    - Memory Management
    - Thread Management

### 5. Code Reusability

- Different .NET languages mein developed libraries ko compatible .NET applications mein reuse kar sakte hain.
- Isse application components ko different languages mein develop karna possible hota hai.

### 6. Easier Distribution

- Compiled IL assemblies (`.dll` / `.exe`) ke form mein distribute ki ja sakti hain.
- Target system par compatible .NET Runtime aur dependencies required hoti hain.

---

## Q7 : Does .NET Support Multiple Programming Languages?

- Yes, .NET multiple programming languages support karta hai.
- Different languages .NET platform ke runtime aur libraries ka use kar sakti hain.

### Common .NET Languages

1. C#
2. F#
3. Visual Basic .NET

### How Does It Work?

- Har language ka apna compiler hota hai.
- Compiler source code ko IL aur Metadata mein compile karta hai.
- Compatible IL assemblies ko .NET Runtime execute kar sakta hai.
- Isse different .NET languages ke components ek application mein interact kar sakte hain.

### Example

- Ek application ka main code C# mein ho sakta hai.
- Us application mein F# se developed library bhi use ki ja sakti hai.
- Dono compatible .NET assemblies ke through communicate kar sakte hain.

### Important Points

- Common IL hone se languages automatically 100% interchangeable nahi ho jaati.
- Language interoperability ke liye compatible types, APIs aur conventions important hain.
- CLS (Common Language Specification) common language interoperability rules define karne mein help karta hai.
- CTS (Common Type System) .NET mein types ko define aur manage karta hai.

---

## Q8 : What is CLR (Common Language Runtime)?

### Concept

- CLR ka full form Common Language Runtime hai.
- CLR .NET Framework ka execution engine hai.
- Modern .NET mein CoreCLR runtime implementation use hoti hai.
- CLR ka main purpose .NET applications ko execute karne ke liye runtime services provide karna hai.
- Ye managed code execution, memory management aur other runtime operations handle karta hai.

### Important Responsibilities of CLR

#### 1. JIT Compilation

- IL Code ko Native Machine Code mein convert karne ke liye JIT Compiler provide karta hai.

#### 2. Memory Management

- Managed objects ki memory allocation aur Garbage Collection manage karta hai.
- Unused managed objects ki memory reclaim karne mein help karta hai.

#### 3. Garbage Collection

- Garbage Collector managed heap par allocated unreachable objects ki memory automatically reclaim karta hai.

#### 4. Exception Handling

- Runtime par exceptions ko handle aur propagate karne ke liye common exception handling mechanism provide karta hai.

#### 5. Type Safety

- Runtime type system aur verification mechanisms ke through type-safe execution support karta hai.

#### 6. Thread Management

- Runtime managed threads aur threading-related services support karta hai.

#### 7. Security and Interoperability Support

- Runtime type safety, access checks aur native code interoperability jaise mechanisms support karta hai.

### Important Point

- CLR sirf C# ke liye nahi hai.
- Ye compatible .NET languages se generated managed code ko execute karne ke liye runtime environment provide karta hai.
- Base Class Libraries (BCL) aur CLR separate components hain, although dono milkar .NET platform ka important part hain.

---

## Q9 : What is Managed and Unmanaged Code?

### Managed Code

- Managed Code wo code hota hai jo .NET Runtime ke control mein execute hota hai.
- Is code ko runtime ki services jaise Garbage Collection, Exception Handling aur Type Safety ka benefit milta hai.
- C#, F# aur VB.NET se generated compatible managed code iska example hai.
- Managed code generally IL aur Metadata ke form mein compile hota hai.
- Managed objects ki memory ko Garbage Collector manage karta hai.

### Unmanaged Code

- Unmanaged Code generally wo code hota hai jo CLR ke normal managed execution aur memory management ke control mein execute nahi hota.
- Native C aur C++ applications iska example hain.
- Rust se generated native code bhi generally CLR-managed code nahi hota.
- In languages mein memory management language aur runtime ke mechanisms ke through handle hota hai.
- Garbage Collector unke native objects ki memory automatically manage nahi karta.

### Main Difference

| Managed Code | Unmanaged Code |
|---|---|
| .NET Runtime ke control mein execute hota hai. | CLR ke normal managed execution ke bahar execute hota hai. |
| Managed objects ki memory GC manage karta hai. | Memory management developer / native runtime handle karta hai. |
| Runtime services available hoti hain. | CLR services automatically available nahi hoti. |
| C#, F#, VB.NET examples hain. | Native C, C++, Rust examples hain. |

### Important Points

- C++ aur Rust ko universally unmanaged kehna technically incomplete hai; ye depend karta hai ki code kis runtime environment aur compilation model mein execute ho raha hai.
- C++/CLI ke through managed C++ code bhi develop kiya ja sakta hai.
- C# application unmanaged native libraries ko P/Invoke ya other interoperability mechanisms ke through call kar sakti hai.
- Managed application ke andar unmanaged resources bhi use ho sakte hain.
- Garbage Collector unmanaged resources ko automatically deterministically release nahi karta.

### Example

- C# application kisi native C++ DLL ko call karti hai.
- C# ka managed code CLR ke control mein execute hota hai.
- Native C++ DLL ka code native environment mein execute hota hai.
- Dono ke beech Interoperability mechanisms use hote hain.

---

## Q10 : Explain the Importance of Garbage Collector (GC)?

### Concept

- GC ka full form Garbage Collector hai.
- Garbage Collector .NET Runtime ka automatic memory management mechanism hai.
- Iska main purpose managed heap par allocated objects ki memory manage karna hai.
- Jab koi managed object application ke through reachable nahi rehta, toh GC future collection cycle mein uski memory reclaim kar sakta hai.
- Isse developer ko har managed object ki memory manually free karne ki zaroorat nahi hoti.

### How Does Garbage Collector Work?

#### Step 1: Memory Allocation

- Jab hum `new` keyword ke through reference type ka object create karte hain, toh object generally Managed Heap par allocate hota hai.
- CLR object ke liye required memory allocate karta hai.

Example:

```csharp
class Client
{
    public string Name;
}

Client client = new Client();
```

- Yahan `Client` object generally Managed Heap par allocate hota hai.
- `client` reference variable object ko refer karta hai.

#### Step 2: Object Usage

- Application object ko use karti hai.
- Jab tak object reachable hai, GC us object ko live object consider karta hai.

#### Step 3: Object Becomes Unreachable

- Jab object ko koi active reference path se access nahi kar sakta, toh wo Garbage Collection ke liye eligible ho sakta hai.
- Eligible hone ka matlab ye nahi ki memory immediately free ho jayegi.

Example:

```csharp
Client client = new Client();

client = null;
```

- Agar object ka koi aur reference nahi hai, toh object GC ke liye eligible ho sakta hai.

#### Step 4: Garbage Collection

- GC managed heap ke objects ko analyze karta hai.
- Reachable objects ko identify karta hai.
- Unreachable objects ki memory reclaim kar sakta hai.
- Collection ke dauran surviving objects ko compact bhi kiya ja sakta hai, where applicable.

#### Step 5: Memory Reuse

- Reclaimed memory future managed object allocations ke liye reuse ki ja sakti hai.
- Isse application ko har object ke liye manually memory release nahi karni padti.

### Important Responsibilities of Garbage Collector

1. **Automatic Memory Management**
    - Developer ko managed objects ki memory manually free karne ki zaroorat nahi hoti.

2. **Memory Reclamation**
    - Unreachable managed objects ki memory reclaim karta hai.

3. **Memory Reuse**
    - Reclaimed memory future allocations ke liye available ho sakti hai.

4. **Heap Compaction**
    - Applicable GC collections mein surviving objects ko move karke free memory ko compact kar sakta hai.
    - Isse heap fragmentation reduce karne mein help milti hai.

5. **Generational Collection**
    - GC objects ko generations mein organize karta hai.
    - Isse collection process efficient banane mein help milti hai.

### Generational Garbage Collection

.NET GC commonly three generations use karta hai:

#### Generation 0

- Newly allocated objects generally Generation 0 mein hote hain.
- Short-lived objects ko efficiently collect karne ke liye designed hai.
- Generation 0 collection comparatively frequent hoti hai.

#### Generation 1

- Generation 0 collection ke baad survive karne wale objects Generation 1 mein promote ho sakte hain.
- Ye Generation 0 aur Generation 2 ke beech intermediate generation hai.

#### Generation 2

- Long-lived objects generally Generation 2 mein promote ho sakte hain.
- In objects ko collect karne ke liye Generation 2 collection required hoti hai.
- Generation 2 collection comparatively expensive ho sakti hai.

### Benefits of Garbage Collector

1. **Automatic Memory Management**
    - Developer ko managed object memory manually release nahi karni padti.

2. **Reduced Memory Management Errors**
    - Manual memory deallocation se related kuch common problems reduce hoti hain.
    - Example: Use-after-free aur double-free errors in managed object memory management.

3. **Memory Reclamation**
    - Unreachable managed objects ki memory reclaim hoti hai.

4. **Improved Developer Productivity**
    - Developers business logic par focus kar sakte hain instead of manually managing every managed object allocation.

5. **Heap Management**
    - GC memory allocation aur reclamation ko manage karta hai.
    - Applicable collections mein heap compaction bhi kar sakta hai.

### Important Points

- GC automatically aur immediately object destroy nahi karta.
- Object unreachable hone ke baad GC ke liye eligible hota hai.
- GC kab execute hoga, iska exact time developer guarantee nahi kar sakta.
- `GC.Collect()` manually call karna generally avoid karna chahiye, unless there is a specific justified reason.
- GC managed memory manage karta hai, lekin unmanaged resources ko deterministic way mein release nahi karta.
- Files, Database Connections aur Network Streams jaise resources ke liye `IDisposable` aur `using` use karna chahiye.
- Garbage Collection memory leaks ko completely prevent nahi karta. Agar object unnecessarily reachable hai, toh GC usko collect nahi karega.

### Example: IDisposable and using

```csharp
using (var reader = new StreamReader("data.txt"))
{
    string data = reader.ReadToEnd();
}
```

- `using` block complete hone par `Dispose()` call hota hai.
- Isse file handle jaise external resources deterministically release kiye ja sakte hain.
- Ye Garbage Collection se different mechanism hai.



## Q11 : Can Garbage Collector Reclaim Unmanaged Objects?

### Concept

- No, Garbage Collector unmanaged memory ko directly manage ya reclaim nahi karta.
- GC ka primary responsibility Managed Heap par allocated managed objects ki memory manage karna hai.
- Unmanaged resources jaise File Handles, Database Connections, Native Memory aur Operating System Handles ko deterministic way mein release karne ke liye `IDisposable` aur `Dispose()` use karte hain.
- Agar class unmanaged resources own karti hai, toh wo Finalizer bhi implement kar sakti hai, jo GC ke finalization mechanism ke through cleanup mein help karta hai.
- Finalizer execution ka exact time guaranteed nahi hota.

### Example

- C# application ek File open karti hai.
- File ka actual content managed memory mein nahi, balki operating system ke resource ke through access hota hai.
- GC automatically file handle ko immediately close nahi karta.
- Isliye `using` ya `Dispose()` ke through file handle release karna chahiye.

```csharp
using (var reader = new StreamReader("data.txt"))
{
    string data = reader.ReadToEnd();
}
```

### Important Points

- GC managed memory manage karta hai.
- `IDisposable` deterministic resource cleanup provide karta hai.
- Finalizer nondeterministic cleanup mechanism hai.
- `using` block complete hone par `Dispose()` automatically call hota hai.
- GC aur IDisposable dono different responsibilities handle karte hain.

---

## Q12 : What is the Importance of CTS?

### Concept

- CTS ka full form Common Type System hai.
- CTS .NET ka common type system define karta hai.
- .NET mein multiple programming languages use hoti hain, jaise C#, VB.NET aur F#.
- Har language mein data types likhne ka syntax different ho sakta hai.
- CTS define karta hai ki .NET mein types kaise declare, represent aur use kiye jaate hain.
- Isse different .NET languages ke beech type compatibility aur interoperability possible hoti hai.

### Example

- C# mein hum `int` use karte hain.
- VB.NET mein hum `Integer` use karte hain.
- Dono ka underlying .NET type `System.Int32` hota hai.

```csharp
int age = 25;
```

```vb
Dim age As Integer = 25
```

- Dono languages mein underlying type same hone ki wajah se compatible .NET components data ko understand kar sakte hain.

### Importance of CTS

1. **Language Interoperability**
    - Different .NET languages ke components ek dusre ke saath work kar sakte hain.

2. **Common Type Definitions**
    - Different languages ke data types ko common rules ke according define karta hai.

3. **Type Safety**
    - Type compatibility aur valid type operations ke rules define karta hai.

4. **Code Reusability**
    - Different languages mein developed libraries ko compatible .NET applications mein use kar sakte hain.

### Important Points

- CTS ka full form Common Type System hai.
- C# ka `int` aur VB.NET ka `Integer`, `System.Int32` ko represent karte hain.
- CTS Value Types aur Reference Types ke rules define karta hai.
- CLS, CTS ke rules ka ek compatible subset define karta hai.

---

## Q13 : Explain CLS?

### Concept

- CLS ka full form Common Language Specification hai.
- .NET mein multiple programming languages available hain.
- Har language ke kuch features aur rules different ho sakte hain.
- CLS common rules ka ek set hai jo define karta hai ki .NET languages ke beech interoperability ke liye public APIs mein kaunse features use karne chahiye.
- Agar hum CLS-compliant library banate hain, toh different CLS-compliant .NET languages us library ko easily consume kar sakti hain.

### Example

- C# mein `uint` (Unsigned Integer) available hai.
- Lekin har .NET language mein unsigned integer ko same way support karna zaroori nahi hai.
- Isi tarah C# case-sensitive hai, jabki VB.NET case-insensitive hai.
- Isliye agar hum cross-language compatible public library develop kar rahe hain, toh CLS rules follow karna useful hai.

### Why Do We Need CLS?

1. **Language Interoperability**
    - Different .NET languages ke beech compatibility improve karta hai.

2. **Common Public API**
    - Library developers ko common language-compatible features use karne mein help karta hai.

3. **Code Reusability**
    - C# mein developed library ko VB.NET ya other CLS-compatible languages mein use karna easier hota hai.

### Important Points

- CLS ka full form Common Language Specification hai.
- CLS, CTS ka subset hai.
- CTS .NET ke types aur type rules define karta hai.
- CLS interoperability ke liye common language rules define karta hai.
- CLS compliance particularly public APIs aur libraries ke liye important hai.
- CLS compliance ka matlab ye nahi ki library ka har internal implementation detail har language mein identical hoga.

---

## Q14 : Difference Between Stack vs Heap?

### 1. Stack

- Stack memory method calls aur method execution se related data store karne ke liye use hoti hai.
- Ismein method parameters, local variables aur references jaise data ho sakte hain.
- Stack LIFO (Last In, First Out) principle follow karta hai.
- Har thread ka generally apna separate Stack hota hai.
- Method execution complete hone par us method ka stack frame unwind ho jaata hai.
- Stack allocation aur access generally fast hota hai.

### 2. Heap

- Heap memory dynamically allocated objects ke liye use hoti hai.
- C# mein reference type objects generally Managed Heap par allocate hote hain.
- Examples:
    - Class Objects
    - Arrays
    - Strings
    - Delegates
- Managed Heap ki memory ko Garbage Collector manage karta hai.
- Heap par objects ka lifetime kisi single method ke execution se necessarily tied nahi hota.
- Multiple threads same heap objects ko access kar sakte hain, isliye synchronization ki requirement ho sakti hai.

### Main Difference

| Stack | Heap |
|---|---|
| Method execution se related data store karta hai. | Dynamically allocated objects store karta hai. |
| LIFO principle follow karta hai. | LIFO structure follow nahi karta. |
| Har thread ka generally separate stack hota hai. | Managed heap process ke threads ke beech shared hota hai. |
| Method return hone par stack frame unwind hota hai. | Objects GC ke through reclaim hote hain, jab eligible hon. |
| Generally fast allocation. | Allocation aur management comparatively complex ho sakte hain. |

### Important Points

- Value Types always Stack par store nahi hote.
- Reference Types ka reference local variable Stack par ho sakta hai, jabki referenced object Heap par hota hai.
- Class ke andar declared value type field, containing object ke saath store hoti hai.
- Value type array ke elements array ke storage ke andar hote hain.
- Actual memory placement runtime implementation aur execution context par depend karta hai.
- Stack aur Heap ka difference sirf Value Types aur Reference Types ke basis par explain karna technically incorrect hai.

---

## Q15 : What are Value Types and Reference Types?

### 1. Value Types

- Value Type variables apni value directly hold karte hain.
- Ek Value Type variable ko doosre variable mein assign karne par generally value ki copy create hoti hai.
- Dono variables independent values hold karte hain.
- Ek variable ki value change karne se doosre variable ki value automatically change nahi hoti.
- Value Types mein `null` generally allowed nahi hota, unless Nullable Value Type use karein.

### Examples

- `int`
- `long`
- `double`
- `decimal`
- `bool`
- `char`
- `struct`
- `enum`

### Example

```csharp
int a = 10;

int b = a;

b = 20;

// a = 10
// b = 20
```

### 2. Reference Types

- Reference Type variables kisi object ka reference hold karte hain.
- Actual object generally Managed Heap par allocate hota hai.
- Ek reference variable ko doosre mein assign karne par reference copy hota hai.
- Dono variables same object ko refer kar sakte hain.
- Ek variable ke through object modify karne par doosre reference ke through bhi updated value visible hoti hai.
- Reference Types generally `null` hold kar sakte hain.

### Examples

- `class`
- `string`
- `array`
- `interface`
- `delegate`
- `object`

### Example

```csharp
class Client
{
    public int Balance;
}

Client c1 = new Client();

c1.Balance = 1000;

Client c2 = c1;

c2.Balance = 5000;

// c1.Balance = 5000
// c2.Balance = 5000
```

### Main Difference

| Value Types | Reference Types |
|---|---|
| Value directly hold karte hain. | Object ka reference hold karte hain. |
| Assignment generally value copy karta hai. | Assignment generally reference copy karta hai. |
| Independent copies hoti hain. | Multiple references same object point kar sakte hain. |
| Non-nullable by default. | Null allowed by default. |
| Examples: int, bool, struct. | Examples: class, array, string. |

### Important Points

- Value Types generally `System.ValueType` se derive karte hain, except enum ka inheritance structure special hota hai.
- Reference Types mein Classes, Arrays, Delegates aur Interfaces included hain.
- `string` Reference Type hai, lekin immutable hai.
- Struct ek Value Type hai.
- Class ek Reference Type hai.
- Value Type ko class ke field ke roop mein declare karne par wo containing object ke storage ka part hota hai.
- Reference Type ka reference copy karne ka matlab object ki copy create karna nahi hota.

---

## Q16 : Explain Boxing and Unboxing?

### 1. Boxing

- Boxing ka matlab hai Value Type ko `object` ya kisi compatible Interface Type mein convert karna.
- Boxing ke time runtime ek boxed object create karta hai.
- Value Type ki value us boxed object mein copy hoti hai.
- Boxed object generally Managed Heap par allocate hota hai.

### Example

```csharp
int num = 32;

object obj = num; // Boxing
```

### Explanation

- `num` ek Value Type variable hai.
- `object` ek Reference Type hai.
- Jab `num` ko `object` mein assign kiya jaata hai, toh boxing hoti hai.
- Boxed object mein integer value ki copy store hoti hai.

### 2. Unboxing

- Unboxing ka matlab hai boxed object se original Value Type ki value extract karna.
- Unboxing ke time explicit cast required hota hai.
- Target Value Type boxed value ke actual type se match hona chahiye.

### Example

```csharp
object obj = 32; // Boxing

int unboxedNum = (int)obj; // Unboxing
```

### Explanation

- `obj` ke andar boxed `int` value hai.
- `(int)obj` ke through value extract hoti hai.
- `unboxedNum` ko independent integer value milti hai.

### Important Points

- Boxing: Value Type to Reference Type.
- Unboxing: Boxed Object to Original Value Type.
- Unboxing mein correct type cast required hota hai.
- Wrong Value Type mein unbox karne par `InvalidCastException` aa sakta hai.
- Boxing generally allocation aur additional memory overhead create kar sakti hai.

---

## Q17 : What are the Consequences of Boxing and Unboxing?

1. **Additional Memory Allocation**
    - Boxing ke time boxed object create hota hai.
    - Isse additional memory allocation hoti hai.

2. **Garbage Collection Pressure**
    - Boxing se created temporary objects baad mein unreachable ho sakte hain.
    - In objects ko reclaim karne ke liye GC ko work karna pad sakta hai.

3. **CPU Overhead**
    - Boxing aur Unboxing ke conversion operations additional processing introduce kar sakte hain.
    - High-frequency operations mein performance impact ho sakta hai.

4. **Runtime Exception Possibility**
    - Agar incorrect type ko unbox karne ki koshish karte hain, toh `InvalidCastException` aa sakta hai.

### Example

```csharp
object obj = 100;

// Correct
int number = (int)obj;

// Incorrect
long value = (long)obj; // InvalidCastException
```

### How to Avoid Unnecessary Boxing?

- Generic Collections use karo.
- `ArrayList` ki jagah `List<int>` use karo.
- Generic Methods aur Generic Interfaces prefer karo.
- Value Types ko unnecessarily `object` mein convert mat karo.

---

## Q18 : Explain Casting, Implicit Casting and Explicit Casting?

### Casting

- Casting ka matlab ek data type ki value ko doosre data type mein convert karna hai.
- C# mein type conversion Implicit aur Explicit dono ways se ho sakti hai.

### 1. Implicit Casting (Automatic Conversion)

- Implicit Casting mein compiler automatically ek compatible type ko doosre type mein convert kar deta hai.
- Generally widening conversions mein use hota hai.
- Ismein explicit cast operator likhne ki requirement nahi hoti.
- Lekin har widening conversion mathematically exact ho, ye guaranteed nahi hai. Example: `long` se `double` mein large values ki precision lose ho sakti hai.

### Example

```csharp
int num = 100;

long value = num;
```

### Explanation

- `int` ko `long` mein convert kiya ja raha hai.
- `long` ka range `int` se larger hai.
- Isliye ye conversion implicitly allowed hai.

### 2. Explicit Casting (Manual Conversion)

- Explicit Casting mein developer manually cast operator use karta hai.
- Generally narrowing ya potentially lossy conversions ke liye use hota hai.
- Ismein data loss ya overflow ka risk ho sakta hai.

### Example

```csharp
double price = 99.95;

int num = (int)price;
```

### Output

```text
99
```

### Explanation

- `double` decimal values store kar sakta hai.
- `int` fractional part store nahi kar sakta.
- Isliye conversion ke time decimal portion truncate ho jaata hai.

### Important Points

- Implicit conversion compiler automatically perform karta hai.
- Explicit conversion mein cast operator ya conversion method use karte hain.
- Explicit casting ka matlab conversion hamesha successful hoga, aisa nahi hai.
- `Convert`, `Parse` aur `TryParse` bhi type conversion ke useful methods hain.

---

## Q19 : What Can Happen During Explicit Casting?

### 1. Data Loss

- Jab larger range ya precision wale data type ko smaller type mein convert karte hain, toh data loss ho sakta hai.

Example:

```csharp
double price = 99.95;

int number = (int)price;

// number = 99
```

- Decimal portion truncate ho jaata hai.

### 2. Arithmetic Overflow

- Jab value target data type ki allowed range se bahar hoti hai, toh overflow ho sakta hai.
- Unchecked numeric conversion mein result wrap ya truncate ho sakta hai, depending on conversion.
- Checked context mein overflow hone par `OverflowException` throw ho sakta hai.

Example:

```csharp
int number = 300;

byte result = unchecked((byte)number);

// result = 44
```

- `byte` ki range 0 se 255 hoti hai.
- Unchecked conversion mein 300 ka result 44 hota hai.

Checked Example:

```csharp
int number = 300;

byte result = checked((byte)number);
// OverflowException
```

### 3. InvalidCastException

- Jab incompatible Reference Types ko directly cast karne ki koshish karte hain, toh runtime `InvalidCastException` throw kar sakta hai.

Example:

```csharp
object text = "Hello";

int number = (int)text;

// InvalidCastException
```

### 4. Null-Related Casting Issues

- Nullable Value Types aur Reference Types ki casting ke rules different hote hain.
- Null ko non-nullable Value Type mein directly convert karne par exception aa sakta hai.
- Safe conversion ke liye nullable types aur appropriate checks use karne chahiye.

### Important Points

- Explicit casting mein data loss ho sakta hai.
- Numeric overflow `checked` aur `unchecked` context par depend karta hai.
- Reference Type casting fail hone par `InvalidCastException` aa sakta hai.
- Safe conversion ke liye `as`, `is`, `TryParse()` aur nullable types useful hain.

---

## Q20 : Differentiate Between Array and ArrayList?

### 1. Array

- Array ek collection hai jo same data type ke multiple elements store karta hai.
- Array ka size create hone ke baad fixed hota hai.
- Array Type-Safe hota hai.
- Array mein elements index ke through access hote hain.
- Array Value Types aur Reference Types dono store kar sakta hai.
- Array mein Value Types store karne par unnecessary Boxing ki requirement nahi hoti.

### Example

```csharp
int[] numbers = { 10, 20, 30 };

numbers[0] = 50;
```

### 2. ArrayList

- ArrayList ek non-generic collection hai.
- Ye `System.Collections` namespace mein available hai.
- ArrayList different types ke objects store kar sakta hai.
- Iska size dynamically increase ya decrease ho sakta hai.
- ArrayList internally elements ko `object` references ke roop mein handle karta hai.
- Value Types ko ArrayList mein add karne par Boxing hoti hai.
- Elements retrieve karte waqt Unboxing ya Casting ki requirement ho sakti hai.

### Example

```csharp
ArrayList list = new ArrayList();

list.Add(10);
list.Add("Hello");
list.Add(true);

int number = (int)list[0];
```

### Main Difference

| Array | ArrayList |
|---|---|
| Fixed size. | Dynamic size. |
| Generic type-specific storage. | Non-generic collection. |
| Type-Safe. | Compile-time type safety nahi. |
| Different types mix nahi kar sakte in a typed array. | Different object types store kar sakta hai. |
| Value Types par boxing required nahi. | Value Types ko add karne par boxing hoti hai. |
| Index-based access. | Index-based access. |

### Important Points

- Array ka size fixed hota hai.
- ArrayList dynamically grow/shrink ho sakta hai.
- ArrayList non-generic hai.
- Modern C# applications mein generally `List<T>` prefer ki jaati hai.
- ArrayList legacy applications mein mil sakta hai.

---

## Q21 : Whose Performance Is Better – Array or ArrayList?

### Answer

- Generally Array ki performance ArrayList se better hoti hai, especially jab Value Types store aur access kar rahe hon.
- Array strongly typed hota hai aur usmein boxing/unboxing overhead nahi hota.
- ArrayList non-generic hai aur elements ko `object` ke roop mein handle karta hai.
- Value Types ke case mein ArrayList boxing aur unboxing overhead introduce karta hai.

### Why Is Array Faster?

1. **No Boxing / Unboxing**
    - Array mein `int` jaise Value Types directly store kar sakte hain.
    - ArrayList mein Value Types ko add karne par boxing hoti hai.

2. **Type Safety**
    - Array compile-time type checking provide karta hai.
    - ArrayList mein runtime casting required ho sakti hai.

3. **Memory Efficiency**
    - Value Types ke liye ArrayList additional boxed objects create kar sakta hai.
    - Array generally more memory-efficient ho sakta hai.

4. **Fixed Size**
    - Array ka size fixed hota hai, isliye resizing overhead nahi hota.
    - ArrayList ko capacity increase karni pad sakti hai.

### Important Point

- Har situation mein Array faster hoga, ye guarantee nahi hai.
- Performance access pattern, data type aur operations par depend karti hai.
- Agar dynamic collection required hai, toh modern C# mein `List<T>` generally better choice hai.

---

## Q22 : What Are Generic Collections?

### Concept

- Generic Collections aisi collections hoti hain jo specific data type ke elements store karti hain.
- Generics ke through hum collection ka data type define kar sakte hain.
- Isse Type Safety milti hai aur unnecessary Boxing/Unboxing avoid hoti hai.
- Generic Collections generally `System.Collections.Generic` namespace mein available hoti hain.

### Example

```csharp
List<int> numbers = new List<int>();

numbers.Add(10);
numbers.Add(20);
numbers.Add(30);

// numbers.Add("Hello"); // Compile-time error
```

### Explanation

- `List<int>` ka matlab hai ki collection sirf integer values store karegi.
- Agar hum String ya Boolean add karne ki koshish karenge, toh compiler error dega.
- Isse incorrect data collection mein add hone se prevent hota hai.

### Common Generic Collections

#### 1. List<T>

- Dynamic-size collection hai.
- Elements index ke through access kar sakte hain.
- Example: `List<int>`.

#### 2. Dictionary<TKey, TValue>

- Key-Value pairs store karta hai.
- Har key unique hoti hai.
- Example: `Dictionary<int, string>`.

#### 3. HashSet<T>

- Unique elements store karta hai.
- Duplicate elements add nahi hote.
- Example: `HashSet<int>`.

#### 4. Queue<T>

- FIFO (First In, First Out) principle follow karta hai.
- Example: Order Processing Queue.

#### 5. Stack<T>

- LIFO (Last In, First Out) principle follow karta hai.
- Example: Undo Operations.

### Benefits of Generic Collections

1. **Type Safety**
    - Specific data type ke elements hi store kar sakte hain.

2. **No Unnecessary Boxing**
    - Value Types ke liye object boxing overhead avoid hota hai.

3. **Performance**
    - Type-specific operations aur storage se performance improve ho sakti hai.

4. **Code Reusability**
    - Same generic collection different data types ke saath use kar sakte hain.

5. **Compile-Time Checking**
    - Invalid data types add karne par compiler error deta hai.

---

## Q23 : What Are Threads (Multithreading)?

### Thread

- Thread ek Process ke andar execution ka smallest schedulable unit hota hai, as managed by the operating system.
- Ek process ke andar multiple threads ho sakte hain.
- Har thread apna execution path maintain karta hai.
- Har thread ka generally apna Stack hota hai.
- Process ke threads Heap aur other process resources share kar sakte hain.

### Multithreading

- Multithreading ka matlab ek application ke andar multiple threads ka use karke multiple execution paths manage karna hai.
- Isse different tasks concurrently execute ho sakte hain.
- Multi-core CPU par threads parallel bhi execute ho sakte hain.

### Example

Trading Application mein:

- Thread 1: Market Data Receive karna.
- Thread 2: Order Processing.
- Thread 3: Risk Calculation.
- Thread 4: Logging.

Ye activities concurrently execute ho sakti hain.

### Benefits of Multithreading

1. **Concurrency**
    - Multiple tasks progress kar sakte hain.

2. **Responsiveness**
    - UI applications mein long-running work ko background par execute kar sakte hain.

3. **CPU Utilization**
    - Multi-core systems par suitable workloads parallel execute ho sakte hain.

4. **Background Processing**
    - Logging, data processing aur background operations manage kar sakte hain.

### Challenges of Multithreading

1. Race Conditions
2. Deadlocks
3. Thread Synchronization
4. Shared Data Inconsistency
5. Context Switching Overhead

### Important Points

- Har thread ka generally apna Stack hota hai.
- Threads same process ke Heap objects share kar sakte hain.
- Shared data ko safely access karne ke liye synchronization required ho sakti hai.
- Multithreading automatically application ko faster nahi banati.
- Threads aur Tasks same concept nahi hain.

---

## Q24 : How Are Threads Different From TPL?

### Thread

- Thread execution ka basic unit hai.
- C# mein `System.Threading.Thread` ke through dedicated thread create aur manage kar sakte hain.
- Developer ko thread lifecycle aur synchronization manage karne ki responsibility hoti hai.
- Threads relatively expensive resources hain.

### TPL (Task Parallel Library)

- TPL ka full form Task Parallel Library hai.
- Ye .NET ki library hai jo Task-based asynchronous aur parallel programming simplify karti hai.
- Ismein `Task` aur `Task<T>` use kiye jaate hain.
- TPL generally ThreadPool threads ka use karti hai for CPU-bound work.
- TPL scheduling aur task management ko simplify karti hai.
- `async` aur `await` commonly Task-based asynchronous programming ke saath use hote hain.

### Main Difference

| Thread | TPL |
|---|---|
| Execution thread represent karta hai. | Task-based programming abstraction provide karti hai. |
| Manual thread creation possible hai. | Task scheduling generally runtime/library manage karti hai. |
| Dedicated thread use ho sakta hai. | ThreadPool use kar sakti hai. |
| Thread lifecycle manage karna padta hai. | Task completion aur continuation manage karna easier hota hai. |
| Lower-level control provide karta hai. | Higher-level abstraction provide karta hai. |

### Example: Thread

```csharp
Thread thread = new Thread(() =>
{
    Console.WriteLine("Working on Thread");
});

thread.Start();
```

### Example: Task

```csharp
Task task = Task.Run(() =>
{
    Console.WriteLine("Working on Task");
});

await task;
```

### Important Points

- Task aur Thread same nahi hain.
- Har Task ka apna dedicated Thread hona necessary nahi hai.
- CPU-bound work ke liye `Task.Run()` useful ho sakta hai.
- I/O-bound work ke liye naturally asynchronous APIs prefer karni chahiye.
- `async/await` ka matlab automatically new thread create hona nahi hai.
- TPL parallel loops aur data parallelism ke liye bhi features provide karti hai.

---

## Q25 : How Do We Handle Exceptions in C# (try/catch)?

### Concept

- Exception ek runtime error ya unexpected condition ko represent karta hai jo normal program execution ko interrupt kar sakti hai.
- C# mein exceptions handle karne ke liye `try`, `catch` aur `finally` blocks use hote hain.
- `try` block mein wo code likhte hain jahan exception occur ho sakti hai.
- `catch` block mein exception ko handle karte hain.

### Syntax

```csharp
try
{
    // Code that may throw an exception
}
catch (Exception ex)
{
    // Handle exception
}
```

### Example

```csharp
try
{
    int a = 10;
    int b = 0;

    int result = a / b;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine("Cannot divide by zero.");
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
```

### Explanation

- `try` block mein division operation execute hota hai.
- Zero se divide karne par `DivideByZeroException` throw hota hai.
- Matching `catch` block exception handle karta hai.
- Agar koi specific catch match nahi hota, toh compatible general catch handle kar sakta hai.

### Important Points

- Specific Exception ko general Exception se pehle catch karna chahiye.
- `catch (Exception)` ko unnecessarily use karke errors silently ignore nahi karne chahiye.
- Exception handling ka purpose errors ko properly handle ya meaningful way mein propagate karna hai.
- Exception ko rethrow karna ho toh `throw;` use karo, `throw ex;` nahi, kyunki `throw;` original stack trace preserve karta hai.

---

## Q26 : What Is the Need of finally?

### Concept

- `finally` C# ka exception handling block hai.
- Iska main purpose cleanup code execute karna hai.
- `finally` block generally execute hota hai, chahe exception occur ho ya na ho.
- Ismein resources cleanup, connections close aur other cleanup operations perform kar sakte hain.

### Example

```csharp
try
{
    Console.WriteLine("Try Block");

    int result = 10 / 0;
}
catch (DivideByZeroException)
{
    Console.WriteLine("Exception Handled");
}
finally
{
    Console.WriteLine("Finally Block");
}
```

### Output

```text
Try Block
Exception Handled
Finally Block
```

### Importance of finally

1. **Resource Cleanup**
    - File handles aur other resources cleanup karne mein help karta hai.

2. **Database Connections**
    - Database connection cleanup ke liye use kiya ja sakta hai.

3. **Guaranteed Cleanup in Normal Exception Flow**
    - Exception occur hone ke baad bhi cleanup code execute hota hai.

4. **Code Reliability**
    - Cleanup logic ko ek common location par maintain kar sakte hain.

### Important Points

- `finally` block normally execute hota hai, chahe exception aaye ya na aaye.
- Process termination, power failure ya abnormal runtime termination jaise cases mein execution guaranteed nahi hota.
- `using` statement / declaration disposable resources ke cleanup ke liye generally preferred hai.
- `finally` block optional hota hai.

---

## Q27 : Why Do We Need the out Keyword?

### Concept

- `out` C# ka parameter modifier hai.
- Iska use method ke through caller ko additional output value return karne ke liye hota hai.
- Normal method ek value return karta hai, lekin `out` ke through multiple values return kar sakte hain.
- Method ke andar `out` parameter ko return hone se pehle definitely assign karna mandatory hai.
- Caller ko `out` argument pass karte waqt pehle initialize karna mandatory nahi hota.

### Example

```csharp
void GetUserDetails(out int id, out string name)
{
    id = 101;
    name = "Amit";
}

GetUserDetails(out int userId, out string userName);
```

### Explanation

- Method `GetUserDetails()` do output values return karta hai.
- `id` aur `name` ko method ke andar assign kiya gaya hai.
- Caller dono values receive kar sakta hai.

### Practical Example: TryParse()

```csharp
string input = "123";

bool success = int.TryParse(input, out int number);
```

- `TryParse()` conversion successful hone par `true` return karta hai.
- Converted value `number` mein store hoti hai.
- Conversion fail hone par `false` return hota hai.

### Important Points

- `out` multiple values return karne mein useful hai.
- `out` parameter method ke andar definitely assign hona chahiye.
- Caller ko variable pehle initialize karne ki requirement nahi hai.
- `out` ka common example `TryParse()` hai.
- `ref` aur `out` dono reference-like parameter passing behaviour provide karte hain, lekin initialization rules different hain.

---

## Q28 : What Is the Need of Delegates?

### Concept

- Delegate C# mein ek Type-Safe Reference Type hai.
- Ye kisi particular method signature ko match karne wale methods ka reference hold kar sakta hai.
- Iske through methods ko parameters ke roop mein pass kar sakte hain.
- Delegates Callback Mechanism aur Event Handling implement karne mein useful hote hain.
- Ek Delegate multiple methods ko reference kar sakta hai, jise Multicast Delegate kehte hain.

### Example

```csharp
delegate void Notification(string message);

class Program
{
    static void SendMessage(string message)
    {
        Console.WriteLine(message);
    }

    static void Main()
    {
        Notification notify = SendMessage;

        notify("Order Placed Successfully");
    }
}
```

### Explanation

- `Notification` ek Delegate Type hai.
- Ye aise methods ko reference kar sakta hai jo `void` return karte hain aur `string` parameter accept karte hain.
- `SendMessage()` is signature ko match karta hai.
- Delegate ke through hum `SendMessage()` execute kar sakte hain.

### Why Do We Need Delegates?

1. **Method as Parameter**
    - Methods ko doosre methods mein pass kar sakte hain.

2. **Callback Mechanism**
    - Ek method ka execution complete hone par doosra method call kar sakte hain.

3. **Event Handling**
    - Events ke through subscribers ko notify karne mein delegates use hote hain.

4. **Loose Coupling**
    - Caller ko specific implementation ka direct dependency rakhne ki zaroorat nahi hoti.

5. **Multicast Delegates**
    - Ek delegate multiple methods ko invoke kar sakta hai.

### Common Built-in Delegates

- `Action<T>`: Void return karne wale methods ke liye.
- `Func<T>`: Value return karne wale methods ke liye.
- `Predicate<T>`: Boolean return karne wale methods ke liye.

---

## Q29 : What Are Events?

### Concept

- Events C# mein ek notification mechanism hain.
- Events ka use ek class (Publisher) ke through doosri classes (Subscribers) ko notify karne ke liye hota hai.
- Events delegates ke upar based hote hain.
- Jab Publisher koi particular action perform karta hai, toh wo event raise kar sakta hai.
- Subscribers us event ko handle kar sakte hain.

### Important Components

1. **Publisher**
    - Wo class jo event declare aur raise karti hai.

2. **Subscriber**
    - Wo class ya method jo event ko subscribe karti hai.

3. **Event Handler**
    - Wo method jo event trigger hone par execute hota hai.

### Example

```csharp
class Order
{
    public event Action<string> OrderPlaced;

    public void PlaceOrder()
    {
        Console.WriteLine("Order Placed");

        OrderPlaced?.Invoke("Order Successfully Placed");
    }
}

class Program
{
    static void Main()
    {
        Order order = new Order();

        order.OrderPlaced += message =>
        {
            Console.WriteLine(message);
        };

        order.PlaceOrder();
    }
}
```

### Explanation

- `Order` class Publisher hai.
- `OrderPlaced` event declare kiya gaya hai.
- Main method mein event subscribe kiya gaya hai.
- Jab `PlaceOrder()` execute hota hai, event raise hota hai.
- Subscriber ka event handler execute ho jaata hai.

### Why Do We Need Events?

1. **Notification Mechanism**
    - Ek class doosri classes ko notify kar sakti hai.

2. **Loose Coupling**
    - Publisher ko subscribers ki internal implementation jaanne ki zaroorat nahi hoti.

3. **Multiple Subscribers**
    - Ek event ko multiple subscribers handle kar sakte hain.

4. **Event-Driven Programming**
    - UI applications, order processing aur notification systems mein useful hai.

### Important Points

- Delegates methods ka reference hold karte hain.
- Events delegate-based notification mechanism provide karte hain.
- Event ka use Publisher-Subscriber pattern implement karne mein hota hai.
- Event subscribers ko `+=` se add aur `-=` se remove kar sakte hain.
- Event declaration external code ko generally event raise karne ki permission nahi deti; event ko raise karne ka control declaring type ke paas hota hai.

---

## Q30 : Difference Between Abstract Class and Interface?

### 1. Abstract Class

- Abstract Class ek aisi class hai jise directly instantiate nahi kar sakte.
- Iska use common functionality aur common state ko related derived classes mein share karne ke liye hota hai.
- Abstract Class mein abstract aur non-abstract dono methods ho sakte hain.
- Ismein fields, constructors, properties aur methods declare kar sakte hain.
- Derived class ko abstract methods implement karne padte hain, unless derived class bhi abstract ho.
- C# mein ek class sirf ek base class inherit kar sakti hai.

### 2. Interface

- Interface ek contract define karta hai jo implementing class ko follow karna hota hai.
- Iska use different classes ke beech common behaviour define karne ke liye hota hai.
- Ek class multiple interfaces implement kar sakti hai.
- Interface mein method signatures, properties, events aur indexers define kar sakte hain.
- Modern C# mein interfaces default implementations, static members aur other supported members bhi provide kar sakte hain.
- Interface generally object instance state store karne ke liye instance fields provide nahi karta.

### Main Difference

| Abstract Class | Interface |
|---|---|
| Common base class provide karti hai. | Behavioural contract define karta hai. |
| Abstract aur implemented methods dono ho sakte hain. | Abstract members aur supported default implementations ho sakte hain. |
| Instance fields declare kar sakte hain. | Instance fields declare nahi kar sakte. |
| Constructors ho sakte hain. | Instance constructors nahi hote. |
| Class sirf ek base class inherit kar sakti hai. | Class multiple interfaces implement kar sakti hai. |
| Shared state aur implementation ke liye useful. | Common capabilities define karne ke liye useful. |

### Example: Abstract Class

```csharp
abstract class TradingAccount
{
    public decimal Balance { get; set; }

    public void ShowBalance()
    {
        Console.WriteLine(Balance);
    }

    public abstract void CalculateMargin();
}

class EquityAccount : TradingAccount
{
    public override void CalculateMargin()
    {
        Console.WriteLine("Equity Margin Calculated");
    }
}
```

### Example: Interface

```csharp
interface IOrderProcessor
{
    void PlaceOrder();
    void CancelOrder();
}

class EquityOrderProcessor : IOrderProcessor
{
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

### When Should We Use Abstract Class?

- Jab related classes ke beech common fields aur common implementation share karni ho.
- Jab base class common state maintain karti ho.
- Jab derived classes ko common base behaviour provide karna ho.

### When Should We Use Interface?

- Jab different classes ko common contract follow karwana ho.
- Jab multiple unrelated classes mein common capability implement karni ho.
- Jab loose coupling aur dependency injection support karna ho.
- Jab ek class ko multiple contracts implement karne hon.

### Trading System Example

- `TradingAccount` ek Abstract Class ho sakti hai jismein common Balance aur Margin-related functionality ho.
- `IOrderProcessor` ek Interface ho sakta hai jo different Order Processors ko `PlaceOrder()` aur `CancelOrder()` methods implement karne ka contract de.

### Important Points

- Abstract Class directly instantiate nahi hoti.
- Interface ko directly instantiate nahi kar sakte.
- C# class multiple interfaces implement kar sakti hai.
- C# class multiple classes inherit nahi kar sakti.
- Abstract Class common state aur implementation share karne ke liye useful hai.
- Interface common contract aur capabilities define karne ke liye useful hai.
- Modern C# interfaces mein default implementations possible hain, isliye interface ko sirf abstract method declarations tak limited nahi samajhna chahiye.

# Part 2 - Questions on Delegates, Event and Delegates vs Events.
## 1. What is a Delegate?

### Concept Clear Karo

Delegate C# mein ek **type-safe method reference** hota hai. Iska use kisi method ka reference store karne aur us method ko indirectly call karne ke liye hota hai.

Simple words mein, Delegate ek aisa variable hai jo kisi method ko point kar sakta hai.

**Real-Life Example:**

Suppose tum restaurant mein ho:

- Tum waiter ko order dete ho.
- Waiter tumhara order chef tak pahunchata hai.
- Chef food prepare karta hai.
- Waiter tumhe food deliver karta hai.

Waiter ek mediator ki tarah kaam karta hai. Similarly, Delegate bhi method ko reference karke zarurat padne par execute karwata hai.

### Definition & Real-World Usage

**Definition:**

A delegate is a type-safe reference to a method. It defines the method signature, including its return type and parameters, that the referenced method must follow.

**Simple Hinglish:**

Delegate ek reference type hai jo aise method ka reference hold kar sakta hai jiski signature delegate ke return type aur parameters se match karti ho.

**Important Points:**

- Delegate method ka reference store karta hai, method ka actual code nahi.
- Delegate type-safe hota hai.
- Delegate ke through method ko indirectly call kar sakte hain.
- Ek delegate multiple methods ko reference kar sakta hai (Multicast Delegate).
- Delegates ka use Events, Callbacks aur asynchronous programming mein hota hai.

### Real-World Backend Project Perspective

Suppose tum E-commerce application develop kar rahe ho. Kisi method ko payment processing complete hone ke baad execute hone wala callback pass karna ho, toh delegate useful ho sakta hai.

For example, payment complete hone par order confirmation method ko callback ke form mein pass kiya ja sakta hai.

---

## 2. How to Create a Delegate?

### Concept Clear Karo

C# mein delegate create karne ke liye `delegate` keyword use hota hai.

**Syntax:**

```csharp
access_modifier delegate return_type DelegateName(parameters);
```

### Example

```csharp
using System;

public delegate void MyDelegate();

class Program
{
    static void SayHello()
    {
        Console.WriteLine("Hello World!");
    }

    static void Main()
    {
        // Creating delegate instance
        MyDelegate obj = SayHello;

        // Invoking delegate
        obj();
    }
}
```

**Output:**

```text
Hello World!
```

### Step-by-Step Explanation

1. `public delegate void MyDelegate();`
   - Humne MyDelegate naam ka delegate create kiya.
   - Iska return type `void` hai aur koi parameter nahi hai.

2. `static void SayHello()`
   - Ye normal method hai.
   - Iski signature delegate ke saath match karti hai.

3. `MyDelegate obj = SayHello;`
   - Delegate ka instance create kiya.
   - Ab `obj`, `SayHello` method ko reference karta hai.

4. `obj();`
   - Delegate invoke hota hai aur `SayHello` method execute hota hai.

### Delegate Signature Example

Delegate aur method ki signature match honi chahiye.

```csharp
using System;

public delegate int Calculate(int a, int b);

class Program
{
    static int Add(int a, int b)
    {
        return a + b;
    }

    static void Main()
    {
        Calculate obj = Add;

        int result = obj(10, 20);

        Console.WriteLine(result);
    }
}
```

**Output:**

```text
30
```

Yahan delegate aur method dono ka return type `int` hai aur parameters `(int, int)` hain, isliye signature match karti hai.

### Real-World Backend Project Perspective

Delegates callbacks, custom validation logic, filtering logic aur methods ko parameters ke form mein pass karne ke kaam aate hain.

C# mein `Action`, `Func` aur `Predicate` built-in generic delegate types hain. Inka use karke har baar custom delegate declare karna zaroori nahi hota.

---

## 3. What is a Multicast Delegate?

### Concept Clear Karo

Multicast Delegate C# ka aisa delegate hota hai jo **ek se zyada methods ko reference kar sakta hai aur unhe ek hi invocation ke through execute kar sakta hai.**

Simple words mein, ek delegate multiple methods ki invocation list maintain kar sakta hai.

**Real-Life Example:**

Suppose tum E-commerce application mein order place karte ho. Order successfully place hone ke baad:

1. Customer ko email notification send karna.
2. Inventory update karna.
3. Admin ko notification send karna.

Ek hi delegate invocation ke through ye multiple methods execute karwaye ja sakte hain.

### Definition & Real-World Usage

**Definition:**

A Multicast Delegate is a delegate that holds references to multiple methods and invokes those methods sequentially when the delegate is called.

**Important Points:**

- Multiple methods add karne ke liye `+=` operator use hota hai.
- Methods remove karne ke liye `-=` operator use hota hai.
- Methods invocation list ke order mein execute hote hain.
- `void` return type wale multicast delegates common hain.
- Agar kisi method se unhandled exception throw hoti hai, toh invocation ruk sakta hai aur baad ke methods execute nahi honge.

### Working of Multicast Delegate

```csharp
using System;

public delegate void MyDelegate();

class Program
{
    static void SendEmail()
    {
        Console.WriteLine("Email Sent");
    }

    static void SendSMS()
    {
        Console.WriteLine("SMS Sent");
    }

    static void UpdateDatabase()
    {
        Console.WriteLine("Database Updated");
    }

    static void Main()
    {
        MyDelegate obj = SendEmail;

        obj += SendSMS;
        obj += UpdateDatabase;

        obj();
    }
}
```

**Output:**

```text
Email Sent
SMS Sent
Database Updated
```

**Step-by-Step Explanation:**

1. `MyDelegate obj = SendEmail;`
   - Delegate initially SendEmail method ko reference karta hai.

2. `obj += SendSMS;`
   - SendSMS method invocation list mein add ho jata hai.

3. `obj += UpdateDatabase;`
   - UpdateDatabase method bhi invocation list mein add ho jata hai.

4. `obj();`
   - Delegate invoke hota hai aur list ke methods sequentially execute hote hain.

**Invocation List:**

```text
MyDelegate
    |
    |---- SendEmail()
    |
    |---- SendSMS()
    |
    |---- UpdateDatabase()
```

### How to Remove a Method?

```csharp
using System;

public delegate void MyDelegate();

class Program
{
    static void Method1()
    {
        Console.WriteLine("Method 1");
    }

    static void Method2()
    {
        Console.WriteLine("Method 2");
    }

    static void Method3()
    {
        Console.WriteLine("Method 3");
    }

    static void Main()
    {
        MyDelegate obj = Method1;

        obj += Method2;
        obj += Method3;

        // Removing Method2
        obj -= Method2;

        obj();
    }
}
```

**Output:**

```text
Method 1
Method 3
```

### Important Interview Points

**Q1. Can a Multicast Delegate hold multiple methods?**

Yes, a Multicast Delegate multiple methods ko apni invocation list mein hold kar sakta hai.

**Q2. Which operators add and remove methods?**

- `+=` : Adds a method.
- `-=` : Removes a method.

**Q3. Can a Multicast Delegate have a return type?**

Yes. Lekin multiple methods return values provide karein, toh normal invocation mein caller ko last executed method ka return value milta hai. Previous return values available nahi rehte.

**Q4. Where are Multicast Delegates used?**

- Event handling.
- Callback mechanisms.
- Multiple notification handlers.
- Multiple methods execute karne ke liye.

---

## 4. What is an Event?

### Concept Clear Karo

Event C# ka ek mechanism hai jo kisi particular action ya occurrence ke hone par doosre objects ko notify karne ki facility provide karta hai.

Simple words mein, Event ka matlab hai kisi action ke hone par interested objects ko inform karna.

**Real-Life Example:**

Suppose tum ek YouTube channel subscribe karte ho.

- Creator ek new video upload karta hai.
- YouTube system subscribers ko identify karta hai.
- Subscribers ko notification send kar di jaati hai.

Yahan:

- New video upload hona = Event.
- Subscribers = Event Subscribers.
- Notification receive karna = Event Handler.

### Definition & Real-World Usage

**Definition:**

An Event is a mechanism in C# that allows an object to notify other objects when something important happens.

**Simple Hinglish:**

Event ek notification mechanism hai jo ek object ko doosre objects ko inform karne ki permission deta hai jab koi particular action perform hota hai.

**Important Points:**

- Events internally Delegates par based hote hain.
- Multiple methods ek hi event ko subscribe kar sakte hain.
- Event ko `event` keyword se declare kiya jata hai.
- Event ko normally declaring class ke andar se raise kiya jata hai.
- Other classes event ko subscribe aur unsubscribe kar sakti hain.

### Real-World Backend Project Perspective

Suppose tum E-commerce application develop kar rahe ho. Jab customer successfully order place karta hai, toh `OrderPlaced` event raise ho sakta hai.

Interested components is event ko subscribe kar sakte hain:

1. Email Notification Handler.
2. Inventory Handler.
3. Admin Notification Handler.
4. Order Confirmation Handler.

Isse publisher ko har subscriber ki implementation details jaanne ki zarurat nahi hoti aur coupling kam karne mein help milti hai.

---

## 5. How to Create an Event?

### Concept Clear Karo

C# mein Event create karne ke liye `event` keyword use hota hai. Event declare karne ke liye delegate type ki zarurat hoti hai.

**Syntax:**

```csharp
public event DelegateName EventName;
```

### Working of Event

Event implement karne ke liye generally ye steps hote hain:

1. Delegate declare karna.
2. Event declare karna.
3. Event subscribe karna.
4. Event raise karna.

### C# Example

```csharp
using System;

// 1. Delegate Declaration
public delegate void OrderHandler();

// Publisher Class
class Order
{
    // 2. Event Declaration
    public event OrderHandler OrderPlaced;

    public void PlaceOrder()
    {
        Console.WriteLine("Order Placed Successfully!");

        // 4. Event Raise
        OrderPlaced?.Invoke();
    }
}

// Subscriber Class
class Notification
{
    public void SendEmail()
    {
        Console.WriteLine("Email Notification Sent!");
    }

    public void SendSMS()
    {
        Console.WriteLine("SMS Notification Sent!");
    }
}

class Program
{
    static void Main()
    {
        Order order = new Order();

        Notification notification = new Notification();

        // 3. Event Subscription
        order.OrderPlaced += notification.SendEmail;
        order.OrderPlaced += notification.SendSMS;

        // Raising Event
        order.PlaceOrder();
    }
}
```

**Output:**

```text
Order Placed Successfully!
Email Notification Sent!
SMS Notification Sent!
```

### Step-by-Step Explanation

**Step 1: Delegate Declaration**

```csharp
public delegate void OrderHandler();
```

Ye define karta hai ki event ko subscribe karne wale methods ki signature kya honi chahiye.

**Step 2: Event Declaration**

```csharp
public event OrderHandler OrderPlaced;
```

`event` keyword se OrderPlaced event declare kiya gaya hai. Ye OrderHandler delegate ko use karta hai.

**Step 3: Event Subscription**

```csharp
order.OrderPlaced += notification.SendEmail;
order.OrderPlaced += notification.SendSMS;
```

SendEmail aur SendSMS methods ko event ke saath subscribe kar diya.

**Step 4: Event Raise**

```csharp
OrderPlaced?.Invoke();
```

- `?.` null-conditional operator hai.
- Agar event ke subscribers hain, toh unke methods invoke honge.
- Agar koi subscriber nahi hai, toh invocation safely skip ho jayega.

### Real-World Backend Project Perspective

| Scenario | Event Example |
|---|---|
| E-commerce | OrderPlaced |
| Payment System | PaymentCompleted |
| Authentication | UserLoggedIn |
| Notification System | NotificationCreated |
| File Processing | FileUploaded |

**Important Note:**

Large backend applications mein Domain Events ka use bhi hota hai. Example: `OrderPlaced` Domain Event ke response mein different handlers email notification aur inventory update jaise operations perform kar sakte hain.

C# in-process events aur distributed messaging (jaise message broker) alag mechanisms hain. Distributed backend systems mein reliable cross-service communication ke liye message brokers use kiye ja sakte hain.

---

## 6. Delegate vs Events

### Concept Clear Karo

Delegate aur Event dono C# mein ek-doosre se related hain, lekin dono ka purpose different hai.

**Delegate:**

Delegate ek type-safe method reference hota hai jo methods ko reference aur invoke kar sakta hai.

**Event:**

Event ek notification mechanism hai jo kisi particular action ke hone par subscribed methods ko notify karta hai.

**Real-Life Example:**

Suppose ek school mein principal announcement karta hai.

- Delegate = Method reference ka mechanism.
- Event = Announcement hone ki notification.
- Subscribers = Teachers aur Students jo announcement receive karte hain.

### Difference Between Delegate and Event

| Delegate | Event |
|---|---|
| Delegate method ka reference hold karta hai. | Event notification mechanism provide karta hai. |
| Delegate ko `delegate` keyword se declare karte hain. | Event ko `event` keyword se declare karte hain. |
| Delegate ko uske accessible scope mein directly invoke kiya ja sakta hai. | Event ko normally sirf declaring class ke andar se raise kiya ja sakta hai. |
| Delegate variable ko `=` se reassign kiya ja sakta hai. | External subscribers event ko `+=` aur `-=` se subscribe/unsubscribe kar sakte hain. |
| Delegate callbacks aur methods ko parameters mein pass karne ke liye useful hai. | Event objects ko notify karne ke liye useful hai. |
| Delegate par direct invocation aur assignment ki flexibility hoti hai. | Event controlled subscription aur encapsulation provide karta hai. |
| Delegate independently use ho sakta hai. | Event internally delegate type ka use karta hai. |

### Why Do We Need Events If We Already Have Delegates?

Suppose hum ek class mein public delegate field declare karte hain:

```csharp
public delegate void MyDelegate();

public MyDelegate MyMethod;
```

Ab external class is delegate ko directly invoke kar sakti hai:

```csharp
obj.MyMethod?.Invoke();
```

External class delegate ko overwrite bhi kar sakti hai:

```csharp
obj.MyMethod = null;
```

**Problem:**

External classes ko delegate par complete control mil jaata hai. Isse unwanted invocation ya existing subscribers overwrite hone ka risk hota hai.

**Solution: Events**

```csharp
public delegate void MyDelegate();

public event MyDelegate MyEvent;
```

Ab external classes event ko subscribe aur unsubscribe kar sakti hain:

```csharp
obj.MyEvent += MyMethod;
obj.MyEvent -= MyMethod;
```

Lekin external classes normally event ko directly invoke ya overwrite nahi kar sakti. Event ko raise karne ka control declaring class ke paas rehta hai.

Isliye Events, Delegates ke upar additional encapsulation aur controlled subscription provide karte hain.

### Real-World Backend Project Perspective

Suppose tum ek Banking Application develop kar rahe ho.

Jab customer money transfer karta hai, toh `MoneyTransferred` event raise ho sakta hai.

Is event ko multiple components subscribe kar sakte hain:

1. Notification Service - Customer ko SMS send karegi.
2. Email Service - Customer ko email send karegi.
3. Audit Service - Transaction ka record maintain karegi.
4. Reporting Service - Transaction report update karegi.

Money Transfer component ko har subscriber ki implementation details jaanne ki zarurat nahi hoti.

Isse coupling reduce hoti hai aur application maintainable banti hai.

### Important Interview Points

**Q1. Can multiple methods subscribe to a single event?**

Yes, multiple methods ek hi event ko subscribe kar sakte hain.

**Q2. Can we invoke an event outside its declaring class?**

Normally no. Event ko sirf declaring type ke andar se raise kiya ja sakta hai.

**Q3. Are Events based on Delegates?**

Yes, Events internally Delegates ka use karte hain.

**Q4. Why are Events preferred over public Delegates for notifications?**

Events encapsulation provide karte hain aur external classes ko direct invocation aur reassignment se prevent karte hain.

**Q5. Where are Events used in real-world projects?**

- Notification Systems.
- Payment Processing.
- Order Management.
- User Authentication.
- Domain Event Handling.

**Important Interview Conclusion:**

Delegate ek mechanism hai jo methods ko reference aur invoke karta hai, jabki Event ek controlled notification mechanism hai jo Delegates par based hota hai.

**Remember:**

- Delegate = Method Reference.
- Event = Notification Mechanism.
- Event internally Delegate ka use karta hai.
- Events encapsulation provide karte hain.
- Events mein multiple subscribers ho sakte hain.

# Part 3 - OOP, Abstraction, Encapsulation, Inheritance, Overriding & Overloading

> **Note:** These notes use **C++ examples**, because `virtual`,
> abstract classes, and function overriding are commonly discussed in
> C++. The explanations are in simple Hinglish, keeping the original
> format.

## 1. Why do we need OOP?

### Concept

-   OOP (Object-Oriented Programming) ek programming paradigm hai.
-   OOP mein hum program ko **classes aur objects** ke around design
    karte hain.
-   Iski help se hum ek complex project ko chhote, manageable modules
    mein divide kar sakte hain.
-   OOP se code ko maintain, reuse, test, debug aur extend karna easier
    ho sakta hai.
-   Encapsulation aur access control ki help se hum data ko controlled
    way mein access karwa sakte hain.
-   OOP large applications ko organize karne mein useful hai. Lekin har
    problem ke liye OOP hi best choice ho, zaroori nahi.

### Main benefits

-   **Maintainability:** Code ko samajhna aur changes karna easier hota
    hai.
-   **Reusability:** Existing classes ko reuse kiya ja sakta hai.
-   **Modularity:** Project ko separate classes/components mein divide
    kar sakte hain.
-   **Extensibility:** New features add karna easier ho sakta hai.
-   **Data protection:** Access specifiers (`private`, `protected`,
    `public`) se data access control kar sakte hain.

## 2. What are the important pillars of OOP?

OOP ke 4 main pillars hain:

1.  **Encapsulation**
2.  **Abstraction**
3.  **Inheritance**
4.  **Polymorphism**

### Short meaning

-   **Encapsulation:** Data aur us par kaam karne wale functions ko ek
    unit (class) mein bind karna, aur access ko control karna.
-   **Abstraction:** User ko zaroori functionality dikhana aur internal
    implementation details hide rakhna.
-   **Inheritance:** Ek class ka doosri class ke features ko inherit
    karna.
-   **Polymorphism:** Same interface/function call ka different objects
    ke liye different behaviour hona.

## 3. What is a class and object?

### Class

-   Class ek **blueprint / user-defined data type** hoti hai.
-   Class ke andar data members (variables) aur member functions
    (methods) define kiye jaate hain.
-   Class batati hai ki us class ke objects ke paas kaunsa data aur
    behaviour ho sakta hai.
-   Sirf class define karne se normally uske non-static data members ke
    liye har object jaisi memory allocate nahi hoti. Memory object
    create hone par allocate hoti hai. Class ke static members aur
    implementation details ke apne rules hote hain.

### Object

-   Object, class ka **instance** hota hai.
-   Object ke paas apni state (data values) hoti hai.
-   Object class ke methods ke through behaviour perform karta hai.
-   Object memory occupy karta hai, aur uska lifetime uske creation aur
    destruction ke rules par depend karta hai.

### Example

-   `User` ek class ho sakti hai.
-   `amit` aur `shivangi`, `User` class ke do alag objects ho sakte
    hain.
-   Dono objects ke data members same type ke ho sakte hain, lekin unki
    values different ho sakti hain.

### C++ example

``` cpp
#include <iostream>
#include <string>
using namespace std;

class User {
public:
    string name;
    int age;

    void display() {
        cout << name << " - " << age << endl;
    }
};

int main() {
    User amit;
    amit.name = "Amit";
    amit.age = 25;

    User shivangi;
    shivangi.name = "Shivangi";
    shivangi.age = 23;

    amit.display();
    shivangi.display();

    return 0;
}
```

**Important:** Class ke methods generally har object ke andar separately
store nahi hote. Objects apne non-static data members ki values rakhte
hain; methods class ke liye shared code ki tarah work karte hain.

## 4. Abstraction vs Encapsulation

### 4.1 Encapsulation

-   Encapsulation mein hum data members aur un par kaam karne wale
    member functions ko ek class ke andar bind karte hain.
-   Access specifiers (`private`, `protected`, `public`) ki help se hum
    decide karte hain ki class ke members ko kahan se access kiya ja
    sakta hai.
-   Data ko `private` rakhkar hum uska direct access restrict kar sakte
    hain.
-   Data ko modify karne ke liye hum controlled public methods provide
    kar sakte hain, jaise `deposit()` ya `withdraw()`.
-   Encapsulation ka main focus **data ko organize karna aur access
    control karna** hai.
-   Encapsulation abstraction achieve karne mein help kar sakta hai,
    lekin dono same concept nahi hain.

### 4.2 Abstraction

-   Abstraction mein hum user ko sirf relevant functionality/interface
    provide karte hain.
-   Internal implementation details ko hide rakhte hain.
-   User ko ye jaanne ki zaroorat nahi hoti ki functionality internally
    kaise implement hui hai.
-   C++ mein abstraction achieve karne ke common ways hain:
    -   Classes ke public interface ke through.
    -   Abstract classes aur pure virtual functions ke through.
    -   Interfaces jaisa design, jo C++ mein usually abstract classes se
        implement kiya jaata hai.

### Example: Trading Application

Consider karo tumhare paas ek trading application hai.

User frontend par ye details dekh sakta hai:

-   Account balance
-   Available margin
-   Margin used
-   Brokerage
-   Profit and Loss (P&L)

#### Encapsulation kya kehta hai?

-   Account balance ko directly bahar se overwrite karne ki permission
    nahi honi chahiye.
-   Balance ko update karne ke liye controlled operations hone chahiye,
    jaise `deposit()`, `withdraw()` ya trade settlement.
-   Class apne internal data ko `private` rakh sakti hai aur valid
    operations ke through hi changes allow kar sakti hai.
-   Yahan focus data par uncontrolled direct access ko rokna hai.

#### Abstraction kya kehta hai?

-   User ko sirf `placeOrder()` ya `getAvailableMargin()` jaise simple
    operations use karne ki zaroorat honi chahiye.
-   User ko ye jaanne ki zaroorat nahi ki system internally SPAN margin,
    exposure margin, additional margin aur doosre components ko kaise
    calculate karta hai.
-   Calculation ka complex implementation system ke andar hide reh sakta
    hai.
-   Yahan focus implementation details ko hide karke simple interface
    dena hai.

### Difference between Abstraction and Encapsulation

  -----------------------------------------------------------------------
  Encapsulation                       Abstraction
  ----------------------------------- -----------------------------------
  Data aur methods ko class mein bind Unnecessary implementation details
  karta hai.                          hide karta hai.

  Focus access control aur data       Focus essential
  protection par hota hai.            functionality/interface dikhane par
                                      hota hai.

  Access specifiers ka use hota hai.  Public interfaces, abstract classes
                                      aur pure virtual functions use ho
                                      sakte hain.

  Example: `balance` ko `private`     Example: `getAvailableMargin()` use
  rakhna.                             karna, bina calculation details
                                      jaane.
  -----------------------------------------------------------------------

## 5. Explain Inheritance

### Concept

-   Inheritance ek OOP concept hai jisme ek class doosri class ke
    accessible members ko inherit karti hai.
-   Jis class se inherit kiya jaata hai use **Base Class / Parent
    Class** kehte hain.
-   Jo class inherit karti hai use **Derived Class / Child Class** kehte
    hain.
-   Inheritance code reusability aur related classes ke beech
    relationship establish karne mein help karta hai.
-   Derived class apne additional data members aur methods bhi define
    kar sakti hai.
-   C++ mein inheritance ke dauraan base class ke `private` members ko
    derived class directly access nahi kar sakti. `public` aur
    `protected` members ki accessibility inheritance mode par bhi depend
    karti hai.

### Types of Inheritance

1.  **Single Inheritance:** Ek derived class, ek base class se inherit
    karti hai.

    `Base -> Derived`

2.  **Multilevel Inheritance:** Ek class doosri derived class se inherit
    karti hai.

    `Base -> Derived1 -> Derived2`

3.  **Multiple Inheritance:** Ek derived class, ek se zyada base classes
    se inherit karti hai.

    `Base1 + Base2 -> Derived`

4.  **Hierarchical Inheritance:** Multiple derived classes, ek hi base
    class se inherit karti hain.

    `Base -> Derived1`\
    `Base -> Derived2`

5.  **Hybrid Inheritance:** Do ya zyada inheritance types ka combination
    hota hai.

### C++ example: Single Inheritance

``` cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "Animal is eating" << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Dog is barking" << endl;
    }
};

int main() {
    Dog d;
    d.eat();   // Inherited from Animal
    d.bark();  // Dog's own method

    return 0;
}
```

## 6. Explain the `virtual` keyword in C++

### Concept

-   C++ mein `virtual` keyword ka use member function ko **runtime
    polymorphism** support karne ke liye kiya jaata hai.
-   Jab base class ke function ko `virtual` declare kiya jaata hai, aur
    derived class us function ko override karti hai, tab base class
    pointer/reference se function call karne par actual object ke
    according derived class ka function call ho sakta hai.
-   Is process ko **dynamic binding / late binding** kehte hain.
-   Virtual function ka use inheritance ke saath runtime polymorphism
    implement karne ke liye hota hai.

### Example

``` cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }

    virtual ~Animal() = default;
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog barks" << endl;
    }
};

int main() {
    Dog dog;
    Animal* ptr = &dog;

    ptr->sound(); // Calls Dog::sound()

    return 0;
}
```

### Output

``` text
Dog barks
```

### Important points

-   `virtual` function ko base class mein declare kiya jaata hai.
-   Derived class us function ko `override` kar sakti hai.
-   Runtime par actual object ke type ke according overridden function
    call hota hai, jab call base pointer/reference ke through hoti hai.
-   C++ mein `override` keyword optional hai, lekin use karna
    recommended hai. Ye compiler ko verify karne deta hai ki function
    sach mein base class ke virtual function ko override kar raha hai.
-   Polymorphic base class mein generally virtual destructor dena
    chahiye, taaki base pointer se derived object delete karne par
    proper destruction ho.

### Pure virtual function and abstract class

-   Jab virtual function ko `= 0` assign karte hain, use **pure virtual
    function** kehte hain.
-   Jis class mein kam se kam ek pure virtual function ho, woh abstract
    class hoti hai.
-   Abstract class ka direct object create nahi kar sakte.
-   Derived class ko abstract class ke pure virtual functions implement
    karne hote hain, warna derived class bhi abstract rahegi.

``` cpp
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
    virtual ~Shape() = default;
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};
```

## 7. What is Function Overriding?

### Concept

-   Function overriding inheritance ka concept hai.
-   Jab derived class, base class ke `virtual` function ko same function
    signature ke saath apni implementation provide karti hai, use
    overriding kehte hain.
-   Overriding ka use runtime polymorphism achieve karne ke liye hota
    hai.
-   C++ mein `override` keyword use karna recommended hai.

### Example

``` cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }

    virtual ~Animal() = default;
};

class Cat : public Animal {
public:
    void sound() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Cat cat;
    Animal* ptr = &cat;

    ptr->sound(); // Calls Cat::sound()

    return 0;
}
```

### Output

``` text
Cat meows
```

**Important:** C++ mein true runtime overriding ke liye base class
function virtual hona chahiye. Sirf same naam ka function derived class
mein banana overriding nahi hota; woh name hiding bhi ho sakta hai.

## 8. Explain Function Overloading

### Concept

-   Function overloading compile-time polymorphism ka example hai.
-   Jab ek hi scope mein multiple functions ka naam same hota hai, lekin
    unke parameters different hote hain, use function overloading kehte
    hain.
-   Parameters ki number, type ya order different ho sakta hai.
-   Compiler arguments ke according decide karta hai ki kaunsa function
    call hoga.
-   Sirf return type change karke function overloading nahi kar sakte.

### Example

``` cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;

    cout << calc.add(10, 20) << endl;
    cout << calc.add(2.5, 3.5) << endl;
    cout << calc.add(10, 20, 30) << endl;

    return 0;
}
```

### Output

``` text
30
6
60
```

### Important points

-   Function name same hota hai.
-   Parameter list different honi chahiye.
-   Parameters ki count, type ya order different ho sakta hai.
-   Compiler compile time par suitable function select karta hai.
-   Return type alone overloading ke liye sufficient nahi hai.

## 9. Overloading vs Overriding

  -----------------------------------------------------------------------
  Function Overloading                Function Overriding
  ----------------------------------- -----------------------------------
  Same function name, different       Derived class base class ke virtual
  parameter list.                     function ko re-implement karti hai.

  Same class mein bhi ho sakti hai;   Inheritance required hai.
  inheritance required nahi hai.      

  Compile-time polymorphism ka        Runtime polymorphism ka example
  example hai.                        hai.

  Parameters ki number, type ya order Function signature base function ke
  different hota hai.                 saath match karni chahiye (C++
                                      overriding rules ke according).

  `virtual` keyword required nahi     Base class function ko `virtual`
  hai.                                hona chahiye for runtime
                                      overriding.

  Compiler arguments ke basis par     Base pointer/reference se call par
  function select karta hai.          actual object ke according function
                                      select hota hai.
  -----------------------------------------------------------------------

# Part 4 - Polymorphism, Static vs Dynamic Polymorphism and Operator Overloading

## 1 :- What is Polymorphism?

### Concept (Real World Problem Choose)

**Real World Example: Payment System**

Suppose hum ek E-commerce application bana rahe hain, jahan user
different payment methods use kar sakta hai:

-   Credit Card se payment.
-   UPI se payment.
-   PayPal se payment.

Teeno payment methods ka kaam same hai: **Payment karna.** Lekin teeno
ka implementation alag-alag hai.

Agar hum har payment method ke liye ek common method `Pay()` provide
karein, toh hum different payment methods ko easily handle kar sakte
hain.

Yahi concept Polymorphism kehlata hai.

### Basic HinEnglish Definition

-   Polymorphism ek OOP concept hai.
-   Polymorphism ka meaning hota hai **One Name, Many Forms.**
-   Isme ek hi method ya interface different situations mein different
    behaviour perform kar sakta hai.
-   Iski help se code flexible, reusable aur maintainable ban sakta hai.

### Important Point

1.  Polymorphism ka meaning hai One Name, Many Forms.
2.  Ek common interface ke through different implementations provide kar
    sakte hain.
3.  Polymorphism ke 2 main types hain:
    -   Static Polymorphism (Compile-Time).
    -   Dynamic Polymorphism (Run-Time).
4.  Polymorphism code ko extensible aur maintainable banane mein help
    karta hai.

------------------------------------------------------------------------

## 2 :- Can Polymorphism Work Without Inheritance?

### Concept (Real World Problem Choose)

**Real World Example: Method Overloading**

Suppose hum ek Calculator application bana rahe hain.

Hume addition perform karna hai, lekin different situations mein:

-   2 integers add karne hain.
-   3 integers add karne hain.
-   2 decimal numbers add karne hain.

Hum same class ke andar same method name `Add()` use kar sakte hain,
lekin parameters different honge.

Yahan inheritance ki koi requirement nahi hai.

``` csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

Yahan `Add()` method different parameters ke according different
behaviour perform kar raha hai.

### Basic HinEnglish Definition

-   Yes, Polymorphism inheritance ke bina bhi work kar sakta hai.
-   Static Polymorphism (Method Overloading aur Operator Overloading) ke
    liye inheritance necessary nahi hai.
-   Dynamic Polymorphism (Method Overriding) traditionally inheritance
    ya interface-based implementation ke through achieve hota hai.

### Important Point

1.  Polymorphism ke liye inheritance compulsory nahi hai.
2.  Method Overloading inheritance ke bina possible hai.
3.  Operator Overloading inheritance ke bina possible hai.
4.  Method Overriding ke liye inheritance ya interface-based
    implementation required hoti hai.
5.  C# mein interfaces bhi dynamic polymorphism achieve karne ka ek way
    hain.

------------------------------------------------------------------------

## 3 :- Explain Static vs Dynamic Polymorphism?

### Concept (Real World Problem Choose)

**Real World Example: Restaurant Ordering System**

Suppose hum ek restaurant application bana rahe hain.

**Static Polymorphism:**

Customer different ways se order place kar sakta hai:

-   `PlaceOrder(int itemId)`
-   `PlaceOrder(string itemName)`
-   `PlaceOrder(int itemId, int quantity)`

Yahan compiler parameters ko check karke decide karega ki kaunsa method
execute hoga.

**Dynamic Polymorphism:**

Suppose restaurant mein different employees hain:

-   Chef
-   Waiter
-   Delivery Boy

Sabke paas ek common method `PerformTask()` hai.

Lekin Chef cooking karega, Waiter customer ko serve karega aur Delivery
Boy order deliver karega.

Yahan actual object decide karega ki kaunsa implementation execute hoga.

### Basic HinEnglish Definition

**1. Static Polymorphism (Compile-Time Polymorphism)**

-   Static Polymorphism mein compiler compile-time par decide karta hai
    ki kaunsa method execute hoga.
-   Isko achieve karne ke liye mainly Method Overloading aur Operator
    Overloading use hote hain.

Example:

``` csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

**2. Dynamic Polymorphism (Run-Time Polymorphism)**

-   Dynamic Polymorphism mein method ka actual implementation runtime
    par decide hota hai.
-   Isko achieve karne ke liye Method Overriding use hoti hai.
-   C# mein `virtual` aur `override` keywords commonly use hote hain.

Example:

``` csharp
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal Sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog Barks");
    }
}

Animal animal = new Dog();

animal.Sound(); // Dog Barks
```

Yahan reference `Animal` type ka hai, lekin actual object `Dog` ka hai.

Isliye runtime par `Dog` class ka `Sound()` method execute hoga.

### Important Point

  -----------------------------------------------------------------------
  Static Polymorphism                 Dynamic Polymorphism
  ----------------------------------- -----------------------------------
  Compile-Time                        Run-Time

  Method Overloading                  Method Overriding

  Inheritance not required            Inheritance/interface
                                      implementation required

  Compiler resolves the overload      Runtime dispatch selects the
                                      override

  Generally no virtual dispatch       Virtual dispatch has a small
  overhead                            runtime cost
  -----------------------------------------------------------------------

1.  Static Polymorphism ko Early Binding bhi kehte hain.
2.  Dynamic Polymorphism ko Late Binding bhi kehte hain.
3.  Static Polymorphism mein method signature important hota hai.
4.  Dynamic Polymorphism mein actual object ka behaviour important hota
    hai.
5.  C# mein `virtual` aur `override` dynamic polymorphism ke important
    keywords hain.

------------------------------------------------------------------------

## 4 :- Explain Operator Overloading?

### Concept (Real World Problem Choose)

**Real World Example: Complex Numbers**

Suppose hum ek application bana rahe hain jahan Complex Numbers perform
karne hain.

Complex Number ka format hota hai:

\[ a + bi \]

Example:

-   2 + 3i
-   4 + 5i

Agar hum in dono numbers ko add karna chahte hain, toh mathematically
result hoga:

\[ (2+3i)+(4+5i)=6+8i \]

Programming mein custom objects ko directly `+` operator se add karne ke
liye operator overloading implement kar sakte hain.

### Basic HinEnglish Definition

-   Operator Overloading ek concept hai jisme hum existing operators ko
    user-defined types ke liye custom behaviour provide kar sakte hain.
-   Example: `+`, `-`, `*`, `==` etc.
-   Iski help se hum custom objects par bhi operators use kar sakte
    hain.
-   C# mein `operator` keyword use karke operator overloading implement
    karte hain.

**Example (C#):**

``` csharp
class Number
{
    public int Value;

    public Number(int value)
    {
        Value = value;
    }

    public static Number operator +(Number a, Number b)
    {
        return new Number(a.Value + b.Value);
    }
}

// Usage
Number n1 = new Number(10);
Number n2 = new Number(20);

Number result = n1 + n2;

Console.WriteLine(result.Value); // 30
```

Yahan humne `+` operator ko custom `Number` objects ke liye overload
kiya hai.

Ab `n1 + n2` overloaded operator method ko call karega.

### Important Point

1.  Operator Overloading Static Polymorphism ka example hai.
2.  C# mein `operator` keyword use hota hai.
3.  Hum existing operators ka behaviour custom types ke liye define kar
    sakte hain.
4.  Operator Overloading code ko readable aur expressive banati hai.
5.  C# mein sabhi operators overload nahi kiye ja sakte.
6.  Operator overloading ke liye at least ek operand containing type ke
    same hona chahiye.
7.  Operators ko overload karne se unki precedence aur associativity
    change nahi hoti.

------------------------------------------------------------------------

## Quick Revision

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Polymorphism                        One Name, Many Forms

  Static Polymorphism                 Compile-Time Resolution

  Dynamic Polymorphism                Run-Time Dispatch

  Method Overloading                  Same method name, different
                                      parameter lists

  Method Overriding                   Derived class provides a new
                                      implementation of an inherited
                                      virtual/abstract member

  Operator Overloading                Custom behaviour for supported
                                      operators
  -----------------------------------------------------------------------

**Yaad rakhna:** Polymorphism ka main purpose hai ek common interface ya
method ke through different behaviours achieve karna.

# Part 5 - Tricky Questions Around Abstract Classes and Interfaces

> **Language:** C#\
> **Notes style:** HinEnglish

## 1 :- Why do we need Abstract Classes?

### Concept (Real World Problem Choose)

**Real World Example: Vehicle System**

Suppose hum ek vehicle management application bana rahe hain. Isme
different vehicles hain:

-   Car
-   Bike
-   Truck

Har vehicle ke paas kuch common properties aur behaviours honge, jaise
`Brand`, `Start()` aur `Stop()`.

Lekin har vehicle ka `Start()` karne ka internal process different ho
sakta hai.

Hum ek common parent class `Vehicle` bana sakte hain, jisme common logic
bhi ho aur kuch methods aise hon jinhe child classes ko khud implement
karna pade.

Is situation mein Abstract Class useful hai.

### Basic HinEnglish Definition

-   Abstract Class ek aisi class hoti hai jiska object directly create
    nahi kar sakte.
-   Iska use common properties aur methods ko define karne ke liye hota
    hai.
-   Isme normal methods (implemented methods), abstract methods (without
    implementation), fields, constructors aur properties ho sakti hain.
-   Abstract class child classes ko common structure follow karne ke
    liye force kar sakti hai.

**Example (C#):**

``` csharp
abstract class Vehicle
{
    public void Stop()
    {
        Console.WriteLine("Vehicle stopped");
    }

    public abstract void Start();
}

class Car : Vehicle
{
    public override void Start()
    {
        Console.WriteLine("Car started");
    }
}
```

### Important Point

1.  Abstract class ka direct object create nahi kar sakte.
2.  Abstract class mein abstract aur non-abstract dono methods ho sakte
    hain.
3.  Abstract methods ki body abstract class mein nahi hoti.
4.  Derived non-abstract class ko inherited abstract members implement
    karne padte hain.
5.  Abstract class constructors, fields aur instance state rakh sakti
    hai.
6.  Jab common state aur shared implementation chahiye ho, abstract
    class useful hoti hai.

------------------------------------------------------------------------

## 2 :- Are Abstract Methods Virtual?

### Concept (Real World Problem Choose)

**Real World Example: Payment System**

Suppose `Payment` ek abstract class hai aur usme `Pay()` abstract method
hai.

Credit Card aur UPI payment ki implementation alag hogi. Jab child class
`Pay()` ko override karti hai, toh runtime par actual object ke
according method execute hota hai.

Yeh virtual dispatch jaisa behaviour hai.

### Basic HinEnglish Definition

-   Yes, C# mein abstract methods implicitly virtual hote hain.
-   Abstract method ko derived class mein `override` karna hota hai.
-   Abstract method ke saath explicitly `virtual` keyword nahi likh
    sakte, kyunki `abstract` member already virtual behaviour provide
    karta hai.

**Example (C#):**

``` csharp
abstract class Payment
{
    public abstract void Pay();
}

class UpiPayment : Payment
{
    public override void Pay()
    {
        Console.WriteLine("Payment through UPI");
    }
}
```

### Important Point

1.  Abstract methods implicitly virtual hote hain.
2.  Abstract method ko `override` keyword se implement karte hain.
3.  `abstract` aur `virtual` modifiers ko ek hi method par saath use
    nahi kar sakte.
4.  Abstract method ka implementation derived class provide karti hai,
    unless derived class bhi abstract ho.
5.  `override` method further derived classes mein override ho sakta
    hai, jab tak usse `sealed override` na banaya gaya ho.

------------------------------------------------------------------------

## 3 :- Can We Create an Instance of Abstract Classes?

### Concept (Real World Problem Choose)

**Real World Example: Shape**

Suppose hum ek drawing application bana rahe hain. `Shape` ek general
concept hai, lekin actual shape Circle, Rectangle ya Triangle ho sakti
hai.

Hum directly generic `Shape` object create nahi karna chahte, kyunki
uska area calculate karne ka exact formula defined nahi hai.

Isliye `Shape` ko abstract class banate hain.

### Basic HinEnglish Definition

-   No, C# mein abstract class ka direct instance/object create nahi kar
    sakte.
-   Lekin abstract class ka reference variable create kar sakte hain.
-   Us reference mein derived class ka object store kar sakte hain.

**Example (C#):**

``` csharp
abstract class Shape
{
    public abstract double GetArea();
}

class Circle : Shape
{
    public double Radius { get; set; }

    public Circle(double radius)
    {
        Radius = radius;
    }

    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
}

// Shape shape = new Shape(); // Not allowed

Shape shape = new Circle(5); // Allowed
Console.WriteLine(shape.GetArea());
```

### Important Point

1.  Abstract class ka direct object create nahi kar sakte.
2.  Abstract class ka reference create kar sakte hain.
3.  Abstract class reference ke through derived class ka object hold kar
    sakte hain.
4.  Isse runtime polymorphism achieve kar sakte hain.
5.  Abstract class mein constructor ho sakta hai; woh derived class ke
    object create hone par execute hota hai.

------------------------------------------------------------------------

## 4 :- Is It Compulsory to Implement Abstract Methods?

### Concept (Real World Problem Choose)

**Real World Example: Employee System**

Suppose `Employee` ek abstract class hai aur usme `CalculateSalary()`
abstract method hai.

Ab `FullTimeEmployee` aur `ContractEmployee` salary calculate karne ka
different logic implement karenge.

Agar koi child class `CalculateSalary()` implement nahi karti, toh us
child class ko bhi abstract declare karna padega.

### Basic HinEnglish Definition

-   Agar derived class normal (non-abstract) class hai, toh uske liye
    inherited abstract methods implement karna compulsory hai.
-   Agar derived class abstract hai, toh woh abstract methods ko
    implement kiye bina bhi reh sakti hai.
-   Abstract derived class implementation ko further child class ke liye
    defer kar sakti hai.

**Example (C#):**

``` csharp
abstract class Employee
{
    public abstract void CalculateSalary();
}

// Allowed: child class is also abstract
abstract class Manager : Employee
{
}

// Required: concrete class must implement the method
class FullTimeEmployee : Employee
{
    public override void CalculateSalary()
    {
        Console.WriteLine("Monthly salary calculated");
    }
}
```

### Important Point

1.  Non-abstract derived class ko abstract members implement karne padte
    hain.
2.  Abstract derived class implementation defer kar sakti hai.
3.  Agar concrete class required abstract member implement nahi karti,
    toh compile-time error aayega.
4.  Abstract method ko implement karne ke liye `override` keyword use
    hota hai.

------------------------------------------------------------------------

## 5 :- Why Not Replace Abstract Class with a Simple Base Class?

### Concept (Real World Problem Choose)

**Real World Example: Vehicle System**

Suppose hum `Vehicle` ko normal base class bana dete hain.

Ab koi developer directly `new Vehicle()` kar sakta hai, even when
generic Vehicle ka object application ke context mein meaningful nahi
hai.

Aur agar `Start()` ka default implementation diya gaya hai, toh child
class galti se us default behaviour ko inherit karke use kar sakti hai.

Abstract class is problem ko avoid karne mein help karti hai: direct
base object creation prevent hota hai aur abstract members required
behaviour define karte hain.

### Basic HinEnglish Definition

-   Simple base class ka object create kiya ja sakta hai, agar class
    otherwise instantiable ho.
-   Abstract class ka object directly create nahi kar sakte.
-   Abstract class ka use tab karte hain jab base class sirf common
    blueprint ho aur kuch behaviours child classes se implement karwana
    zaroori ho.
-   Lekin agar base class ka apna meaningful default behaviour hai aur
    direct objects valid hain, toh normal base class better ho sakti
    hai.

### Important Point

1.  Abstract class direct instantiation ko prevent karti hai.
2.  Abstract methods derived classes ko required implementation dene ke
    liye force karte hain.
3.  Normal base class mein methods ki default implementation de sakte
    hain.
4.  Har base class ko abstract banana zaroori nahi hai.
5.  Design decision depend karta hai ki base type ka direct object
    meaningful hai ya nahi, aur child classes ko kaunsa behaviour
    provide karna compulsory hai.

------------------------------------------------------------------------

## 6 :- Explain Interfaces and Why Do We Need Them?

### Concept (Real World Problem Choose)

**Real World Example: Different Payment Methods**

Suppose hum ek application bana rahe hain jisme UPI, Credit Card aur
PayPal se payment ho sakti hai.

In teeno classes ka internal code different hoga, lekin application ko
bas itna pata hona chahiye ki har payment method `Pay()` operation
provide karta hai.

Hum `IPayment` interface bana sakte hain. Har payment class us interface
ko implement karegi.

### Basic HinEnglish Definition

-   Interface ek contract hota hai jo define karta hai ki implementing
    class ko kaunse members provide karne hain.
-   Interface ke through hum different unrelated classes ko common
    capability ke saath treat kar sakte hain.
-   C# mein class multiple interfaces implement kar sakti hai.
-   Interface ka use loose coupling, abstraction, testing aur flexible
    design ke liye hota hai.

**Example (C#):**

``` csharp
interface IPayment
{
    void Pay();
}

class UpiPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Paid through UPI");
    }
}

class CardPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Paid through Card");
    }
}

IPayment payment = new UpiPayment();
payment.Pay();
```

### Important Point

1.  Interface ek contract define karta hai.
2.  Class interface ko `:` symbol se implement karti hai.
3.  Interface ka direct object create nahi kar sakte.
4.  Class multiple interfaces implement kar sakti hai.
5.  Interface mein instance fields aur instance constructors nahi hote.
6.  Interface reference ke through implementing class ka object use kar
    sakte hain.
7.  Interface implementation public ya explicit interface implementation
    ho sakti hai.

------------------------------------------------------------------------

## 7 :- Can We Write Logic in an Interface?

### Concept (Real World Problem Choose)

**Real World Example: Logging System**

Suppose different classes ko log message write karna hai. Interface mein
common method contract `Log()` ho sakta hai.

Modern C# mein interface default implementation bhi provide kar sakta
hai. Isse implementing class ko har member ka implementation dena
hamesha necessary nahi hota.

### Basic HinEnglish Definition

-   Yes, modern C# (C# 8.0 and later) mein interfaces ke andar default
    implementation ke through logic likh sakte hain.
-   Interface mein static methods with implementation bhi define kar
    sakte hain.
-   Default interface implementation ka use shared fallback behaviour
    provide karne ke liye hota hai.
-   Lekin interface ko generally contract define karne ke liye use karna
    chahiye; complex shared stateful logic ke liye abstract class ya
    separate service better ho sakti hai.

**Example (C# 8.0+):**

``` csharp
interface ILogger
{
    void Log(string message);

    void LogInfo(string message)
    {
        Log("INFO: " + message);
    }
}

class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
}

ILogger logger = new ConsoleLogger();
logger.LogInfo("Application started");
```

`LogInfo()` ki default implementation interface mein hai. Class
`ConsoleLogger` ko sirf `Log()` implement karna pada.

### Important Point

1.  C# 8.0 se default interface methods supported hain.
2.  Interface mein method declaration ke saath default implementation
    bhi ho sakti hai.
3.  Interface mein static methods with body bhi define kar sakte hain.
4.  Default interface implementation ko interface reference ke through
    access kiya ja sakta hai.
5.  Interface instance state (instance fields) store nahi kar sakta.
6.  Default implementation ka use carefully karna chahiye, taaki
    interface unnecessary complex na ho.

------------------------------------------------------------------------

## 8 :- Can We Define Methods as Private in an Interface?

### Concept (Real World Problem Choose)

**Real World Example: Logging Helper**

Suppose interface mein ek default method `LogError()` hai. Uske andar
message format karne ka common helper logic chahiye.

Hum helper method ko private rakh sakte hain, taaki implementing classes
usse directly access na kar saken.

### Basic HinEnglish Definition

-   Yes, C# 8.0 aur later versions mein interface ke andar private
    methods define kar sakte hain.
-   Private interface methods ka use interface ke default ya static
    methods ke andar helper logic reuse karne ke liye hota hai.
-   Private interface method ko implementing class directly access nahi
    kar sakti.
-   Private interface methods ko implementation/body deni hoti hai.

**Example (C# 8.0+):**

``` csharp
interface ILogger
{
    void Log(string message);

    void LogError(string message)
    {
        Log(FormatMessage(message));
    }

    private string FormatMessage(string message)
    {
        return "ERROR: " + message;
    }
}

class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
}
```

### Important Point

1.  C# 8.0 se private interface methods supported hain.
2.  Private methods interface ke internal helper methods hote hain.
3.  Inhe implementing class directly call nahi kar sakti.
4.  Private interface methods ko body provide karni hoti hai.
5.  Inka use default ya static interface methods ke logic ko reuse karne
    ke liye hota hai.

------------------------------------------------------------------------

## 9 :- If I Want to Change an Interface, What's the Best Practice?

### Concept (Real World Problem Choose)

**Real World Example: Payment Application**

Suppose humne `IPayment` interface banaya:

``` csharp
interface IPayment
{
    void Pay();
}
```

Ab application mein multiple classes is interface ko implement kar rahi
hain.

Future mein hume `Refund()` method add karna hai.

Agar hum directly interface mein new abstract member add kar denge, toh
existing implementing classes ko bhi us method ka implementation dena
padega. Isse existing code break ho sakta hai.

### Basic HinEnglish Definition

-   Existing interface ko change karne se uske saare implementing
    classes par impact pad sakta hai.
-   Best practice hai ki existing interface ko unnecessarily modify na
    karein.
-   New functionality ke liye new interface introduce kar sakte hain.
-   Modern C# mein default interface implementation ek option hai, lekin
    public API compatibility aur behaviour ko carefully evaluate karna
    chahiye.

**Recommended Example:**

``` csharp
interface IPayment
{
    void Pay();
}

interface IRefundablePayment : IPayment
{
    void Refund();
}

class CardPayment : IRefundablePayment
{
    public void Pay()
    {
        Console.WriteLine("Payment completed");
    }

    public void Refund()
    {
        Console.WriteLine("Refund completed");
    }
}
```

Existing `IPayment` contract unchanged hai. Sirf refund support karne
wali class `IRefundablePayment` implement karegi.

### Important Point

1.  Existing interface mein new required member add karne se
    implementers break ho sakte hain.
2.  New capability ke liye separate interface create karna often safer
    approach hai.
3.  Interface Segregation Principle follow karein.
4.  Default interface implementation C# 8.0+ mein compatibility option
    ho sakti hai.
5.  Public interfaces ko carefully design karein, kyunki unke multiple
    consumers ho sakte hain.
6.  Breaking changes avoid karne ke liye versioning aur backward
    compatibility ka dhyan rakhein.

------------------------------------------------------------------------

## 10 :- Explain Multiple Inheritance in Interface?

### Concept (Real World Problem Choose)

**Real World Example: Smart Phone**

Suppose hum ek SmartPhone class bana rahe hain.

SmartPhone multiple capabilities provide karta hai:

-   Camera
-   Music Player
-   Internet Connection

Hum in capabilities ke liye separate interfaces bana sakte hain. Ek
`SmartPhone` class teeno interfaces implement kar sakti hai.

### Basic HinEnglish Definition

-   Multiple Inheritance ka meaning hai ek class ka multiple parent
    types se capabilities inherit ya implement karna.
-   C# mein ek class multiple interfaces implement kar sakti hai.
-   C# mein ek class multiple classes se inherit nahi kar sakti.
-   Interface ek ya multiple interfaces ko inherit kar sakta hai.

**Example (C#):**

``` csharp
interface ICamera
{
    void TakePhoto();
}

interface IMusicPlayer
{
    void PlayMusic();
}

interface IInternet
{
    void Browse();
}

class SmartPhone : ICamera, IMusicPlayer, IInternet
{
    public void TakePhoto()
    {
        Console.WriteLine("Photo captured");
    }

    public void PlayMusic()
    {
        Console.WriteLine("Music playing");
    }

    public void Browse()
    {
        Console.WriteLine("Browsing internet");
    }
}
```

### Important Point

1.  C# class multiple interfaces implement kar sakti hai.
2.  C# class sirf ek direct base class inherit kar sakti hai.
3.  Interface multiple interfaces inherit kar sakta hai.
4.  Multiple interfaces ke through ek class multiple capabilities
    provide kar sakti hai.
5.  Agar interfaces mein same signature ke members hain, toh
    implementation ambiguity handle karne ke liye explicit interface
    implementation use kar sakte hain.

------------------------------------------------------------------------

## 11 :- Explain Interface Segregation Principle (ISP)?

### Concept (Real World Problem Choose)

**Real World Example: Machine System**

Suppose hum ek machine interface banate hain:

``` csharp
interface IMachine
{
    void Print();
    void Scan();
    void Fax();
}
```

Ab ek simple printer class hai jo sirf printing support karti hai.

Lekin interface implement karne ke liye usse `Scan()` aur `Fax()`
methods bhi implement karne padenge, even though us machine mein ye
features available nahi hain.

Ye bad design hai.

Solution: Interface ko smaller, specific interfaces mein divide kar do.

### Basic HinEnglish Definition

-   Interface Segregation Principle SOLID principles ka ek principle
    hai.
-   Iska meaning hai: **Clients should not be forced to depend on
    methods they do not use.**
-   Hume ek large interface banane ke bajaye multiple small and focused
    interfaces create karne chahiye.
-   Har class sirf wahi interfaces implement kare jo uske actual
    behaviour se related hain.

**Example (C#):**

``` csharp
interface IPrinter
{
    void Print();
}

interface IScanner
{
    void Scan();
}

interface IFax
{
    void Fax();
}

class SimplePrinter : IPrinter
{
    public void Print()
    {
        Console.WriteLine("Printing...");
    }
}

class MultiFunctionPrinter : IPrinter, IScanner, IFax
{
    public void Print()
    {
        Console.WriteLine("Printing...");
    }

    public void Scan()
    {
        Console.WriteLine("Scanning...");
    }

    public void Fax()
    {
        Console.WriteLine("Sending fax...");
    }
}
```

### Important Point

1.  ISP, SOLID ka fifth principle hai.
2.  Full form: Interface Segregation Principle.
3.  Large interfaces ko smaller and focused interfaces mein divide karna
    chahiye.
4.  Client ko unnecessary methods implement karne ke liye force nahi
    karna chahiye.
5.  ISP code ko loosely coupled, maintainable aur flexible banata hai.
6.  ISP ka focus interface ko consumer ki actual needs ke according
    design karna hai.

------------------------------------------------------------------------

## 12 :- Can We Create an Instance of an Interface?

### Concept (Real World Problem Choose)

**Real World Example: Payment System**

Suppose `IPayment` ek interface hai aur `UpiPayment` usko implement
karta hai.

Hum directly `new IPayment()` nahi kar sakte, kyunki interface sirf
contract define karta hai, direct concrete object nahi.

Lekin interface reference ke andar implementing class ka object store
kar sakte hain.

### Basic HinEnglish Definition

-   No, C# mein interface ka direct instance create nahi kar sakte.
-   Lekin interface ka reference variable create kar sakte hain.
-   Us reference mein interface implement karne wali class ka object
    assign kar sakte hain.

**Example (C#):**

``` csharp
interface IPayment
{
    void Pay();
}

class UpiPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Paid through UPI");
    }
}

// IPayment payment = new IPayment(); // Not allowed

IPayment payment = new UpiPayment(); // Allowed

payment.Pay();
```

### Important Point

1.  Interface ka direct object create nahi kar sakte.
2.  Interface ka reference create kar sakte hain.
3.  Interface reference implementing class ka object hold kar sakta hai.
4.  Interface reference ke through interface members access kar sakte
    hain.
5.  Is approach se abstraction aur runtime polymorphism achieve hota
    hai.

------------------------------------------------------------------------

## 13 :- Can We Do Multiple Inheritance with Abstract Classes?

### Concept (Real World Problem Choose)

**Real World Example: Employee and Person**

Suppose hum ek application bana rahe hain jahan `Employee` aur `Person`
dono abstract classes hain.

Hum chahte hain ki `Manager` class dono abstract classes se inherit
kare.

C# mein ye directly possible nahi hai, kyunki C# class multiple classes
inherit nahi kar sakti.

Lekin `Manager` ek abstract class inherit karke additional interfaces
implement kar sakta hai.

### Basic HinEnglish Definition

-   No, C# mein ek class multiple abstract classes inherit nahi kar
    sakti.
-   C# class sirf ek class se inherit kar sakti hai, chahe woh abstract
    ho ya normal.
-   Lekin ek class multiple interfaces implement kar sakti hai.
-   Isliye abstract class aur interfaces ko combine karke required
    design achieve kar sakte hain.

**Example (C#):**

``` csharp
abstract class Person
{
    public abstract void Introduce();
}

interface IEmployee
{
    void Work();
}

interface IManager
{
    void ManageTeam();
}

class Manager : Person, IEmployee, IManager
{
    public override void Introduce()
    {
        Console.WriteLine("I am a manager");
    }

    public void Work()
    {
        Console.WriteLine("Manager is working");
    }

    public void ManageTeam()
    {
        Console.WriteLine("Managing team");
    }
}
```

### Important Point

1.  C# mein multiple class inheritance supported nahi hai.
2.  Ek class sirf ek direct base class inherit kar sakti hai.
3.  Base class abstract ya normal dono ho sakti hai.
4.  Ek class multiple interfaces implement kar sakti hai.
5.  Abstract class shared state aur implementation provide kar sakti
    hai.
6.  Interfaces additional capabilities ya contracts define kar sakte
    hain.

------------------------------------------------------------------------

## Quick Revision

  -----------------------------------------------------------------------
  Question                            Short Answer
  ----------------------------------- -----------------------------------
  Why Abstract Class?                 Common state/logic + required
                                      abstract behaviour define karne ke
                                      liye

  Are Abstract Methods Virtual?       Yes, implicitly virtual hote hain

  Can We Instantiate Abstract Class?  No, direct object nahi bana sakte

  Must Abstract Methods Be            Concrete child class mein yes;
  Implemented?                        abstract child class defer kar
                                      sakti hai

  Why Not Simple Base Class?          Abstract class direct instantiation
                                      prevent karti hai aur required
                                      behaviour enforce kar sakti hai

  What Is Interface?                  Contract that defines capabilities

  Can Interface Have Logic?           Yes, default implementations C#
                                      8.0+ mein

  Can Interface Methods Be Private?   Yes, C# 8.0+ mein private helper
                                      methods possible hain

  Best Way to Change Interface?       Often new focused interface
                                      introduce karein

  Multiple Inheritance in Interface?  Class multiple interfaces implement
                                      kar sakti hai

  What Is ISP?                        Clients ko unused methods par
                                      depend karne ke liye force na karo

  Can We Instantiate Interface?       No, direct instance nahi; reference
                                      bana sakte hain

  Multiple Abstract Class             No, C# mein ek hi base class
  Inheritance?                        
  -----------------------------------------------------------------------

## Abstract Class vs Interface

  -----------------------------------------------------------------------
  Abstract Class                      Interface
  ----------------------------------- -----------------------------------
  `abstract class` keyword            `interface` keyword

  A class can inherit only one base   A class can implement multiple
  class                               interfaces

  Can contain instance fields and     Cannot contain instance fields
  state                               

  Can have constructors               Cannot have instance constructors

  Can contain abstract and            Can define contracts and, in modern
  implemented methods                 C#, default implementations

  Useful for shared base state and    Useful for contracts and
  implementation                      capabilities across different
                                      classes
  -----------------------------------------------------------------------

**Final Yaad Rakhne Wali Baat:**

-   **Abstract Class:** Jab related classes ke beech common state aur
    shared implementation chahiye.
-   **Interface:** Jab different classes ko common contract ya
    capability provide karni ho.
-   **ISP:** Ek huge interface ke bajaye small aur focused interfaces
    design karo.

# Part 6 - Answering the Most Asked Question: Abstract Classes vs Interfaces
## Question 63 :- Difference between Abstract Class & Interface?

### 1. What Is Abstraction?

- Abstraction ek OOP concept hai jahan hum user ko sirf **essential information (What)** show karte hain, aur unnecessary implementation details (How) hide karte hain.

#### Real-World Example (Trading System)

- Socho hum ek Trading System develop kar rahe hain.
- Ab client jab Trading System use karta hai, toh woh Frontend par ye information dekh sakta hai:
    - Margin kitna charge hua?
    - Total Balance kitna hai?
    - Available Balance kitna hai?
    - Current P&L kya chal raha hai?
- Client ko ye jaanna zaroori nahi hai ki Backend mein:
    - Margin calculation kaise ho rahi hai?
    - Risk calculation kaise ho rahi hai?
    - Database se data kaise fetch ho raha hai?
    - Different services aapas mein kaise communicate kar rahi hain?

**Matlab:** User ko system kya kar raha hai ye pata hona chahiye, lekin internally kaise kar raha hai, ye jaanna necessary nahi hai.

#### Developer Perspective Se Abstraction

- Socho main XYZ Organization mein kaam karta hoon.
- Hamare paas apna Risk Engine nahi hai.
- Hum ABC Company ka Risk Engine use karte hain Margin Calculate karne ke liye.
- ABC Company hume ek contract provide karti hai:
    - Margin Calculate karne ke liye ek method call karo.
    - Required parameters pass karo.
    - Method tumhe calculated margin return kar dega.
- Ab hume ye jaanna zaroori nahi hai ki ABC Company internally Margin Calculate kaise karti hai.

**Important:** Abstraction ka main purpose implementation details hide karna aur required functionality expose karna hai.

#### Abstraction Achieve Kaise Karte Hain?

- Abstract Classes
- Interfaces
- Encapsulation aur proper access modifiers bhi implementation details hide karne mein help karte hain.

---

### 2. Concept of Abstract Class (Real-World Problem Jo Solve Ho Raha Hai)

**Abstract Class ka main purpose hai common base functionality provide karna aur derived classes ko required methods implement karne ke liye enforce karna.**

#### Real-World Example (Trading Engine)

- Socho hum ek Trading Engine develop kar rahe hain.
- Is Trading Engine mein different types ke Orders aa sakte hain:
    - Equity Order
    - F&O Order
    - Commodity Order
    - Bracket Order
    - Spread Order

Ab in sabhi Orders mein kuch common functionalities hoti hain.

#### A. Common Functionality (Concrete Methods)

- Har Order ki processing ke liye separate processing thread ya worker manage karna.
- Client aur Dealer ka required data retrieve karna.
- Transaction ko appropriate destination par route karna.
- Common validation perform karna.
- Logging aur error handling karna.

Ab ye functionalities mostly sabhi Orders mein common hain.

Toh hum in functionalities ko Abstract Class mein implement kar sakte hain.

#### B. Different Functionality (Abstract Methods)

Ab kuch functionalities aisi hongi jinka implementation Order Type ke according change hoga.

Example:

- Equity Order ka transaction processing logic alag hoga.
- F&O Order ka transaction processing logic alag hoga.
- Commodity Order ka transaction processing logic alag hoga.

Toh hum ek Abstract Method define kar sakte hain:

`ProcessTransaction()`

Ab har derived class ko apne according iska implementation provide karna padega.

#### Abstract Class Hume Kya Provide Karti Hai?

1. Common implementation reuse kar sakte hain.
2. Common properties aur fields define kar sakte hain.
3. Constructor define kar sakte hain.
4. Abstract methods ke through derived classes ko implementation provide karne ke liye force kar sakte hain.
5. Virtual methods ke through derived classes ko optional overriding provide kar sakte hain.

**Important:** Abstract Class mein Concrete Methods aur Abstract Methods dono ho sakte hain.

---

### 3. Concept of Interface (Real-World Problem Jo Solve Ho Raha Hai)

**Interface ka main purpose hai ek Contract Define Karna.**

Interface batata hai ki kisi class ke paas kaunsi functionality honi chahiye, lekin generally ye decide nahi karta ki us functionality ko implement kaise karna hai.

#### Real-World Example (Trading System - Margin Calculator)

- Socho hum ek Margin Calculator develop kar rahe hain.
- Trading System mein different types ke Instruments hain:
    - Equity Futures
    - Equity Options
    - Commodity Futures

Ab in sabhi instruments ka Margin Calculation alag-alag hota hai.

Example:

**Equity Futures:**
- SPAN Margin
- Exposure Margin

**Equity Options:**
- SPAN Margin
- Exposure Margin
- Premium

**Commodity Futures:**
- SPAN Margin
- Exposure Margin
- Additional Margin
- Special Margin

Ab problem ye hai ki hume ek common contract chahiye jo ensure kare ki har Margin Calculator mein Margin Calculate karne ki functionality available ho.

Toh hum ek Interface define kar sakte hain:

`IMarginCalculator`

Is Interface mein hum define karenge:

`CalculateMargin()`

Ab different classes is Interface ko implement karengi:

- EquityFutureMarginCalculator
- EquityOptionMarginCalculator
- CommodityFutureMarginCalculator

Har class apne according Margin Calculation ka implementation provide karegi.

#### Interface Hume Kya Provide Karta Hai?

1. Common contract define kar sakte hain.
2. Different unrelated classes same Interface implement kar sakti hain.
3. Runtime Polymorphism achieve kar sakte hain.
4. Ek class multiple Interfaces implement kar sakti hai.
5. Implementation ko concrete classes se separate rakh sakte hain.

**Important:** Modern C# mein Interfaces ke andar default method implementation, static methods aur kuch additional members bhi define kar sakte hain. Lekin Interface ka primary purpose Contract Define Karna hi hai.

---

### 4. Abstract Class vs Interface - Difference Kya Hai?

| Feature | Abstract Class | Interface |
|---|---|---|
| Purpose | Common Base + Shared Implementation | Contract / Capability |
| Methods | Abstract + Concrete | Contract methods + Supported default implementations |
| Fields | Instance fields allowed | Instance fields not allowed |
| Properties | Allowed | Allowed |
| Constructor | Allowed | Instance constructor not allowed |
| Access Modifiers | Different access modifiers | Contract members are generally public; modern C# supports other member accessibility in specific cases |
| Inheritance | A class can inherit only one base class | A class can implement multiple Interfaces |
| State | Can maintain object state | Cannot maintain instance state |
| Code Reusability | Shared implementation provide karti hai | Primarily contract define karta hai |
| Relationship | Represents a common base / shared identity | Represents a capability / contract |

---

### 5. Abstract Class Use Kab Karein Aur Interface Use Kab Karein?

#### Abstract Class Kab Use Karein?

Jab:

1. Multiple classes ke beech strong common relationship ho.
2. Common functionality aur implementation share karni ho.
3. Common fields, properties aur state maintain karni ho.
4. Kuch methods ka implementation common ho aur kuch methods derived classes se implement karwane hon.
5. Common constructor ya initialization logic chahiye ho.

**Example:** Different Order Types ke liye common Order Processing Base Class.

#### Interface Kab Use Karein?

Jab:

1. Hume sirf ek Contract Define Karna ho.
2. Different classes ko same capability provide karni ho.
3. Classes ka common parent hona necessary na ho.
4. Multiple capabilities ek class ko provide karni hon.
5. Implementation ko loosely coupled rakhna ho.

**Example:** Different Margin Calculators ke liye IMarginCalculator Interface.

---

### 6. Same Trading Project Mein Abstract Class Aur Interface Dono Kahan Use Karenge?

Ab ek practical Trading System ka example lete hain.

Humare System mein ye modules hain:

1. Order Management
2. Margin Calculation
3. Payment Processing
4. Notification System

#### A. Order Management - Abstract Class

Order Management mein different types ke Orders hain:

- EquityOrder
- FutureOrder
- CommodityOrder

In sabhi Orders mein kuch common functionalities hain:

- OrderId
- ClientId
- Quantity
- Price
- ValidateOrder()
- RouteOrder()

Lekin har Order ka actual processing logic different ho sakta hai.

Toh hum ek Abstract Class banayenge:

`OrderBase`

Iske andar:

- Common Properties
- Common Methods
- Abstract ProcessOrder() Method

define karenge.

Ab EquityOrder, FutureOrder aur CommodityOrder is class ko inherit karenge.

**Abstract Class Kyun Use Ki?**

Kyuki in sabhi Orders ke beech ek strong common relationship hai aur hume common state aur implementation reuse karni hai.

**Interface Kyun Nahi Use Kiya?**

Kyuki sirf contract define karna sufficient nahi tha. Hume common properties, state, constructor aur shared implementation bhi chahiye thi.

#### B. Margin Calculation - Interface

Ab Margin Calculation ke liye different calculators hain:

- EquityMarginCalculator
- OptionMarginCalculator
- CommodityMarginCalculator

In sabhi ka purpose Margin Calculate Karna hai, lekin implementation different hai.

Toh hum Interface banayenge:

`IMarginCalculator`

Iske andar:

- CalculateMargin()

define karenge.

Ab different Margin Calculators is Interface ko implement karenge.

**Interface Kyun Use Kiya?**

Kyuki hume ek common contract chahiye tha aur different calculators apni independent implementation provide kar sakte hain.

**Abstract Class Kyun Nahi Use Ki?**

Kyuki in calculators ke beech common base state ya shared implementation ki requirement nahi thi. Sirf common capability define karni thi.

#### C. Payment Processing - Interface

Trading System mein different Payment Methods ho sakte hain:

- UPI
- NEFT
- RTGS
- IMPS

Hum ek Interface banayenge:

`IPaymentProcessor`

Ismein:

- ProcessPayment()
- GetPaymentStatus()

define karenge.

Different Payment Classes apne according implementation provide karengi.

**Interface Kyun?**

Kyuki hume different payment mechanisms ke liye ek common contract chahiye.

**Abstract Class Kyun Nahi?**

Kyuki sabhi payment methods ko ek common base class se inherit karwana necessary nahi hai. Hume sirf payment processing capability define karni hai.

#### D. Notification System - Interface

Humare Trading System mein notifications different channels se send ho sakti hain:

- Email
- SMS
- WhatsApp
- Push Notification

Hum ek Interface banayenge:

`INotificationService`

Ismein:

- SendNotification()

define karenge.

Har Notification Service apna implementation provide karegi.

**Interface Kyun?**

Kyuki notification send karna ek capability hai jo different classes provide kar sakti hain.

**Abstract Class Kyun Nahi?**

Kyuki in classes ke beech common state aur shared implementation ki requirement nahi hai.

---

### 7. Kya Ek Project Mein Abstract Class Aur Interface Dono Use Kar Sakte Hain?

**Yes! Bilkul.**

Ek class simultaneously:

- Ek Abstract Class inherit kar sakti hai.
- Multiple Interfaces implement kar sakti hai.

Example:

`EquityOrder : OrderBase, IAuditable, IValidatable`

Yahan:

- OrderBase se common state aur implementation milegi.
- IAuditable se auditing ka contract milega.
- IValidatable se validation ka contract milega.

**Important:** Abstract Class aur Interface ek doosre ke replacement nahi hain. Dono different problems solve karte hain.

---

### 8. Final Interview Answer

Abstract Class tab use karte hain jab multiple derived classes ke beech common relationship ho aur hume unke beech common state, properties aur implementation share karni ho.

Interface tab use karte hain jab hume kisi class ke liye ek Contract ya Capability define karni ho, jise different classes independently implement kar sakein.

**Simple Rule:**

- Abstract Class = What You Are + Shared Implementation.
- Interface = What You Can Do + Contract.

Example:

Trading System mein different Order Types ke liye Abstract Class use karenge, kyuki unke beech common properties aur processing logic hai.

Lekin Margin Calculator, Payment Processor aur Notification Service ke liye Interfaces use karenge, kyuki ye different classes ko common capabilities provide karne ka contract dete hain.

# Part 7 – Questions Around Constructors & Parent-Child Constructors

## 1. Why Do We Need Constructors?

### Concept

Constructor ka main purpose hota hai **object create hote hi uski initial state set karna.**

Jab bhi hum `new` keyword se class ka object create karte hain, constructor automatically call hota hai.

Constructor help karta hai:
- Instance variables ko initialize karne mein.
- Default values set karne mein.
- Required data assign karne mein.
- Object ko valid state mein initialize karne mein.
- Initial validation aur setup perform karne mein.

### Real-Life Example: Trading Application

Suppose ek customer trading application mein apna account open karta hai.

Backend API se customer ki information receive hoti hai:

- Name
- Age
- Location
- Country

Backend ek new customer object create karta hai.

```csharp
ObjMember newUser = new ObjMember();
```

Yeh default constructor call karega.

Alternatively:

```csharp
ObjMember newUser = new ObjMember(
    "Amit",
    28,
    "Jammu",
    "India"
);
```

Yeh parameterized constructor call karega.

### Example Code

```csharp
class ObjMember
{
    public string Name;
    public int Age;
    public string Location;
    public string Country;

    public decimal Capital = 0;
    public bool VipClient = false;

    // Default Constructor
    public ObjMember()
    {
        Console.WriteLine("Default Constructor Called");
    }

    // Parameterized Constructor
    public ObjMember(string name, int age,
                     string location, string country)
    {
        Name = name;
        Age = age;
        Location = location;
        Country = country;
    }
}
```

### Types of Constructors

**1. Default Constructor**

- A constructor without parameters.
- If we don't define any instance constructor, the compiler automatically provides a parameterless constructor.
- If we define our own constructor, the compiler does not automatically provide another default constructor.

```csharp
class Account
{
    public Account()
    {
        Console.WriteLine("Default Constructor");
    }
}
```

**2. Parameterized Constructor**

- Accepts parameters.
- Used to initialize an object with user-provided values.

```csharp
class Account
{
    public string Name;

    public Account(string name)
    {
        Name = name;
    }
}
```

**3. Private Constructor**

- A constructor declared with the private access modifier.
- Prevents code outside the class from directly creating an instance using that constructor.
- Commonly used in Singleton and utility class patterns.

```csharp
class Database
{
    private Database()
    {
        Console.WriteLine("Private Constructor");
    }
}
```

**4. Copy Constructor**

- A constructor that accepts an existing object of the same class.
- Used to create a new object by copying values from an existing object.
- C# does not automatically generate copy constructors; we define them ourselves.

```csharp
class Account
{
    public string Name;
    public decimal Balance;

    public Account(string name, decimal balance)
    {
        Name = name;
        Balance = balance;
    }

    // Copy Constructor
    public Account(Account oldAccount)
    {
        Name = oldAccount.Name;
        Balance = oldAccount.Balance;
    }
}
```

Usage:

```csharp
Account account1 = new Account("Amit", 50000);

Account account2 = new Account(account1);
```

Now account2 has the copied values of account1, but it is a separate object.

---

## 2. In Parent-Child Classes, Which Constructor Fires First?

### Concept

Jab inheritance hoti hai, aur hum child class ka object create karte hain, toh **parent class ka instance constructor pehle execute hota hai, phir child class ka constructor execute hota hai.**

Reason:

Child class parent class ke members inherit karti hai.

Isliye parent class ka initialization complete hona zaroori hai before child class initialization proceeds.

**Father ke Bina , Son Ho hi Nai Sakta ha**

### Example

```csharp
class Parent
{
    public Parent()
    {
        Console.WriteLine("Parent Constructor");
    }
}

class Child : Parent
{
    public Child()
    {
        Console.WriteLine("Child Constructor");
    }
}

class Program
{
    static void Main()
    {
        Child obj = new Child();
    }
}
```

### Output

```text
Parent Constructor
Child Constructor
```

### Execution Flow

```text
new Child()
     |
     v
Parent Constructor
     |
     v
Child Constructor
```

### Interview Answer

Whenever we create an object of a child class, the parent class constructor executes first, followed by the child class constructor.

This happens because the child object contains the inherited parent-class portion, which must be initialized first.

---

## 3. How Are Initializers Executed?

### Concept

Initializer ka purpose hota hai constructor execute hone se pehle fields ko initial values assign karna.

C# mein instance field initializers execute hote hain before the base class instance constructor executes.

### Example

```csharp
class Parent
{
    int a = 10;

    public Parent()
    {
        Console.WriteLine("Parent Constructor");
    }
}

class Child : Parent
{
    int b = 20;

    public Child()
    {
        Console.WriteLine("Child Constructor");
    }
}
```

### Execution Order

```text
1. Child field initializers execute
2. Parent field initializers execute
3. Parent constructor executes
4. Child constructor executes
```

### Output

```text
Parent Constructor
Child Constructor
```

Note: Field initializers don't automatically print anything. They initialize fields before constructor bodies execute.

### Important Interview Point

Instance field initializers execute in textual order within their respective class.

The child class field initializers execute before the parent constructor body, but after the child constructor's base-constructor arguments have been evaluated.

---

## 4. How Are Static Constructors Executed in Parent-Child Classes?

### Concept

Static constructors are different from normal constructors.

- Static constructor belongs to the class, not an object.
- It executes only once per type, per application domain.
- It cannot have parameters.
- It cannot have an access modifier.
- It is used to initialize static fields.

### Example

```csharp
class Parent
{
    static Parent()
    {
        Console.WriteLine("Parent Static Constructor");
    }

    public Parent()
    {
        Console.WriteLine("Parent Instance Constructor");
    }
}

class Child : Parent
{
    static Child()
    {
        Console.WriteLine("Child Static Constructor");
    }

    public Child()
    {
        Console.WriteLine("Child Instance Constructor");
    }
}
```

### Execution

```csharp
Child obj = new Child();
```

### Output

```text
Parent Static Constructor
Child Static Constructor
Parent Instance Constructor
Child Instance Constructor
```

### Explanation

When the Child type is initialized, its base type Parent must also be initialized first.

Therefore:

1. Parent static constructor.
2. Child static constructor.
3. Parent instance constructor.
4. Child instance constructor.

Static constructors execute once, whereas instance constructors execute whenever a new object is created.

---

## 5. When Does a Static Constructor Fire?

### Concept

Static constructor automatically execute hota hai when the runtime initializes a type.

Commonly, this happens before:

1. The first instance of that type is created.
2. A static member of that type is accessed.

### Example 1: Object Creation

```csharp
class Trading
{
    static Trading()
    {
        Console.WriteLine("Static Constructor");
    }

    public Trading()
    {
        Console.WriteLine("Instance Constructor");
    }
}

class Program
{
    static void Main()
    {
        Trading obj = new Trading();
        Trading obj2 = new Trading();
    }
}
```

### Output

```text
Static Constructor
Instance Constructor
Instance Constructor
```

Notice:

Static constructor executes only once, but instance constructor executes twice.

### Example 2: Static Member Access

```csharp
class Trading
{
    public static int Capital = 50000;

    static Trading()
    {
        Console.WriteLine("Static Constructor Called");
    }
}

class Program
{
    static void Main()
    {
        Console.WriteLine(Trading.Capital);
    }
}
```

### Output

```text
Static Constructor Called
50000
```

### Important Interview Points

- Static constructor is called automatically by CLR.
- It executes only once per type.
- It cannot be called manually.
- It cannot accept parameters.
- It cannot have access modifiers.
- It cannot be overloaded.
- It executes before the first instance creation or qualifying static member access.
- Static constructors are not inherited.
- If a static constructor throws an exception, the type initialization fails and the type generally cannot be used successfully afterward.

---

## Quick Revision – Constructor Execution Order

### Normal Parent-Child Object Creation

```text
Child Object Creation
        |
        v
Child Field Initializers
        |
        v
Parent Field Initializers
        |
        v
Parent Constructor
        |
        v
Child Constructor
```

### Static + Instance Constructors

```text
First Child Type Initialization
        |
        v
Parent Static Constructor
        |
        v
Child Static Constructor
        |
        v
Child Object Initialization
        |
        v
Child Field Initializers
        |
        v
Parent Field Initializers
        |
        v
Parent Instance Constructor
        |
        v
Child Instance Constructor
```

*Note: The static and instance initialization rules above describe the usual case where the child type is initialized as part of creating its first instance, without explicit static-constructor timing changes.*

## Important For Interview
### 1. Why do we need constructors?

Constructor ka main purpose hota hai object create hote hi uski initial state set karna.

It initializes instance variables and ensures that an object starts with valid initial values.

### 2. What is the difference between constructor and method?

**Constructor:**
- Object ki initial values set karta hai.
- Object ko initial state provide karta hai.
- Automatically execute hota hai when an object is created.

**Method:**
- Object ka behaviour define karta hai.
- Iske andar instructions/business logic hota hai.
- Method execute hone ke baad object ki state change bhi ho sakti hai.

**Example: Trading Application**

Constructor: Account create karte waqt initial balance ₹0 set karna.

Method: Deposit() execute karke account balance ₹10,000 increase karna.

### 3. Can constructors be overloaded?

Yes, we can overload constructors.

Ek class ke andar multiple constructors bana sakte hain with different parameter lists.

```csharp
class Account
{
    public Account()
    {
    }

    public Account(string name)
    {
    }

    public Account(string name, int age)
    {
    }
}
```

### 4. Can constructors be inherited?

Constructors cannot be inherited in C#.

Parent class ke constructors child class ko inherit nahi hote.

However, child class `base()` keyword use karke parent class ke constructor ko call kar sakti hai.

```csharp
class Parent
{
    public Parent()
    {
        Console.WriteLine("Parent Constructor");
    }
}

class Child : Parent
{
    public Child()
    {
        Console.WriteLine("Child Constructor");
    }
}
```

**Interview Answer:**

Constructors are not inherited in C#. However, a child class can explicitly call the parent class constructor using the `base` keyword.

### 5. Can a constructor be private?

Yes, constructors can be private.

Mainly used for:

1. Singleton Design Pattern.
2. Utility classes where object creation should be restricted.
3. Controlling object creation inside the class.

Private constructor prevents external classes from directly creating objects using that constructor.

### 6. What is a copy constructor?

Copy constructor mein hum ek existing object ko parameter ki tarah pass karte hain.

Us existing object ki values use karke ek new object create karte hain.

```csharp
class Account
{
    public string Name;
    public int Balance;

    public Account(Account oldAccount)
    {
        Name = oldAccount.Name;
        Balance = oldAccount.Balance;
    }
}
```

**Important:** Copy constructor creates a separate object. Depending on implementation, it can perform shallow or deep copying.

### 7. What happens if we don't create a constructor?

Agar hum class mein koi instance constructor define nahi karte, toh compiler automatically ek parameterless constructor provide karta hai.

```csharp
class Account
{
    public string Name;
}
```

Compiler effectively provides:

```csharp
public Account()
{
}
```

**Important Interview Point:**

Agar hum khud ek parameterized constructor define kar dete hain, toh compiler automatically default parameterless constructor provide nahi karega.

### 8. What is constructor chaining?

Constructor chaining ka matlab hota hai ek constructor se doosre constructor ko call karna.

Iska main purpose duplicate initialization code ko avoid karna hota hai.

C# mein constructor chaining do ways se hoti hai:

1. `this()` – Same class ke another constructor ko call karta hai.
2. `base()` – Parent class ke constructor ko call karta hai.

### 9. What is the use of `this()`?

**Correct Answer:**

`this()` ka use same class ke another constructor ko call karne ke liye hota hai.

```csharp
class Account
{
    public Account() : this("Amit")
    {
        Console.WriteLine("Default Constructor");
    }

    public Account(string name)
    {
        Console.WriteLine("Name: " + name);
    }
}
```

**Output:**

```text
Name: Amit
Default Constructor
```

**Important:** `this()` must be used in the constructor initializer, not inside the constructor body.

### 10. What is the use of `base()`?

**Correct Answer:**

`base()` ka use parent class ke constructor ko call karne ke liye hota hai.

```csharp
class Parent
{
    public Parent(string name)
    {
        Console.WriteLine("Parent: " + name);
    }
}

class Child : Parent
{
    public Child() : base("Amit")
    {
        Console.WriteLine("Child Constructor");
    }
}
```

**Output:**

```text
Parent: Amit
Child Constructor
```

### 11. Which constructor executes first in inheritance?

Parent constructor executes first, followed by the child constructor.

```text
Parent Constructor
Child Constructor
```

Reason: Parent class initialization must complete before the child constructor body executes.

### 12. What is the difference between static and instance constructors?

**Your Answer: Correct, with one correction ✅**

### Static Constructor

- Static constructor belongs to the class, not an individual object.
- Executes only once per type.
- Used to initialize static members.
- Executes before the first instance is created or qualifying static member access.

### Instance Constructor

- Belongs to an individual object.
- Executes every time a new object is created.
- Used to initialize instance members.
- Every object has its own instance data.

**Example:**

```csharp
class Account
{
    static Account()
    {
        Console.WriteLine("Static Constructor");
    }

    public Account()
    {
        Console.WriteLine("Instance Constructor");
    }
}
```

### 13. When does a static constructor execute

Static constructor does not necessarily execute at the start of the program.

It executes automatically when the runtime initializes that particular type.

Mainly:

1. Before the first instance of that type is created.
2. Before a qualifying static member of that type is accessed.

**Example:**

```csharp
class Trading
{
    static Trading()
    {
        Console.WriteLine("Static Constructor");
    }
}
```

If the Trading class is never used, its static constructor may never execute.

### 14. Can we call a static constructor manually?

No, we cannot call a static constructor manually.

CLR automatically manages its execution.

### 15. Can a static constructor be overloaded?

No, static constructors cannot be overloaded.

Reason:

- Static constructors cannot have parameters.
- A class can have only one static constructor.
- Therefore, static constructor overloading is not possible.

### 16. Can a static constructor have parameters?

No, static constructors cannot have parameters.

```csharp
class Account
{
    static Account()
    {
        // Valid
    }
}
```

### 17. Do static constructors participate in inheritance?

No, static constructors are not inherited.

Parent and child classes can have their own independent static constructors.

For example:

```csharp
class Parent
{
    static Parent()
    {
        Console.WriteLine("Parent Static");
    }
}

class Child : Parent
{
    static Child()
    {
        Console.WriteLine("Child Static");
    }
}
```

Both static constructors belong to their respective classes.

When Child is initialized, Parent is initialized first.

### 18. What happens if a static constructor throws an exception?
Agar static constructor ke andar exception throw hoti hai, toh CLR type initialization fail kar deta hai.

Generally:

- Runtime throws `TypeInitializationException`.
- Static constructor is not executed again.
- That type cannot be successfully initialized afterward in the same application domain.

**Example:**

```csharp
class Trading
{
    static Trading()
    {
        throw new Exception("Initialization Failed");
    }
}
```

### 19. What is the execution order of field initializers and constructors?
Correct execution order when creating a child object:

1. Child instance field initializers.
2. Parent instance field initializers.
3. Parent constructor body.
4. Child constructor body.

**Example:**

```csharp
class Parent
{
    int a = Print("Parent Initializer");

    public Parent()
    {
        Console.WriteLine("Parent Constructor");
    }

    static int Print(string msg)
    {
        Console.WriteLine(msg);
        return 10;
    }
}

class Child : Parent
{
    int b = PrintChild();

    public Child()
    {
        Console.WriteLine("Child Constructor");
    }

    static int PrintChild()
    {
        Console.WriteLine("Child Initializer");
        return 20;
    }
}
```

**Output:**

```text
Child Initializer
Parent Initializer
Parent Constructor
Child Constructor
```

Remember: Field initializers and constructor bodies have different execution orders.

### 20. What happens when both parent and child have static constructors?

**Correct Answer:**

When the child type is initialized, the parent type must be initialized first.

Therefore, in the normal first-time child object creation scenario:

```text
Parent Static Constructor
Child Static Constructor
Parent Instance Constructor
Child Instance Constructor
```

**Important:**

- Static constructors are not inherited.
- Each class has its own static constructor.
- Each static constructor executes only once per type.
- Parent type initialization happens before child type initialization.

---



# Part 8 – Questions Around Shadowing, Sealed, Nested Classes and Partial Classes

## 1. What is Shadowing?

### Concept

- Shadowing ko **Member Hiding** bhi bola jata hai.
- Shadowing mein child class, parent class ke member ko hide kar deti hai.
- Parent class ke paas variables, properties aur methods ho sakte hain.
- Jab child class, parent class se inherit hoti hai aur same name se apna member declare karti hai, toh child class ka member parent class ke member ko hide kar deta hai.
- Is process ko **Shadowing ya Member Hiding** kehte hain.

### Use Case

- Suppose tumhare paas ek Trading System hai.
- Is system mein har type ke user ke liye ek common base class hai, jiska naam `User` hai.
- Is `User` base class mein ek field hai `Brokerage`, jiski default value `1%` hai.
- Is base class se 4 child classes derived hain.
- Sabhi child classes common `Brokerage` field ko use karti hain.
- But ek child class hai `VIPUser`, jahan brokerage `0.1%` set karni hai.
- Toh VIP users ke case mein hum child class mein same name ka member declare karke parent class ke member ko hide kar sakte hain.
- Is tarah VIP users ke liye brokerage ki default value `0.1%` ho jayegi.

### Important Points

1. Member Hiding ke liye hum child class mein `new` keyword ka use karte hain.

```csharp
public new int Capital = 50000;
```

2. Parent class ke hidden member ko access karne ke liye hum parent class ka reference use kar sakte hain.

```csharp
((ParentClass)childObj).Capital;
```

---

## 2. Explain Method Hiding?

### Concept

- Method Hiding, Shadowing ka hi ek part hai.
- Jab child class, parent class ke method ke same name se apna method declare karti hai, toh child class ka method parent class ke method ko hide kar deta hai.
- Method Hiding perform karne ke liye hum `new` keyword ka use karte hain.

### Important Points

1. Agar object ko child class reference se access karte hain, toh child class ka method call hota hai.
2. Agar object ko parent class reference se access karte hain, toh parent class ka method call hota hai.
3. Method Hiding reference type par depend karti hai, actual object type par nahi.
4. Method Hiding runtime polymorphism support nahi karti.

---

## 3. Shadowing vs Overriding?

### Shadowing

- Shadowing mein `new` keyword ka use hota hai.
- Child class, parent class ke member ko hide karti hai.
- Ismein runtime polymorphism nahi hota.
- Parent class ka hidden member accessible rehta hai.
- Method call reference type ke according decide hota hai.

### Overriding

- Overriding mein child class ke andar `override` keyword ka use hota hai.
- Child class, parent class ke virtual method ki implementation ko replace karti hai.
- Ismein runtime polymorphism hota hai.
- Parent class ki implementation ko `base` keyword se access kar sakte hain.
- Method call actual object type ke according runtime par decide hota hai.

---

## 4. When Do We Need Shadowing?

- Shadowing ki help se hum parent class ke kisi member ko child class mein hide karke uska different implementation ya value provide kar sakte hain.
- Suppose tumhare paas ek Trading System hai.
- Is system mein jitne bhi types ke users hain, sabhi ke liye default brokerage `1%` hai.
- Ye common brokerage value parent `User` class mein define hai.
- But ek special child class hai `VIPUser`, jahan brokerage `0.1%` hai.
- Toh hum `VIPUser` class mein `new` keyword ka use karke parent class ke member ko hide kar sakte hain.
- Is case mein humein sirf usi child class mein Shadowing implement karni hai jahan different requirement hai.

### Why Not Use Overriding?

- Agar hum `virtual` aur `override` ka use karte hain, toh humein un child classes mein method override karna padega jahan different implementation required hai.
- Lekin Shadowing mein hum sirf required child class mein `new` keyword ka use karke parent member ko hide kar sakte hain.
- Isliye jab humein parent member ko hide karna ho aur runtime polymorphism ki requirement na ho, tab Shadowing useful ho sakti hai.

---

## 5. Explain Sealed Classes. Can We Create an Instance of a Sealed Class?

### Concept

- Sealed Class ka main purpose inheritance ko prevent karna hota hai.
- Koi bhi doosri class sealed class ko inherit nahi kar sakti.
- Lekin hum sealed class ka object create kar sakte hain.
- Sealed class ke andar methods, properties, fields aur constructors define kar sakte hain.
- Sealed class declare karne ke liye hum `sealed` keyword ka use karte hain.

### Example

- Suppose hum ek Trading System develop kar rahe hain.
- Humein ek `BrokerageCalculator` class create karni hai.
- Hum nahi chahte ki future mein koi child class is Brokerage Calculator ko inherit karke uske existing behaviour ko change kare.
- Toh hum `BrokerageCalculator` class ko `sealed` declare kar sakte hain.
- Isse koi bhi class isko inherit nahi kar payegi.

### Important Points

1. We cannot inherit a sealed class.
2. We can create an instance of a sealed class.
3. We can seal a method using the `sealed` keyword, but only when overriding an inherited virtual method.
4. A sealed class cannot declare new virtual methods for further overriding.
5. A sealed class can have constructors.
6. A sealed class can contain static and non-static members.

---

## 6. What Are Nested Classes and When Do We Use Them? Can Nested Classes Access Outer Class Variables? Can We Have Public and Protected Access Modifiers in Nested Classes?

### Concept

- Nested Class ka matlab hota hai ek class ke andar doosri class declare karna.
- Matlab hum ek Outer Class create karte hain aur uske andar ek Inner Class (Nested Class) define kar dete hain.
- Nested Classes ka use tab karte hain jab ek class ki functionality doosri class se closely related hoti hai.
- Iski help se hum related classes ko logically ek jagah group kar sakte hain.
- Isse code organization aur maintainability improve hoti hai.

### Example

- Suppose tumhare paas ek Trading System hai.
- Is system mein ek `User` class hai.
- Is `User` class ke andar hum different nested classes define kar sakte hain, jaise:
  - `KYC` Class
  - `Banking` Class
  - `UserSettings` Class
  - `Margin` Class
- Is tarah hum user se related functionality ko ek single outer class ke andar logically group kar sakte hain.
- Future mein agar koi issue aata hai, toh related functionality ko identify aur debug karna easier ho jata hai.

### Can Nested Classes Access Outer Class Variables?

**Yes.**

- Nested class outer class ke members ko access kar sakti hai, including private, public, protected aur internal members, subject to normal accessibility rules.
- Lekin nested class ko outer class ka object automatically nahi milta.
- Agar humein outer class ke non-static variables ya methods access karne hain, toh outer class ka object reference required hota hai.
- Nested class outer class ke private members ko bhi access kar sakti hai.

### Can We Have Public and Protected Access Modifiers in Nested Classes?

**Yes.**

- Hum nested class ke saath `public`, `private`, `protected` aur `internal` jaise access modifiers use kar sakte hain.
- Nested class ki accessibility uske declared access modifier par depend karti hai.
- Nested classes ke apne access modifiers ho sakte hain, just like other class members.

---

## 7. Explain Partial Classes? In What Scenarios Do We Use Partial Classes?

### Concept

- Partial Class ka matlab hota hai ek hi class ki definition ko multiple files ya parts mein divide karna.
- Hum ek class ke different parts ko separate files mein likh sakte hain.
- Iske liye hum `partial` keyword ka use karte hain.
- Compile time par compiler in sabhi parts ko combine karke ek single class bana deta hai.
- Sabhi parts ka class name same hona chahiye aur unhe same namespace aur assembly mein belong karna chahiye.

### Example

Suppose humare paas ek class hai `User`.

Hum complete class ko ek hi file mein likhne ke bajaye multiple files mein divide kar sakte hain:

- `User.cs` – Common user information contain karegi.
- `User.KYC.cs` – KYC-related functionality contain karegi.
- `User.Banking.cs` – Banking-related functionality contain karegi.
- `User.Settings.cs` – User settings contain karegi.

Ye sabhi files milkar ek hi `User` class represent karti hain.

### In What Scenarios Do We Use Partial Classes?

1. **WinForms Applications**
   - Windows Forms applications mein partial classes ka use commonly hota hai.
   - Ismein automatically generated Designer Code aur developer-written code ko separate files mein maintain kiya jata hai.

2. **Large Classes**
   - Jab kisi class ke andar bahut zyada lines of code hoti hain, toh hum usko multiple files mein divide kar sakte hain.
   - Isse code organization aur readability improve hoti hai.

3. **Team Development**
   - Multiple developers same class ke different parts par separate files mein work kar sakte hain.
   - Isse team development easier ho jata hai.

4. **Auto-Generated Code**
   - Jab tools automatically code generate karte hain, toh Partial Classes ki help se hum apna custom code separate file mein likh sakte hain.
   - Isse generated code ko directly modify karne ki need nahi hoti.
   - Future mein code regenerate hone par bhi custom code safe rehta hai.

---

# Part 9 - Questions Around SOLID principles , Dependency injection (DI) and IOC
## 1 :- What is SOLID ?


## 2 :- What is the full form of SOLID ?
## 3 :- What is the goal of SOLID ?
## 4 :- Explain SRP with A example ?
## 5 :- What is the benefit of SRP ?
## 6 :- Explain OCP with a example ?
## 7 :- What is the  benefit of OCP ?
## 8 :- Can you explain LISKOV Principle and it's violation?
## 9 :- How can we fix LISKOV Problem ?
## 10 :- Explain Interface Segregation Principle ?
## 11 :- Is there a connection between LISKOV and ISP ?
## 12 :- Define dependency inversion ?
## 13 :- What is higher level module and lower level module ?
## 14 :- How does dependency inversion benefit, show with an example ?
## 15 :- Will only Dependency inversion solve decoupling problem ?
## 16 :- Why do developers  move object creation outside high lever module ?
## 17 :- Explain IOC ( Inversion of Control) ?
## 19 :- Explain Dependency Injection with an example ?
## 20 :- Is SOLID, IOC and DI design pattern or Principle?
## 21 :- Is only SOLID Enough for good code/ architecture ?