# Core Concepts

## Q1 : System Design?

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
![alt text](/System_Design/AlgoMasterTuts/Photos/image.png)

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

## Q2 : Scalability
### The Problem 
**Scalability** ka simple matlab hai: jab aapki app par users aur data badhte hain, toh bina app slow ya crash kiye us extra load ko handle karne ki capacity.

Is concept ko ek chhoti si kahani se samajhte hain:

#### 1. Shuruat: Ek Chhoti Dukaan (Single Server)
Socho aapne ek chhota sa cafe (Social Media App) khola hai. 
* Aap hi order lete hain aur aap hi coffee banate hain (**Application**).
* Saara samaan aur hisab-kitab ek hi almari mein rakha hai (**Database**).
* Jab din mein sirf 10–20 customers (**Users**) aate hain, toh sab kuch bahut smoothly chalta hai. Coffee turant milti hai aur koi dikkat nahi hoti.

#### 2. Problem: Dukaan par Bheed Badh Gayi (High Traffic)
Achanak aapka cafe viral ho gaya aur ab ek hi time par 5,000 customers aa gaye:
* **Requests waiting in line:** Customers ki lambi line lag gayi hai. Har koi apni feed dekhna ya post daalna chahta hai.
* **CPU at 100%:** Aap akela kaam karte-karte thak gaye hain. Dimag aur haath 100% capacity par chal rahe hain, lekin phir bhi kaam khatam nahi ho raha.
* **Slow pages and timeouts:** Coffee milne mein ghanton lag rahe hain (App slow ho gayi hai), aur kai customers tang aakar bina coffee liye wapas chale jaate hain (**Timeouts / Errors**).

#### 3. Solution: Scalability (Bheed ko Kaise Handle Karein?)
Is bheed ko sambhalne ke liye aapke paas do tareeke hain, jinhe **Scaling** kehte hain:

| Tareeka | Asli Duniya ka Example | Technical Matlab |
| :--- | :--- | :--- |
| **Vertical Scaling** (Scale Up) | Akela barista (aap) superman ban jaye — tez haath chalaye aur badi coffee machine le aaye. | Ek hi server mein aur zyada **RAM, CPU aur Storage** daal dena (jaise 8GB RAM se 64GB RAM kar dena). |
| **Horizontal Scaling** (Scale Out) | Cafe mein 10 aur naye workers rakh lena aur 5 alag-alag almariyan laga dena. | Ek server ki jagah **10–20 chhote servers** laga dena, taaki sab milkar kaam baant lein. |

#### Summary (Ek Line Mein)
Jab kam users hote hain toh ek hi computer (server) par app aur database chal jaate hain, lekin jab users lakhon mein pahunchte hain, toh system ko crash hone se bachane aur speed banaye rakhne ke liye servers ki taakat ya ginti badhani padti hai — isi process ko **Scalability** kehte hain.


### What Scalability Means
**Scalability** ka matlab hai system mein extra resources (jaise RAM, CPU, ya naye servers) add karke zyada load ko handle karne ki ability — bina performance aur speed kharab kiye.

#### 1. Goal Kya Hota Hai? (Load Badhe, Par Speed Wahi Rahe)
Maan lo aapki app abhi **1,000 requests per second** handle karti hai aur har request ka jawab **50 ms** (milliseconds) mein milta hai.
* **Goal:** Aap chahte hain ki app **5,000 requests per second** handle kare, lekin response time tab bhi **50 ms** hi rahe (app slow na ho).
* **Upay:** Iske liye aap ya toh server ki RAM/CPU badhayenge, ya kaam baantne ke liye naye servers add karenge.

#### 2. Resources Double Karne Se Capacity Hamesha Double Nahi Hoti
Zaroori nahi ki aapne 1 ki jagah 2 servers laga diye toh speed ya capacity double ho jaye.
* **Bottleneck (Rukawat):** Agar aapne naya **Application Server** toh laga diya, lekin saari requests abhi bhi ek hi purane aur slow **Database** par jaakar atak rahi hain, toh naya server lagane ka koi fayda nahi hoga.
* **Asli Baat:** Resources tabhi kaam aate hain jab wo us hisse ki madad karein jahan asli bheed ya rukawat ho.

