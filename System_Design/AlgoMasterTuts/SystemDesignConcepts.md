# Core Concepts

## Q1: What Is System Design?

### The Problem If We Don't Understand System Design

Socho tumne ek **Photo Sharing Application** banayi, jisme users:

- Sign Up / Login kar sakte hain.
- Photos upload kar sakte hain.
- Other users ko follow kar sakte hain.
- Apni feed scroll kar sakte hain.
- Photos like aur share kar sakte hain.

Initially, tumne poori application ka code likha aur usse ek **single server** par deploy kar diya.

Everything worked perfectly!

In fact, starting mein ek single server easily 1,000 users ko handle kar sakta hai aur unka data, photos aur other information store kar sakta hai.
![alt text](/System_Design/AlgoMasterTuts/Photos/image.png)

**Now, Imagine Your Application Starts Growing!**

Ab imagine karo ki tumhari application popular ho gayi aur millions of users daily use karne lage.

Tumhara photo upload karne ka code toh same hi rehne wala hai, lekin ab tumhe kuch completely different types of problems solve karni padengi.

**Problems Like:**

1. **Storage:** Millions of users ki photos aur data kahan store karoge? Kya ek single server itna data store kar payega?

2. **Failures:** Agar tumhara single server crash ho gaya, toh kya hoga? Kya poori application down ho jayegi?

3. **Distance & Latency:** Agar tumhara server USA mein hai, toh India ke users ko photos aur feed quickly kaise deliver karoge?

4. **Traffic Spikes:** Imagine karo kisi popular creator ne ek photo post ki aur millions of users ek hi time par us photo ko view ya like karne lage. Kya tumhara server itna traffic handle kar payega?

**This Is Where System Design Comes Into The Picture!*

Ye problems ab sirf code likhne ya kisi function ko optimize karne se solve nahi hongi.

Ab tumhe decide karna hoga:

- Data kahan store hoga?
- Kitne servers ki zaroorat hogi?
- Servers aapas mein kaise communicate karenge?
- Server failure hone par application kaise available rahegi?
- Millions of requests ko efficiently kaise handle karoge?

**These problems are solved through System Design.**

System Design is all about deciding how different components of an application (Servers, Databases, Caches, Load Balancers, etc.) work together to build a system that is Scalable, Reliable, Available and Performant.

### What Does System Design Mean?

System Design ek **process** hai jisme hum decide karte hain ki ek application ko build karne ke liye kaun-kaun se components ki zaroorat hogi.

Is process mein hum decide karte hain:

- **Components:** Application mein kaun-kaun se components hone chahiye?
- **Responsibilities:** Har component ki kya responsibility hogi?
- **Communication:** Different components ek dusre ke saath communicate kaise karenge?
- **Data Flow:** Data ek component se dusre component tak kaise travel karega?

**System Design vs Writing Code**

System Design, code likhne se ek higher level par operate karta hai.

**When You Write Code:**

Tum decide karte ho ki application ke andar:

- Kaun se Functions aur Classes hone chahiye.
- Kaun se Data Structures aur Algorithms use honge.
- Different functions aur classes ek dusre ke saath kaise interact karenge.

**When You Do System Design:**

Tumhe application ke overall architecture ke baare mein sochna hota hai:

- **Servers:** Application ko run karne ke liye kitne servers chahiye?
- **Databases:** Application ka data kahan aur kaise store hoga?
- **Cache:** Frequently accessed data ko quickly kaise retrieve karenge?
- **Queues:** Background tasks aur asynchronous processing kaise handle hogi?
- **Storage:** Images, videos aur files kahan store hongi?
- **Networks:** Different components ek dusre ke saath communicate kaise karenge?

Iske saath-saath tumhe unexpected situations bhi handle karni hoti hain:

- Server Failure
- Database Slowdown
- Network Failure
- Unexpected Traffic Spikes
- Increasing Number of Users

**The Main Goal of System Design**

A design that works perfectly on a single server during a normal day should continue working even when:

- A database becomes slow.
- A server suddenly crashes.
- Traffic doubles overnight.
- Millions of users access the application simultaneously.

**In short, System Design is not just about making an application work. It's about making sure that it continues to work efficiently as the application grows and unexpected problems occur.**

### Starting With Requirements

Every System Design starts with **Requirements**.

Before writing a single line of code or designing the architecture, we must understand what exactly we are trying to build.

Agar humein requirements hi clear nahi hongi, toh hum decide nahi kar payenge ki application mein kaun-se features hone chahiye aur unhe implement kaise karna hai.

Requirements are mainly divided into **2 Types:**

1. Functional Requirements

Functional Requirements define **WHAT an application should do.**

In simple words, ye batate hain ki application ke andar users kya-kya actions perform kar sakte hain.

**Example: Photo Sharing Application**

- Upload a Photo.
- Follow Other Users.
- Like a Post.
- View News Feed.
- Create an Account / Login.

Functional Requirements help us identify:

- Which features our application needs.
- Which APIs we need to build.
- Which components are required to support those features.

**Important:** Each feature usually maps to one or more APIs, and each API interacts with specific components of the system.

For example, when a user uploads a photo, the Upload Photo API might interact with an application server, database and object storage.

2. Non-Functional Requirements

Non-Functional Requirements define **HOW WELL an application should perform.**

Ye describe karte hain ki application ko kitna fast, reliable, available aur scalable hona chahiye.

**Example: Photo Sharing Application**

- **Performance:** User ki feed 200 ms ke andar load honi chahiye.
- **Availability:** Agar ek server fail ho jaye, tab bhi application available rehni chahiye.
- **Reliability:** User ki uploaded photo successfully save honi chahiye aur lost nahi honi chahiye.
- **Scalability:** Application millions of users aur increasing traffic handle kar sake.

Non-Functional Requirements help us decide:

- How different components should be designed.
- How much capacity our system needs.
- How to handle server and database failures.
- How to maintain performance under heavy traffic.
- How to ensure data durability and availability.

**Functional vs Non-Functional Requirements**

| Functional Requirements | Non-Functional Requirements |
|---|---|
| What the system should do. | How well the system should perform. |
| Define application features. | Define system quality attributes. |
| Upload a Photo. | Photo upload should complete within a specified time. |
| Like a Post. | Like requests should handle high traffic. |
| View News Feed. | Feed should load within 200 ms. |
| Follow a User. | Application should remain available during server failure. |

**Remember:**

Functional Requirements tell us WHAT to build.

Non-Functional Requirements tell us HOW WELL we need to build it.

Both are equally important because building an application that has all the required features but performs poorly under real-world traffic is not a successful system design.