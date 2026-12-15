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


## 11 :- Can garbage collector claim unmanaged objects ?
## 12 :- What is the importance of CTS ?
## 13 :- Explain CLS ?
## 14 :- Difference between Stack vs Heap ?
## 15 :- What are Value types & Reference types?
## 16 :- Explain boxing and unboxing ?
## 17 :- What is consequence of boxing and unboxing ?
## 18 :- Explain casting, implicit casting and explicit casting ?
## 19 :- What can happen during explicit casting ?
## 20 :- Differentiate between Array and ArrayList ?
## 21 :- Whose performance is better array or arraylist ?
## 22 :- What are generic collections ?
## 23 :- What are threads (Multithreading)?
## 24 :- How are threads different from TPL ?
## 25 :- How do we handle exceptions in C#(try/catch)?
## 26 :- What is the need of finally?
## 27 :- Why do we need the out keyword ?
## 28 :- What is the need of Delegates ?
## 29 :- What are events ?
## 30 :- What's the difference between Abstract class and int##