#### 3. Scalability "Yes ya No" Wali Cheez Nahi Hai
Koi bhi system har tarah ki growth ke liye ek jaisa scale nahi karta. Ek system ek cheez mein achha scale kar sakta hai aur doosri mein fail ho sakta hai. Isliye hamesha clear hona chahiye ki **kya badh raha hai**:
* **Requests ki ginti:** Kitne log ek second mein click ya refresh kar rahe hain.
* **Active Users:** Kitne log ek hi waqt par app chala rahe hain.
* **Stored Data:** Kitne photos, videos, ya posts database mein jama ho rahe hain.

### Measuring the Load
System ko scale karne ka tareeka chunne se pehle yeh samajhna zaroori hai ki asal mein **kya badh raha hai** (load kahan se aa raha hai). Iske liye hum mainly **3 cheezein** measure karte hain:

#### 1. Load Naapne Ke 3 Tareeke

| Metric (Paimana) | Yeh Kya Naapta Hai? | Example |
| :--- | :--- | :--- |
| **Requests per second (RPS)** | Ek second mein server par kitni requests aa rahi hain. | 1,000 requests/second |
| **Concurrent users** | Ek hi waqt par kitne users app par online aur active hain. | 20,000 users abhi online hain |
| **Data volume** | Database mein kitna data store ho raha hai. | 2 TB ke profiles, posts, aur photos |

* **Zaroori Baat:** Agar aapki app par **10 lakh (1 million) registered users** hain, toh iska matlab yeh nahi ki sab ek hi waqt par app chala rahe hain. Zyadatar log idle (inactive) rehte hain, aur unmein se ek chhota hissa hi ek time par requests bhejta hai.

---

#### 2. Har Request Ka Wazan (Cost) Alag Hota Hai
Sirf requests ki ginti dekhna kaafi nahi hai; yeh bhi dekhna padta hai ki **request kis kaam ki hai**. 
* Ek second mein 1,000 logon ka **profile dekhna** aur 1,000 logon ka **video upload karna** — dono mein requests ki ginti barabar hai, par server par padne wala load zameen-aasman jitna alag hai.

| Request ka Type | Ismein Kya Kaam Hota Hai? | Server par Load (Cost) |
| :--- | :--- | :--- |
| **Profile dekhna (Read a profile)** | Database se ek chhoti si jankari nikal kar dikhana. | **Low** (Bahut kam) |
| **Feed load karna (Load a feed)** | Kayi posts dhoondhna, unhe sahi order mein lagana, aur page taiyar karna. | **Medium** (Thoda zyada) |
| **Video upload karna (Upload a video)** | Video ko process (transcode) karna, badi file save karna, aur CPU ka bhari istemal. | **High** (Bahut zyada) |

#### Summary (Ek Line Mein)
Sirf total users ki ginti kaafi nahi hoti; sahi scaling ke liye humein yeh pata hona chahiye ki **kitni baar requests aa rahi hain** aur **har request server se kitna bhari kaam karwa rahi hai**.

### Finding the Bottleneck
Load naapne ke baad hum yeh dekhte hain ki bheed badhne par **system kaisa behave kar raha hai**. Maan lo normal days mein ek request **50 milliseconds** mein poori hoti thi, par ab **500 milliseconds** le rahi hai aur kuch requests fail bhi ho rahi hain.

Asli dikkat pakadne ke liye hum system ke **4 main hisson** ko check karte hain:

#### 1. Problem Kahan Hai? (4 Main Checks)

| Hum Kya Check Karte Hain | Kya Symptom (Lakshan) Dikhta Hai | Asli Wajah (Likely Cause) |
| :--- | :--- | :--- |
| **CPU usage** | CPU 100% par atka hua hai. | Application itni zyada calculation kar rahi hai jitni CPU cores sambhal nahi pa rahe. |
| **Memory (RAM)** | Memory full ho rahi hai ya out-of-memory errors aa rahe hain. | Chalne wala data itna zyada ho gaya hai ki wo RAM mein fit nahi ho pa raha. |
| **Disk activity** | High I/O wait (disk par data padhne/likhne mein deri). | Database slow hard disk/storage se data read kar raha hai. |
| **Database queries** | Kuch hi queries saara waqt kha rahi hain. | Database mein sahi **index** nahi bana hai ya query kharab tareeke se likhi gayi hai. |

