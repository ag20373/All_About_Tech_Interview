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

# Part 3 