* **Example:** Ho sakta hai aapki app poora CPU kha rahi ho, ya phir wo bas ek slow database query ke khatam hone ka intezar kar rahi ho jise ek chhote se **index** se theek kiya ja sakta hai.

---

#### 2. Bottleneck Kya Hota Hai? (Sabse Kamzor Kadi)
System ka wo hissa jo poore system ki speed aur capacity ko rok kar rakhta hai, use **Bottleneck** kehte hain (jaise badi bottle ka patla munh, jahan se paani dheere nikalta hai).

* Jab aap ek bottleneck ko theek karte hain, toh aksar koi doosra hissa agla bottleneck ban jaata hai.
* Isliye scaling koi ek baar ka kaam nahi, balki ek **lagatar chalne wala loop (cycle)** hai:

1. **Measure the load:** Dekho kitna traffic aur data aa raha hai.
2. **Find the bottleneck:** Pata lagao ki system ka kaunsa hissa slow ho raha hai.
3. **Make one change:** Sirf us ek kamzor hisse ko sudharo (ya upgrade karo).
4. **Measure again:** Dobara check karo ki speed badhi ya nahi. Agar abhi bhi kaafi nahi hai, toh yeh cycle phir se chalao.

#### Summary (Ek Line Mein)
Agar database query slow hai, toh naye application servers add karne se koi fayda nahi hoga — pehle **asli bottleneck dhoondho**, sirf use theek karo, aur phir result check karo.

### Vertical Scaling (Scale Up)
System ko scale karne ka sabse aasan aur pehla tareeka hai: **apne maujooda (existing) server ko hi zyada powerful banana**. Is process ko **Vertical Scaling** ya **Scaling Up** kehte hain.

#### 1. Vertical Scaling Kaise Kaam Karta Hai?
Ismein hum naye servers nahi lagate, balki ek hi machine mein zyada **CPU, RAM, aur Storage** add karte hain (jaise chhote phone ki jagah bada flagship phone lena).
* **Example:** Maan lo aapka purana server **4 CPU cores aur 16 GB RAM** ka hai (`t3.large`). Traffic badhne par aap application ko ek badi machine par shift kar dete hain jismein **8 cores aur 32 GB RAM** hai (jaise `m5.2xlarge` ya `m5.4xlarge`).
* **Fayda:** Aapki application bina kisi bade code change ke pehle ki tarah chalti rehti hai, bas ab wo zyada requests handle kar paati hai.

---

#### 2. Sahi Upgrade Chunna Zaroori Hai
Sirf machine badi kar dena kaafi nahi hai; upgrade us cheez ka hona chahiye jahan asli dikkat ho:
* **CPU full hai:** Toh zyada CPU cores lagayein.
* **Memory (RAM) bhar gayi hai:** Toh zyada RAM add karein.
* **Disk slow hai:** Agar requests slow hard disk ki wajah se atak rahi hain, toh zyada CPU lagane ka koi fayda nahi — wahan **faster storage (SSD/NVMe)** lagani hogi.
* **Network jaam hai:** Toh tez network interface lagayein.

---

#### 3. Vertical Scaling Ke Fayde aur Nuksan (Trade-offs)

| Pros (Fayde) | Cons (Nuksan) |
| :--- | :--- |
| **Simplicity (Aasan):** Sirf ek hi machine ko manage karna padta hai; requests handle karne ka tareeka nahi badalta. | **Hardware ceiling (Aakhiri Seema):** Ek machine ko ek had se zyada powerful nahi banaya ja sakta (jaise `m5.4xlarge` ke baad limit khatam). |
| **No code changes:** Application ke code mein koi badlav nahi karna padta; wo seedha badi machine par chalne lagti hai. | **Cost (Mehnga):** Bahut badi machines bahut mehngi hoti hain — capacity double karne par kharcha aksar usse bhi zyada badh jaata hai. |
| **No network delay:** Sab kuch ek hi computer ke andar hota hai, isliye alag-alag servers ke beech baat karne ka extra time (latency) nahi lagta. | **Downtime:** Machine upgrade karte waqt server ko restart ya band karna pad sakta hai, jisse thodi der ke liye app band rehti hai. |
| — | **Single point of failure:** Kyunki sirf ek hi server hai, agar wo kharab ya crash ho gaya toh poori app band ho jayegi (koi backup server nahi hai). |

#### Summary (Ek Line Mein)
**Vertical Scaling** shuruat mein sabse aasan aur tez upay hai kyunki code nahi badalna padta, lekin ek time ke baad aap **Hardware Ceiling** (ek machine ki aakhiri taakat) par pahunch jaate hain aur usse aage nahi badh sakte.

### Separating the Database
Jaise-jaise aapki application aur grow karti hai, ek hi machine par chalne wale **Application** aur **Database** aapas mein resources ke liye ladne lagte hain. Dono ko ek hi waqt par CPU, RAM, aur disk chahiye hoti hai, jiski wajah se dono ek-doosre ko slow kar dete hain.

Is problem ko solve karne ke liye hum **Application** aur **Database** ko alag-alag machines par shift kar dete hain:

#### 1. Alag-Alag Machines Par Shift Karna (Separation of Concerns)

| Machine (Server) | Kya Upgrade Diya Jaata Hai? | Kyun Zaroori Hai? |
| :--- | :--- | :--- |
| **App Server** | **Zyada CPU** | Users ki requests ko jaldi process karne aur logic chalane ke liye. |
| **Database Server** | **Zyada Memory (RAM) + Faster Disk** | Databases zyada RAM ka istemal karke baar-baar maange jaane wale data ko paas (cache) rakhte hain, taaki slow disk se baar-baar data na padhna pade. |

* **Sabse Bada Fayda:** Ab har machine sirf **ek hi tarah ka kaam** karti hai. Aap bina App Server ko chhue Database Server ko upgrade kar sakte hain, aur bina Database ko roke App Server ko upgrade kar sakte hain.

---

#### 2. Kya Yeh Horizontal Scaling Hai? (Nahi!)
Bhale hi ab humare paas 1 ki jagah **2 machines** ho gayi hain, lekin yeh abhi bhi **Vertical Scaling** hi kehlata hai:
* Kyunki humne ek hi kaam ko baantne ke liye multiple app servers nahi lagaye hain.
* Humne bas do alag-alag kaamon (App aur Database) ko alag machines par rakha hai, aur har machine ko uski zaroorat ke hisab se akela upgrade (**scale up**) kiya hai.

#### Summary (Ek Line Mein)
App aur Database ko alag machines par rakhne se dono ko unki zaroorat ke hisab se resources (App ko CPU, Database ko RAM) mil jaate hain, lekin jab App Server phir se apni limit par pahunchta hai, tab humein kaam ko **multiple machines mein baantne (Horizontal Scaling)** ki zaroorat padti hai.

### Horizontal Scaling 
System ko scale karne ka doosra aur sabse powerful tareeka hai **Horizontal Scaling** (jise **Scaling Out** bhi kehte hain). Ismein hum ek machine ko bada karne ke bajaye **kayee saare servers** lagate hain aur unke aage ek **Load Balancer** rakh dete hain.

#### 1. Horizontal Scaling Kaise Kaam Karta Hai?
* **Load Balancer (Traffic Police):** Jab users requests bhejte hain, toh wo pehle Load Balancer ke paas jaati hain. Load Balancer us traffic ko barabar hisson mein baant kar **App Server 1, App Server 2, App Server 3** par bhej deta hai.
* **Auto-Scaling (Apne Aap Badhna-Ghatna):** Jab traffic badhta hai (jaise koi sale ya viral post), toh system apne aap naye servers add (**Scale Out**) kar deta hai. Jab raat ko traffic kam hota hai, toh extra servers hata (**Scale In**) diye jaate hain taaki paise bachein.
* **No Single Point of Failure:** Agar ek server kharab ya crash ho jaye, toh Load Balancer turant use traffic bhejna band kar deta hai aur baaki healthy servers bina app band kiye users ko sambhal lete hain.

---

#### 2. Ek Badi Problem: The Session Problem
Multiple servers lagane par ek dikkat aati hai:
* Maan lo ek user ne **Log in** kiya aur uski request **Server 1** par gayi. Server 1 ne user ki login details (session) apni local memory (RAM) mein save kar li.
* Agle second user ne page refresh kiya aur Load Balancer ne uski request **Server 2** par bhej di.
* **Dikkat:** Server 2 ke paas us user ka session data nahi hai, isliye user ko lagega ki wo **log out** ho gaya hai!

**Purana Upay — Sticky Sessions (Jo Zyada Achha Nahi Hai):**
Ismein Load Balancer yaad rakhta hai ki kaunsa user kis server par gaya tha aur use har baar wahi bhejta hai. 
* **Nuksan:** Isse traffic barabar nahi bant paata (kisi server par zyada bheed ho jaati hai), aur agar Server 1 crash hua toh uske saare users ka login data gayab ho jaata hai.

---

#### 3. Asli Solution: Stateless Application Servers
Hum chahte hain ki koi bhi healthy server kisi bhi user ki request handle kar sake. Iske liye hum **App Servers ko "Stateless"** bana dete hain (yani server khud apne paas koi user data ya file save nahi rakhega):

| Data Ka Type | Kahan Store Karte Hain? | Fayda Kya Hota Hai? |
| :--- | :--- | :--- |
| **Login Sessions** | **Shared Store (jaise Redis)** | Ab chahe request Server 1 par jaye ya Server 2 par, dono Redis se check karke user ko pehchan lenge. |
| **Uploaded Files (Photos/Videos)** | **Shared Storage (jaise Amazon S3)** | Files kisi ek server ki hard disk mein nahi atakti; har server unhe S3 se access kar sakta hai. |

* **Sabse Bada Fayda:** System mein state (data) abhi bhi hai, par wo App Servers ke bahar (Redis aur S3 mein) safe hai. Is wajah se aap jab chahein naya server add kar sakte hain aur koi purana server crash bhi ho jaye toh kisi user ka data ya session kharab nahi hota.

#### Summary (Ek Line Mein)
**Horizontal Scaling** mein hum Load Balancer ke peeche kayee **Stateless App Servers** lagate hain aur sessions/files ko bahar (Redis/S3 mein) rakhte hain, taaki koi bhi server kisi bhi user ko handle kar sake aur ek server fail hone par bhi app na ruke.

### Vertical vs Horizontal Scaling
Ab humare paas dono tareeke (Vertical aur Horizontal Scaling) hain, isliye dono ko aamne-saamne rakh kar compare karna aasan hai:

#### 1. Vertical Scaling vs Horizontal Scaling (Side-by-Side Comparison)

| Factor | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| :--- | :--- | :--- |
| **How it works (Kaise kaam karta hai)** | Ek hi machine ko zyada powerful banaya jaata hai (CPU, RAM badha kar). | Load balancer ke peeche aur zyada machines add ki jaati hain. |
| **Code changes** | Aam taur par kisi code change ki zaroorat nahi padti. | App servers ko **stateless** banana padta hai (data/sessions bahar rakhne padte hain). |
| **Limit (Aakhiri Seema)** | Market mein available sabse badi machine tak hi badh sakte hain. | Jab tak shared components (jaise database) saath dein, tab tak naye servers add kar sakte hain. |
| **When a server fails (Server kharab hone par)** | Koi backup nahi hota; poori app band ho jaati hai. | Load balancer turant kharab server ko chhod kar baaki servers par traffic bhej deta hai. |
| **Cost curve (Kharcha)** | High-end machines par kharcha bahut tezi se (steeply) badhta hai. | Har naye server ke hisab se barabar (linear) kharcha badhta hai. |
| **Operational complexity** | **Low** — Sirf ek machine manage karni hoti hai. | **Higher** — Zyada machines, network calls, aur shared data manage karna padta hai. |

---

#### 2. Dono Ko Milakar Use Karna (Hybrid Approach)
Asli duniya ki applications mein hum aksar dono tareekon ko ek saath istemal karte hain:
* **Application Layer (Horizontal Scaling):** Users ki requests handle karne ke liye hum Load Balancer ke peeche **multiple App Servers** (Server 1, Server 2, Server 3) chalate hain.
* **Database Layer (Vertical Scaling):** Jabki database abhi bhi **ek badi aur powerful machine** par chal sakta hai.

#### Summary (Ek Line Mein)
**Vertical scaling** simple hai aur **Horizontal scaling** zyada growth aur reliability deta hai; dono ko combine karne ke baad agla bada challenge yeh hota hai ki jab saare App Servers ek hi bade Database ko hazaron queries bhejenge, toh **us Database ko crash ya slow hone se kaise bachaya jaye**.

### Caching
Jab multiple App Servers ek hi database se baar-baar ek hi popular user profile ya post maangte hain, toh database par bekaar ka load padta hai. Is kaam ko repeat hone se rokne ke liye hum **Cache** (fast memory, jaise Redis) ka istemal karte hain.

#### 1. Cache-Aside Pattern Kaise Kaam Karta Hai?
Is tareeke mein application database ke paas jaane se pehle cache ko check karti hai:

1. **Check Cache:** App server pehle cache mein dekhta hai ki profile wahan hai ya nahi.
2. **Cache Hit (Mil gaya):** Agar data cache mein mil gaya, toh wahi se turant user ko wapas bhej diya jaata hai (Database ko disturb nahi kiya jaata).
3. **Cache Miss (Nahi mila):** Agar data cache mein nahi hai, toh app server database se data padhta hai.
4. **Store in Cache:** Database se mile result ko app server cache mein save kar deta hai, taaki agli baar jab koi wahi profile maange toh seedha cache se mil jaye.

* **Fayda:** Cache RAM (memory) mein hota hai, jisse data padhna database ki disk se query chalane ke muqable bahut tez hota hai aur database ka bojh kam ho jaata hai.

---

#### 2. Jab Profile Update Ho Toh Kya Karein? (Cache Invalidation)
Agar kisi user ne apni profile photo ya naam badal liya, toh purane cached data ko hatana ya update karna zaroori hai, warna logon ko purani profile hi dikhti rahegi. Iske **3 common tareeke** hain:

| Tareeka | Kaise Kaam Karta Hai? | Fayda / Nuksan |
| :--- | :--- | :--- |
| **1. Delete on Update (Invalidate)** | Jaise hi database mein profile update ho, cache se uski purani entry delete kar dein. Agli baar koi padhega toh naya data database se aakar cache mein bhar jayega. | Sabse aasan aur safe tareeka; purana data dikhne ka khatra kam rehta hai. |
| **2. Write to Both (Database + Cache)** | Naya data database aur cache dono mein ek saath likhein. | Cache hamesha fresh ("warm") rehta hai, par app ko do jagah sync rakhne ki mehnat karni padti hai. |
| **3. Time to Live (TTL)** | Har cached entry par ek expiry timer (jaise 5 minute) laga dein. Time khatam hote hi data apne aap delete ho jayega. | Implement karna aasan hai, par timer khatam hone tak users ko thodi der purana data dikh sakta hai. |

---

#### 3. Scaling the Cache (Jab Cache Bhi Chhota Pad Jaye)
Jaise-jaise data badhta hai, ek akela cache server RAM ya processing ke mamle mein full ho sakta hai. Tab hum cache ko bhi **multiple nodes (servers)** mein baant dete hain:
* **Key-Based Routing (Hashing):** Har data ke key (jaise `user_id`) par ek formula (`hash(key) mod 3`) lagaya jaata hai, jo decide karta hai ki yeh data kis cache node par jayega:
  * Result `0` aaya $\rightarrow$ **Cache Node 1**
  * Result `1` aaya $\rightarrow$ **Cache Node 2**
  * Result `2` aaya $\rightarrow$ **Cache Node 3**
* **Fayda:** Isse total memory capacity badh jaati hai aur alag-alag cache nodes ek hi waqt par alag-alag requests handle kar paate hain.

#### Summary (Ek Line Mein)
**Cache-aside pattern** baar-baar maange jaane wale data ko fast memory mein rakh kar database ka bojh kam karta hai, aur jab ek cache server bharne lage toh **hashing** ke zariye data ko kayee cache nodes mein baant diya jaata hai.

### Read Replicas
Cache sirf unhi cheezon mein madad karta hai jo baar-baar maangi jaati hain (jaise popular profiles). Lekin jab koi user ek **bilkul nayi feed** load karta hai, kisi **kam dekhe jaane wale user ki profile** kholta hai, ya **recent posts search** karta hai — toh yeh data cache mein nahi hota aur request seedha database par jaati hai.

Jab aisi uncached read queries database par bahut zyada ho jaati hain, toh hum **Read Replicas** ka istemal karte hain:

#### 1. Read Replicas Kaise Kaam Karte Hain?
* **Primary Database (Main):** Yeh mukhya database hota hai. Saare **Writes** (jaise naya post dalna, profile edit karna, ya account banana) sirf **Primary** database par hi jaate hain.
* **Read Replicas (Copies):** Yeh alag database servers hote hain jo Primary database ki exact copy rakhte hain. Jaise hi Primary mein koi badlav (write) hota hai, wo **Replication** ke zariye un changes ko **Replica 1** aur **Replica 2** par bhej deta hai.
* **Reads Baantna:** Ab humare App Servers saare **Reads** (profile dekhna, posts padhna) ko Replica 1 aur Replica 2 mein baant dete hain, jisse Primary database par sirf likhne (writes) ka kaam bachta hai.

---

#### 2. Read Replicas Ki Limits Aur Challenges

| Khaasiyat / Challenge | Kya Hota Hai? | Iska Solution Kya Hai? |
| :--- | :--- | :--- |
| **Write Capacity Nahi Badhti** | Har naya write abhi bhi akele **Primary** database par hi jaata hai, isliye replicas lagane se sirf **Read capacity** badhti hai, write limit wahi rehti hai. | Writes ko handle karne ke liye aage sharding ya partitioning jaise tareeke apnane padte hain. |
| **Replication Lag (Chhoti si Deri)** | Primary par data likhne aur Replica par uske copy hone ke beech kuch milliseconds ya seconds ka gap (delay) hota hai. | Aam reads (jaise doosron ki feed dekhna) is chhoti si deri ko aaram se jhel lete hain. |
| **Stale Read Problem** | Agar kisi user ne abhi-abhi apni profile edit ki aur turant page refresh kiya, toh ho sakta hai Replica par naya data abhi tak na pahuncha ho aur use purani profile dikhe. | Jin khaas kaamon mein bilkul **latest data** dikhana zaroori ho (jaise user ka khud ka edit kiya hua profile), unke liye app seedha **Primary** database se data read karti hai. |

#### Summary (Ek Line Mein)
**Read Replicas** Primary database ki copies banakar read traffic ka bojh baant lete hain, jisse app ki read speed badh jaati hai — bas thode se **replication delay** ka dhyan rakhna padta hai taaki user ko apna hi naya update kiya hua data gayab na dikhe.

### Sharding
Aage chalkar, jab aapki app par **writes** (naya post dalna, likes, comments) ya **total data size** itna badh jaata hai ki ek akela **Primary Database** use nahi sambhal paata, tab **Read Replicas** bhi kaam nahi aate. Kyunki har replica poora data store karta hai aur har naya write abhi bhi akele Primary database par hi girta hai.

Is problem ko solve karne ke liye hum **Sharding** ka istemal karte hain — jiska matlab hai data ko chhote hisson mein baant kar alag-alag databases mein rakhna.

#### 1. Sharding Kaise Kaam Karta Hai?
Ismein hum ek bade database ke bajaye kayee alag-alag databases (**Shards**) banate hain, aur har shard sirf apne hisse ka data rakhta hai:

* **Shard Key (Pehchan):** Hum ek rule banate hain (jaise **User ID**) jisse app server ko pata chale ki kis user ka data kis database mein rakhna hai ya dhoondhna hai.
* **Example (User ID ke hisab se):**
  * **Shard 1:** User ID `1` se `1 Million` tak ke profiles aur posts.
  * **Shard 2:** User ID `1 Million` se `2 Million` tak ka data.
  * **Shard 3:** User ID `2 Million` aur usse upar ka data.
* **Fayda:** Ab alag-alag shards ek hi waqt par alag-alag users ke **writes** process kar sakte hain. Isse storage aur write traffic dono kayee machines mein bant jaate hain.

---

#### 2. Sharding Ke Fayde Aur Nayi Challenges

| Kaam (Query Type) | Kaise Chalta Hai? | Asar (Impact) |
| :--- | :--- | :--- |
| **Single-User Query** (jaise kisi ek user ki profile kholna) | App server User ID dekh kar seedha us ek shard par jaata hai jahan wo user hai. | **Bahut Tez (Fast):** Baaki shards ko disturb nahi karna padta. |
| **Multi-User Query** (jaise poore platform par koi hashtag ya post search karna) | Kyunki posts sabhi shards mein bikhre hue hain, app ko har ek shard par query chalani padti hai aur phir sabke results ko jodna (merge karna) padta hai. | **Mushkil aur Slow:** Application par extra mehnat aur complexity badh jaati hai. |

* **Sahi Shard Key Chunna Zaroori Hai:** Agar hum aisi **Shard Key** chunte hain jisse zyada tar rozmarra ki queries ek hi shard ke andar poori ho jayein, toh system bahut smoothly chalta hai.

#### Summary (Ek Line Mein)
**Sharding** poore database ko chhote hisson (**shards**) mein baant kar storage aur write traffic ko alag-alag machines par faila deta hai — bas ek achhi **shard key** chunni padti hai taaki queries ko baar-baar saare shards ke chakkar na lagane padein.

### Queues and Background Work
Har kaam aisa nahi hota jise user ko jawab dene se pehle poora karna zaroori ho. Kuch bhari ya lambe kaam **background** mein bhi kiye ja sakte hain, taaki user ko intezar na karna pade.

#### 1. Example: Post Publish Karna Aur Notifications Bhejna
Socho ek celebrity ya popular user ne apni social media app par ek **naya post** dala, aur unke **10 lakh followers** hain:
* **Purana (Slow) Tareeka:** Agar app server post save karne ke baad pehle sabhi 10 lakh followers ko notification bhejne lage aur phir user ko "Post Published" dikhaye, toh user ki screen bahut der tak ghoomti rahegi (slow response ya timeout).
* **Naya (Fast) Tareeka — Message Queue:** Hum bhari kaam ko alag kar dete hain:
  1. **Save Post:** App server naye post ko Database mein save karta hai.
  2. **Enqueue Notification Job:** App server notifications bhejne ka ek chhota sa task (job) ek **Queue** (line) mein daal deta hai.
  3. **Respond Immediately:** App server turant user ko "Post Published!" ka jawab bhej deta hai — bina notifications bhejne ka intezar kiye.

---

#### 2. Background Workers Kaise Kaam Karte Hain?
* **Queue (Task List):** Yeh ek waiting line ki tarah hoti hai jahan pending kaam jama rehte hain.
* **Workers (Worker 1, Worker 2...):** Yeh alag se chalne wale background programs hote hain jo Queue se ek-ek karke jobs uthate hain aur aaram se sabhi followers ko notifications bhejte rehte hain.

| Situation | Kya Hota Hai? |
| :--- | :--- |
| **Short Traffic Spike (Achanak bheed badhna)** | Jobs thodi der ke liye Queue mein safe intezar karti hain, aur workers dheere-dheere sabko process kar lete hain — user ki app slow nahi hoti. |
| **Backlog Badhna (Line lambi hona)** | Agar Queue mein kaam bahut zyada jama hone lage, toh hum **aur zyada Workers** add kar sakte hain taaki kaam jaldi khatam ho. |

---

#### 3. Asli Fayda Kya Hua?
* **Total kaam kam nahi hua hai:** Notifications abhi bhi sabhi 10 lakh logon ko hi ja rahi hain.
* **User Experience Fast Ho Gaya:** Humne us bhari kaam ko user ki request se **alag (decouple)** kar diya hai, isliye ab user ka response time is baat par depend nahi karta ki notifications bhejne mein kitna waqt lag raha hai.

#### Summary (Ek Line Mein)
**Queue aur Background Workers** ka istemal karke hum lambe kaamon (jaise notifications bhejna ya video process karna) ko user ki request se alag kar dete hain, jisse user ko turant jawab mil jaata hai aur bhari kaam peeche aaram se poora hota rehta hai.