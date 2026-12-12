# 1. Basics

## Q1 : Computer Network Kya Hai?

- Jab 2 ya 2 se jyada Computing Devices ko Wired ya Wireless Medium ke through connect kiya jata hai.
- Taaki wo aapas mein Data aur Resources Share kar sakein.
- Isi ko Computer Network bolte hain.

**Example:**
- Father (Mobile) Home Wi-Fi se Connected hai.
- Son (Laptop) Home Wi-Fi se Connected hai.
- Mother (Tablet) Home Wi-Fi se Connected hai.
- Ab teeno devices same Network par hain aur ek hi Printer ko use kar sakte hain.

## Q2 : Why Do We Need Computer Networks?

Computer Network ki need mainly 3 reasons ke liye hoti hai:

### 1. Data Sharing
- Ek Device se dusre Device tak Data Transfer karne ke liye.
- Example:
  - Bank Mobile App (Client Side) se Data Bank Server (Server Side) tak Transfer hota hai.

### 2. Resource Sharing
- Multiple Users ek hi Resource ko Share kar sakte hain.
- Example:
  - Multiple Users ek hi Printer ko use kar sakte hain.
  - Multiple ATMs ek hi Central Bank Server se Connected ho sakte hain.

### 3. Communication
- Different Devices aur Users ke beech Communication establish karne ke liye.
- Example:
  - Email
  - Video Calls
  - APIs

## Q3 : OSI Model Kya Hai?

- OSI ka Full Form **Open Systems Interconnection** hai.
- Ye ek Theoretical / Reference Model hai.
- Jo Explain karta hai ki Network par ek Device se doosre Device tak Data Communication logically kaise hoti hai.
- Is Model mein Communication Process ko 7 Main Layers mein Divide kiya gaya hai.
- Har Layer ka Apna Dedicated Task hota hai.

## Q4 : Why Do We Need OSI Model?

- Computer Network par Data Communication ke time kaafi Different Tasks Perform hote hain.
- Jaise:
    - Data Creation
    - Data Formatting
    - Data Encryption
    - Data Segmentation
    - Data Transmission
    - Data Routing
    - Error Detection
- In Sabhi Tasks ko Understand aur Manage karna difficult ho sakta hai.
- OSI Model Communication Process ko Multiple Layers mein Divide karke ise Easy banata hai.

**OSI Model ke Benefits:**

1. **Modularity:**
    - Har Layer Sirf Apne Dedicated Task par Focus karti hai.
    - Isse Network Architecture ko Understand aur Manage karna Easy hota hai.

2. **Troubleshooting:**
    - Agar Network mein Koi Issue aata hai, toh Hum Identify kar sakte hain ki Problem Kis Layer par hai.
    - Example: Cable Issue (Layer 1), IP Configuration Issue (Layer 3).

3. **Standardization:**
    - Different Vendors aur Technologies Same Communication Standards ko Follow kar sakte hain.

4. **Learning Clarity:**
    - IP Addresses, MAC Addresses, Ports, Routing, Switching aur Protocols jaise Concepts ko Understand karna Easy hota hai.

5. **Interoperability:**
    - Different Hardware aur Software use karne wale Systems bhi Aapas mein Communicate kar sakte hain.

## Q5 : OSI Model Layers?

OSI Model mein Total 7 Layers hoti hain:

1. Layer 1 : Physical Layer
2. Layer 2 : Data Link Layer
3. Layer 3 : Network Layer
4. Layer 4 : Transport Layer
5. Layer 5 : Session Layer
6. Layer 6 : Presentation Layer
7. Layer 7 : Application Layer

### 1. Layer 1 : Physical Layer

- Physical Layer ka Main Responsibility Raw Bits (0s and 1s) ko Physical Medium ke Through Transmit karna hota hai.
- Is Layer ka Main Concern Signals, Cables, Connectors, Radio Waves, Optical Signals aur Transmission Speed hota hai.
- Ye Layer IP Address, MAC Address ya Port Number ko Understand nahi karti.
- Ye Sirf Bits ko Ek Point se Doosre Point tak Transmit karti hai.

**Example:**

- Cables:
    - Ethernet Cable
    - Coaxial Cable
    - Fiber Optic Cable

- Wireless Signals:
    - Wi-Fi
    - Bluetooth
    - Radio Waves

- Hardware Interface:
    - Network Interface Card (NIC)
    - Connectors
    - Physical Ports

- Signal Properties:
    - Voltage Levels
    - Light Pulses
    - Frequency
    - Bit Rates

**Diagram:**

```text
Device A                         Device B
   |                                |
   |  01010101                      |
   |                                |
   +-------- Physical Medium -------+
           Cable / Wireless
```

### 2. Layer 2 : Data Link Layer

- Data Link Layer ka Main Responsibility Same Local Network mein Devices ke Beech Frames Deliver karna hota hai.
- Ye Raw Bits ko Frames mein Organize karti hai. Is Process ko Framing Bolte hain.
- Ye MAC Addresses ka Use karke Local Network par Frames Deliver karti hai.
- Switch Mainly Is Layer par Operate karta hai.

**Responsibilities:**

- **Framing:**
    - Raw Bits ko Frames mein Organize karti hai.

- **MAC Addressing:**
    - Source aur Destination MAC Addresses ka Use karti hai.

- **Error Detection:**
    - FCS (Frame Check Sequence) jaise Mechanisms ke Through Frame Errors Detect karti hai.

- **Medium Access Control:**
    - Shared Medium ko Devices Kaise Access Karenge, Ye Manage karti hai.

- **Local Delivery:**
    - Same Local Network mein Devices ke Beech Frames Forward karti hai.

**Example:**

- Ethernet
- Wi-Fi
- MAC Addresses
- VLANs
- Switches

**Diagram:**

```text
Device A                         Device B
MAC: AA:AA                       MAC: BB:BB
    |                                |
    |                                |
    +---------- Switch --------------+
             Layer 2
        MAC Address Based
           Forwarding
```

### 3. Layer 3 : Network Layer

- Network Layer ka Main Responsibility Different Networks ke Beech Logical Addressing aur Routing Provide karna hota hai.
- Ye IP Addresses ka Use karke Source aur Destination Devices ko Identify karti hai.
- Routers Mainly Is Layer par Operate karte hain.
- Ye Packets ko Different Networks ke Beech Forward karne mein Help karti hai.

**Responsibilities:**

- **Logical Addressing:**
    - IP Addresses ka Use karti hai, Jaise IPv4 aur IPv6.

- **Routing:**
    - Source aur Destination Networks ke Beech Best Available Path Find karti hai.

- **Packet Forwarding:**
    - Packets ko Ek Router se Doosre Router tak Forward karti hai.

- **Fragmentation:**
    - Kuch Situations mein Packet ko Smaller Fragments mein Divide kar sakti hai, Agar Network ki MTU Limit Require kare.

- **Inter-Network Communication:**
    - Different Networks par Connected Devices ko Communicate karne mein Help karti hai.

**Example:**

- IPv4
- IPv6
- Routers
- IP Addressing
- ICMP

**Diagram:**

```text
Network A                         Network B
   |                                  |
Device A                           Device B
   |                                  |
   +-------- Router -----------------+
              Layer 3
          IP Address Based
              Routing
```

### 4. Layer 4 : Transport Layer

- Transport Layer ka Main Responsibility Process-to-Process Communication Provide karna hota hai.
- Ye Port Numbers ka Use karke Data ko Correct Application Process tak Deliver karne mein Help karti hai.
- Is Layer ke 2 Main Transport Protocols hain:

**Protocols:**

1. **TCP (Transmission Control Protocol):**
    - Reliable Communication.
    - Connection-Oriented.
    - Acknowledgement Use karta hai.
    - Lost Data ko Retransmit kar sakta hai.
    - Data Ordering Maintain karta hai.

2. **UDP (User Datagram Protocol):**
    - Connectionless Communication.
    - TCP ke Comparison mein Less Overhead.
    - Delivery Guarantee Nahi deta.
    - Automatic Retransmission Nahi karta.
    - Data Ordering Guarantee Nahi deta.

**Responsibilities:**

- **Segmentation:**
    - Data ko Smaller Units mein Divide karta hai.
    - TCP mein In Units ko Segments aur UDP mein Datagrams Bolte hain.

- **Port Addressing:**
    - Port Numbers ka Use karke Correct Application Process Identify karta hai.

- **Reliability:**
    - TCP Lost Data ko Retransmit kar sakta hai.

- **Flow Control:**
    - Sender ko Receiver ki Capacity ke According Data Send karne mein Help karta hai.

- **Connection Management:**
    - TCP Connection Establish aur Terminate karta hai.

**Example:**

- TCP
- UDP
- Port Numbers (80, 443, 3306)

**Diagram:**

```text
        Device A
            |
      Transport Layer
            |
       Port Number
            |
       TCP / UDP
            |
       Device B
            |
      Correct Application
```

### 5. Layer 5 : Session Layer

- Session Layer ka Main Responsibility Two Systems ke Beech Communication Session Manage karna hota hai.
- Ye Communication Session ko Start, Maintain aur End karne mein Help karti hai.
- Modern Internet Systems mein Ye Responsibilities Often Applications aur Protocols ke Through Handle Hoti Hain, Na Ki Ek Separate Session Layer ke Through.

**Responsibilities:**

- **Session Establishment:**
    - Two Systems ke Beech Communication Session Start karti hai.

- **Session Management:**
    - Ongoing Communication Session ko Maintain karti hai.

- **Session Termination:**
    - Communication Session ko Properly End karti hai.

- **Synchronization:**
    - Communication ke During Checkpoints Manage karne mein Help karti hai, Jisse Required Hone par Communication Resume Karna Easy Hota Hai.

**Example:**

- RPC (Remote Procedure Call)
- NetBIOS Session Service

**Diagram:**

```text
Device A                    Device B
   |                            |
   |------ Start Session ------>|
   |                            |
   |<---- Communication ------->|
   |                            |
   |------ End Session -------->|
```

### 6. Layer 6 : Presentation Layer

- Presentation Layer Ensure karti hai ki Data Receiver ke Liye Understandable Format mein Ho.
- Ye Data Formatting, Encryption, Decryption, Compression aur Encoding Jaise Tasks Handle karti hai.

**Responsibilities:**

- **Data Formatting:**
    - Data ko Required Format mein Convert karti hai.

- **Encryption and Decryption:**
    - Data ki Confidentiality Maintain karne mein Help karti hai.

- **Compression:**
    - Transmission se Pehle Data ka Size Reduce karti hai.

- **Encoding:**
    - Data ko Different Formats mein Represent karti hai, Jaise Text, Images aur Media.

**Example:**

- JPEG
- PNG
- UTF-8
- ASCII
- Encryption / Decryption
- Data Compression

**Diagram:**

```text
Sender                         Receiver
   |                               |
   |       Original Data           |
   |                               |
   |       Encoding / Encryption   |
   |                               |
   |-------- Network ------------>|
                                   |
                         Decoding / Decryption
                                   |
                              Original Data
```

### 7. Layer 7 : Application Layer

- Application Layer OSI Model ki Topmost Layer hai.
- Ye Applications ko Network Services Provide karti hai.
- Is Layer ke Through Applications Network par Data Send aur Receive kar sakti hain.
- Ye Directly User ke Network Applications ke Close Hoti Hai.

**Examples:**

- **HTTP / HTTPS:**
    - Web Browsing aur Web APIs ke Liye.

- **DNS:**
    - Domain Name ko IP Address mein Resolve karne ke Liye.

- **FTP:**
    - File Transfer ke Liye.

- **SMTP:**
    - Email Send karne ke Liye.

- **IMAP / POP3:**
    - Email Retrieve karne ke Liye.

- **DHCP:**
    - Devices ko Automatically IP Configuration Provide karne ke Liye.

**Example:**

- Jab Hum Browser mein Koi Website Open Karte Hain:
    - Browser DNS ka Use karke Domain Name ka IP Address Find karta hai.
    - Uske Baad HTTP / HTTPS ke Through Web Server se Communication karta hai.

**Diagram:**

```text
          User
            |
         Browser
            |
     Application Layer
            |
      HTTP / HTTPS
            |
        Web Server
```


## Q6 : How Does Data Travel in the OSI Model?

- OSI Model Explain karta hai ki Network Communication 7 Layers ke Through Kaise Hoti Hai.
- **Sender Side:** Data Layer 7 se Layer 1 ki Taraf Move karta hai (Top to Bottom).
- **Receiver Side:** Data Layer 1 se Layer 7 ki Taraf Move karta hai (Bottom to Top).
- Sender Side par Data Encapsulation aur Receiver Side par Decapsulation hota hai.

### Receiver Side (Step-by-Step)

**Step 1 : Physical Layer**
- Physical Layer Signals (Electrical, Light, Radio Waves) Receive karti hai.
- Signals ko Bits (0s and 1s) mein Convert karti hai.
- Bits ko Data Link Layer tak Forward karti hai.

**Step 2 : Data Link Layer**
- Bits ko Frames mein Organize karti hai.
- MAC Address Check karti hai ki Frame kis Device ke liye hai.
- FCS ke Through Transmission Errors Detect karti hai.
- Valid Frame ka Header aur Trailer Remove karke Packet Network Layer ko Forward karti hai.

**Step 3 : Network Layer**
- IP Address Check karti hai ki Packet kis Destination ke liye hai.
- IP Header Remove karke Payload Transport Layer ko Forward karti hai.
- Routers Mainly Isi Layer par Operate karte hain.

**Step 4 : Transport Layer**
- Port Number Check karti hai ki Data kis Application Process ko Deliver karna hai.
- TCP Reliability, Ordering, Acknowledgement aur Retransmission Handle karta hai.
- UDP Simple Connectionless Communication Provide karta hai.
- Data ko Session Layer tak Forward karti hai.

**Step 5 : Session Layer**
- Communication Session ko Manage karti hai.
- Session Establish, Maintain aur Terminate karne mein Help karti hai.
- Session-related information ko Process karke Data aage Forward karti hai.

**Step 6 : Presentation Layer**
- Data Formatting aur Encoding Handle karti hai.
- Encryption / Decryption aur Compression / Decompression Handle kar sakti hai.
- Data ko Application ke Understandable Format mein Convert karti hai.

**Step 7 : Application Layer**
- Received Data ko Application ke liye Available karati hai.
- Example:
    - Browser → HTML Page
    - Email Client → Email Message
    - API Client → JSON Response

### Example : Opening an HTTPS Website

Receiver Side par Data ka Flow:

1. **Physical Layer:** Signals ko Bits mein Convert karti hai.
2. **Data Link Layer:** Frame aur MAC Address Check karti hai.
3. **Network Layer:** Packet aur IP Address Check karti hai.
4. **Transport Layer:** TCP Segment aur Port Number Process karti hai.
5. **Session Layer:** Communication Session Manage karti hai.
6. **Presentation Layer:** Data Formatting aur Decryption Handle karti hai.
7. **Application Layer:** HTTP Data Browser tak Deliver hota hai.


## Q7 : Encapsulation Kya Hai?

- Encapsulation Sender Side ka Process hai.
- Ismein Har Layer Apna Protocol-related Header (aur Data Link Layer Trailer) Add karti hai.
- Har Layer ke Liye Previous Layer ka Data Payload ban jata hai.

**Encapsulation Process (TCP/IP Model):**

| Layer | Header + Data | Data Unit |
|---|---|---|
| Application | HTTP Header + Actual Data | Data |
| Transport | TCP Header + Application Data | Segment |
| Network | IP Header + TCP Segment | Packet |
| Data Link | Ethernet Header + IP Packet + Trailer | Frame |
| Physical | Frame converted into Bits / Signals | Bits |

**Example:**

```text
Application : [ HTTP Header + Data ]

Transport   : [ TCP Header + HTTP Header + Data ]

Network     : [ IP Header + TCP Header + HTTP Header + Data ]

Data Link   : [ Ethernet Header + IP Header + TCP Header + Data + Trailer ]

Physical    : [ 0101010101010101 ]
```

## Q8 : Decapsulation Kya Hai?

- Decapsulation Receiver Side ka Reverse Process hai.
- Ismein Har Layer Apna Relevant Header / Trailer Process aur Remove karti hai.
- Remaining Payload ko Upper Layer tak Forward karti hai.

**Decapsulation Process (TCP/IP Model):**

| Layer | Received Data | Action |
|---|---|---|
| Physical | Bits | Bits ko Receive karta hai |
| Data Link | Frame | Ethernet Header aur Trailer Process / Remove karta hai |
| Network | Packet | IP Header Process / Remove karta hai |
| Transport | Segment | TCP Header Process / Remove karta hai |
| Application | Data | Actual Application Data Receive karta hai |

**Example:**

```text
Physical    : [ 0101010101010101 ]

Data Link   : [ Ethernet Header + IP Header + TCP Header + Data + Trailer ]
                         ↓ Remove Ethernet Header / Trailer

Network     : [ IP Header + TCP Header + Data ]
                         ↓ Remove IP Header

Transport   : [ TCP Header + Data ]
                         ↓ Process TCP Header

Application : [ Actual Application Data ]
```

**Note:** Session aur Presentation Layers OSI Model mein Separately Explain Hoti Hain, Lekin Practical TCP/IP Stack mein Inke Functions Often Application Layer Handle Karti Hai.

## Q9 : What Are Packets?

- Packet Network Layer (Layer 3) ka Data Unit hai.
- Network Layer IP Header ko Transport Layer ke Data ke Saath Add Karti Hai.
- Routers Packets ko Different Networks ke Beech Forward Karte Hain.

**Data Format:**

```text
[ IP Header + Payload ]
```

**Example:** IPv4 Packet, IPv6 Packet.

## Q10 : What Are Frames?

- Frame Data Link Layer (Layer 2) ka Data Unit hai.
- Data Link Layer Network Layer ke Packet ko Frame mein Encapsulate karti Hai.
- Frame mein Header, Payload aur Usually Trailer Hota Hai.

**Data Format:**

```text
[ Data Link Header + Payload + Trailer ]
```

**Example:** Ethernet Frame, Wi-Fi Frame.

## Q11 : What Are Datagrams?

- Datagram Ek Independent Data Unit Hai.
- Networking mein Ye Term Mainly UDP aur IP ke Context Mein Use Hoti Hai.
- UDP Datagram Transport Layer (Layer 4) ka Data Unit Hai.
- UDP Connection Establish Kiye Bina Data Send Kar Sakta Hai.

**UDP Data Format:**

```text
[ UDP Header + Application Data ]
```

**Example:** DNS Queries, UDP-based Communication.

**Note:** IP Datagram Network Layer (Layer 3) ke Packet ko Bhi Kaha Jata Hai.

## Q12 : What Are Segments?

- Segment Transport Layer (Layer 4) ka Data Unit Hai.
- Jab TCP Application Data Receive Karta Hai, Toh Uske Saath TCP Header Add Karta Hai.
- Is Process se TCP Segment Banta Hai.
- TCP Segments Reliable Data Transmission mein Help Karte Hain.

**Data Format:**

```text
[ TCP Header + Application Data ]
```

**Example:** TCP-based HTTP/HTTPS Communication.

## Q13 : What Is MAC Address?

- MAC (Media Access Control) Address Data Link Layer (Layer 2) par Network Interface ko Identify karne ke liye Use Hota Hai.
- Ethernet MAC Address Commonly 48-bit ka Hota Hai.
- Ye Usually Network Interface ke Saath Associated Hota Hai.

**Example:**

```text
00:1A:2B:3C:4D:5E
```

## Q14 : What Is IP Address?

- IP (Internet Protocol) Address Ek Logical Address Hai.
- Ye Network Layer (Layer 3) par Use Hota Hai.
- Ye Source aur Destination ko Identify karne aur Different Networks ke Beech Routing mein Help Karta Hai.

**Types:**

1. IPv4 : 32-bit Address.
2. IPv6 : 128-bit Address.

**Example:**

```text
IPv4 : 192.168.1.10

IPv6 : 2001:db8::1
```

## Q15 : Difference Between MAC Address and IP Address?

| Feature | MAC Address | IP Address |
|---|---|---|
| Layer | Data Link (Layer 2) | Network (Layer 3) |
| Purpose | Local Network Interface Identify karna | Logical Addressing aur Routing |
| Type | Usually Hardware / Interface-associated | Logical Address |
| Format | Commonly 48-bit | IPv4: 32-bit, IPv6: 128-bit |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |
| Used By | Switches | Routers |
| Scope | Local Network Link | Different Networks ke Across |

**Easy Example:**

- MAC Address = Kisi Person ki Local Identity.
- IP Address = Us Person ka Current Location / Address.

**Remember:**
- MAC Address batata hai ki Local Network par Kaunsa Interface hai.
- IP Address batata hai ki Network par Source aur Destination Kahan Hain.

## Q16 : Hub, Switch aur Router Mein Kya Difference Hai?

### 1. Hub

- Hub Physical Layer (Layer 1) par Work karta Hai.
- Ye Data Receive karke Bina Destination Check Kiye Baaki Sabhi Ports par Forward Kar Deta Hai.
- Isse Unnecessary Network Traffic Generate Hota Hai.

**Real World Example:**

- Ek Room mein 4 Log Hain.
- Agar Ek Person Kisi Ek Person ko Message Bhejta Hai, Toh Hub Wahi Message Sabhi 4 Logon Tak Pahuncha Deta Hai.

### 2. Switch

- Switch Mainly Data Link Layer (Layer 2) par Work Karta Hai.
- Ye MAC Address ka Use karke Correct Destination Device tak Data Forward Karta Hai.
- Iske Liye MAC Address Table Maintain Karta Hai.

**Real World Example:**

- Ek Office mein 4 Computers Connected Hain.
- Computer A ko Computer C ko Data Bhejna Hai.
- Switch MAC Address Check karke Data Sirf Computer C ke Port par Forward Karta Hai.

### 3. Router

- Router Network Layer (Layer 3) par Mainly Work Karta Hai.
- Ye IP Address ka Use karke Different Networks ke Beech Data Forward Karta Hai.
- Ye Routing Table ki Help se Next Path Decide Karta Hai.

**Real World Example:**

- Tumhara Laptop Home Wi-Fi se Connected Hai.
- Tum Google.com Open Karte Ho.
- Router Tumhare Home Network se Data ko Internet ki Taraf Forward Karta Hai.
- Isi Tarah Internet se Aane Wala Response Tumhare Network tak Pahunchta Hai.

### Quick Comparison

| Feature | Hub | Switch | Router |
|---|---|---|---|
| Layer | Layer 1 | Layer 2 | Layer 3 |
| Works With | Signals / Bits | MAC Address | IP Address |
| Purpose | Data Sabhi Ports par Send | Correct Device tak Data Send | Different Networks Connect |
| Forwarding | All Other Ports | Selected Port (when destination known) | Next Network / Hop |
| Example | Basic Network Hub | Office LAN | Home Wi-Fi Router |

**Easy Way to Remember:**

- Hub = Sabko Message Bhejta Hai.
- Switch = Correct Device ko Message Bhejta Hai.
- Router = Correct Network tak Message Pahunchata Hai.



# 2. TCP / IP Model
## Q1 : What Is TCP/IP Model ?
-- TCP/IP is Pratical Model used on the intenet for Transfering data from One Device to Other.
-- Ya bi Organizes krta ha communcation ko Layers pe with Clearly defined responsibilities ka saat.
-- With in this Model
	- TCP : Transmission Control Protocol prvides reliable end to end communcation.
	- IP : Internet Protocol Handles addressing and routing across networks.
	- together forming the foundation of modern Internet communication.

## Q2 : why Protocol Needed ?
- Computer Network par Data Communication ke time kaafi Different Tasks Perform hote hain.
- Jaise:
    - Data Creation
    - Data Formatting
    - Data Encryption
    - Data Segmentation
    - Data Transmission
    - Data Routing
    - Error Detection
- In Sabhi Tasks ko Understand aur Manage karna difficult ho sakta hai.
- OSI Model Communication Process ko Multiple Layers mein Divide karke ise Easy banata hai.

**OSI Model ke Benefits:**

1. **Modularity:**
    - Har Layer Sirf Apne Dedicated Task par Focus karti hai.
    - Isse Network Architecture ko Understand aur Manage karna Easy hota hai.

2. **Troubleshooting:**
    - Agar Network mein Koi Issue aata hai, toh Hum Identify kar sakte hain ki Problem Kis Layer par hai.
    - Example: Cable Issue (Layer 1), IP Configuration Issue (Layer 3).

3. **Standardization:**
    - Different Vendors aur Technologies Same Communication Standards ko Follow kar sakte hain.

4. **Learning Clarity:**
    - IP Addresses, MAC Addresses, Ports, Routing, Switching aur Protocols jaise Concepts ko Understand karna Easy hota hai.

5. **Interoperability:**
    - Different Hardware aur Software use karne wale Systems bhi Aapas mein Communicate kar sakte hain.

## Q3 : How TCP and IP Working Together. ?
### Defination
-- TCP/IP Model ka kaam hai sender device se receiver device tak data successfully transfer karwana.
-- Jab hum internet par koi request send karte hain, jaise Google open karna ya kisi ko WhatsApp message bhejna, toh data TCP/IP Model ki 4 layers se pass hota hai.
-- Har layer apni responsibility perform karti hai aur data ko next layer ke paas forward kar deti hai.
-- Is process ko hum 2 parts mein samajh sakte hain:
	- Sender Side: Data Application Layer se Network Access Layer tak travel karta hai. Is process ko Encapsulation kehte hain.
	- Receiver Side: Data Network Access Layer se Application Layer tak travel karta hai. Is process ko Decapsulation kehte hain.

### Diagram 
``` text
              SENDER DEVICE
                    |
                    |
        +------------------------+
        |    4. Application      |
        |   Creates Application  |
        |       Data             |
        +------------------------+
                    |
        +------------------------+
        |     3. Transport       |
        |  Adds TCP/UDP Header   |
        +------------------------+
                    |
        +------------------------+
        |      2. Internet       |
        |    Adds IP Header      |
        +------------------------+
                    |
        +------------------------+
        |   1. Network Access    |
        | Adds Frame Header and  |
        | Trailer                |
        +------------------------+
                    |
                    |
             NETWORK / INTERNET
                    |
                    |
        +------------------------+
        |   1. Network Access    |
        | Processes Frame        |
        | Removes Header/Trailer |
        +------------------------+
                    |
        +------------------------+
        |      2. Internet       |
        |   Processes IP Header  |
        +------------------------+
                    |
        +------------------------+
        |     3. Transport       |
        | Processes TCP/UDP      |
        | Header                 |
        +------------------------+
                    |
        +------------------------+
        |    4. Application      |
        | Receives Application   |
        | Data                   |
        +------------------------+
                    |
                    |
              RECEIVER DEVICE
``` 
### Working
-- Imagine karo aap apne browser mein www.google.com open karte ho.
-- Ab dekhte hain ki request sender se receiver tak kaise travel karti hai.
-- Layer 4 : Application Layer
	- User browser mein www.google.com enter karta hai.
	- Browser Google server ko request send karne ke liye HTTP/HTTPS protocol use karta hai.
	- Application Layer application-level data prepare karti hai.
	- DNS ki help se domain name ka IP address resolve kiya ja sakta hai.
	- Example : 
		- Aap Google ko request bhejte ho:
		- GET / HTTP/1.1
		- Ye application-level request data hai.
	- OutPut : Application Data.
-- Layer 3 : Transport Layer
	- Transport Layer application data receive karti hai.
	- Ye TCP ya UDP protocol use karti hai.
	- TCP use hone par data ko segments mein divide kiya ja sakta hai.
	- TCP header add hota hai, jisme source port, destination port aur sequence number jaise information hoti hai.
	- TCP reliable delivery, ordering aur retransmission handle karta hai.
	- Example : 
		- Browser ek TCP connection establish karta hai aur Google server ke HTTPS port 443 par data send karta hai.
		- OutPut : Data Segments
-- Layer 2 : 
	- Internet Layer Transport Layer se TCP Segment receive karti hai.
	- Iske upar IP Header add karti hai.
	- IP Header mein source IP aur destination IP address hota hai.
	- Routers destination IP ke according packet ko correct network ki taraf forward karte hain.
	- Example : Aapke device ka IP address source address hoga aur Google server ka IP address destination address hoga.
	- Output : IP Packet
-- Layer 1 : Network Access Layer
	- Network Access Layer Internet Layer se IP Packet receive karti hai.
	- Iske around Frame Header aur Trailer add karti hai.
	- Ethernet ya Wi-Fi jaise technologies ka use hota hai.
	- Frame actual network medium ke through transmit hota hai.
	- Example : 
		- Aapka laptop Wi-Fi router ke through frame transmit karta hai.
		- Router aur other network devices frames ko receive aur forward karte hain.
	- Output : Network Frame
-- Reciever End  :  Jab data destination device (Google Server) tak pahunchta hai, toh reverse process start hota hai.  Is process ko Decapsulation kehte hain.



## Q4 : TCP/Ip And OSI pe Kya Farak ha ?
-- TCP/IP aur OSI dono hi network communication models hain. Dono define karte hain ki network par ek device se dusre device tak data kaise communicate hota hai.
-- Lekin dono ke beech main difference unke layers, purpose aur practical implementation ka hai.
	- OSI Model: Ek reference model hai jo network communication ko understand karne ke liye 7 layers mein divide karta hai.
	- TCP/IP Model: Ek practical networking model hai jo actual internet communication mein use hota hai aur 4 layers mein divide hota hai.
-- More Difference
	- OSI :  Open Systems Interconnection , TCP : Transmission Control Protocol / Internet Protocol
	- OSI : 7 Layers , TCP : 4 Layers
	- OSI : Reference Model , TCP : Protocol Suite / Networking Model
	- OSI : Networking concepts ko standardize aur understand karna , TCP : Real network communication

# 3. Networking And Subnetting

## 1. What is IP Address ?
- IP Address (Internet Protocol Address) ek unique logical address hota hai jo Network mein connected kisi Device ke Network Interface ko identify karta hai.
- Jaise real world mein kisi ghar tak letter pahunchane ke liye uska address chahiye hota hai, waise hi Network mein ek Device se doosre Device tak data pahunchane ke liye IP Address ki zaroorat hoti hai.
- Example: Jab tum apne Laptop se Google open karte ho, toh tumhara Laptop aur Google ka Server IP Address ki help se ek doosre ke saath communicate karte hain.
**In Short : Unique Logical Address To Identify The Network**

## 2. What is IPv4 ?
- IPv4 ka full form Internet Protocol Version 4 hai.
- Ye 32-bit addressing system use karta hai, jisme total 4 parts (Octets) hote hain aur har part ko "." se separate kiya jata hai.
- Har Octet ki value 0 se 255 ke beech hoti hai.
- Example: 192.168.1.10
- IPv4 total 2^32 (approximately 4.3 billion) addresses support karta hai.
- Problem ye hai ki aaj ke time mein internet-connected devices ki quantity bahut zyada ho gayi hai, jiski wajah se IPv4 Addresses limited padne lage hain.
- Isi problem ko solve karne ke liye IPv6 introduce kiya gaya.
**In Short : IP Version 4 -> Divided Into 4 Parts Called Octets -> Each Part Divided By "." -> Total Avilable : 2 ^ 32 -> Problem : Limited Ips for Devices**

## 3. What is IPv6 ?
- IPv6 ka full form Internet Protocol Version 6 hai.
- Ye 128-bit addressing system use karta hai.
- IPv4 ki tarah 4 parts ke bajaye, IPv6 mein 8 groups hote hain aur har group hexadecimal format mein hota hai.
- Har group ko ":" se separate kiya jata hai.
- Example: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- IPv6 total 2^128 (approximately 3.4 x 10^38) unique addresses support karta hai.
- Itne saare addresses hone ki wajah se future mein IP Address ki shortage ka problem practically solve ho jata hai.
- IPv6 mein IPsec support available hai, lekin iska matlab ye nahi ki IPv6 automatically IPv4 se faster ya more secure hota hai.
**In Short : Version 6 -> Divide into 8 Parts Called hexadecimal -> Serparated By ":" -> 2^128 Total Unlimited**

## 4. Why IPv6 is Better Then IPv4 ?
- More IP Addresses: IPv4 sirf 4.3 billion addresses support karta hai, jabki IPv6 approximately 3.4 x 10^38 addresses support karta hai.
- No NAT Required in Normal Addressing: IPv6 mein itne saare addresses available hain ki har device ko globally unique IP Address diya ja sakta hai. Isliye IPv4 ki tarah NAT par depend karne ki zaroorat nahi hoti.
- Better Routing: IPv6 ka address structure aur network design routing ko more efficient banane mein help karta hai.
- Auto Configuration: IPv6 mein SLAAC (Stateless Address Autoconfiguration) ki help se devices automatically apna IP Address configure kar sakte hain.
- Better Multicast Support: IPv6 multicast ko support karta hai aur broadcast use nahi karta.
- Security: IPv6 mein IPsec support standardized hai, lekin actual security network configuration par depend karti hai.
**In Short : V6 > V4 -> No NAT Required (Unlimited) -> Better Routing , Auto Configuration , Better Multi-Cast Support.** 

## 5. What is a Public IP Addresses ?
- Public IP Address wo IP Address hota hai jo internet par globally routable hota hai.
- Humara Internet Service Provider (ISP), jaise Jio ya Airtel, humare internet connection ko Public IP Address provide karta hai.
- Isko ek Society ke Main Address ki tarah samajh sakte hain, jiske through bahar se koi bhi delivery society tak pahunch sakti hai.
- Jab hum internet par koi request bhejte hain, toh humara Router us request ko Public IP ke through internet par forward karta hai.
- Jab response wapas aata hai, toh Router NAT (Network Address Translation) ki help se response ko correct Private IP wale device tak pahunchata hai.
- Example:
	- Society -> Public IP Address (Internet par society ka common address).
	- Society Apartments -> Private IP Addresses (Society ke andar individual apartments ke addresses).
**In Short : Globally Accessiable Ip -> Like a Socity Location**

## 6. What is Private Ip Address ?
- Private IP Address wo IP Address hota hai jo humare Local Network ke andar devices ko identify karne ke liye use hota hai.
- Jaise Laptop, Mobile, Smart TV etc. ko Router ek Private IP Address assign karta hai.
- Ye IP Address globally routable nahi hota, matlab internet par ise directly access nahi kiya ja sakta.
- Jab koi device internet par request bhejta hai, toh Router NAT ki help se Private IP ko Public IP ke through communicate karwata hai.
- Example:
	- Society -> Public IP Address (Society ka common address).
	- Society Apartments -> Private IP Addresses (Har apartment ka individual address).
- Private IPv4 Address ki common ranges:
	- 10.0.0.0 - 10.255.255.255
	- 172.16.0.0 - 172.31.255.255
	- 192.168.0.0 - 192.168.255.255
**In Short : Local Area Network Ip Address -> Like Society Blocks**

## 7. What is Static IP Address ?
- Static IP Address wo IP Address hota hai jo manually configure kiya jata hai ya DHCP Reservation ke through fixed rakha jata hai.
- Iska address normally change nahi hota, jab tak Network Administrator ya ISP ise change na kare.
- Use Case:
	- High-End Servers: Bank ya Company ke Servers ko stable IP Address ki zaroorat hoti hai, taaki doosre systems consistently unhe access kar sakein.
	- Server Hosting: Agar hum koi Website ya Application host kar rahe hain, toh Static Public IP se users consistently us Server tak pahunch sakte hain.
	- Network Devices: Printers, Routers aur doosre important Network Devices ke liye bhi Static IP use kiya ja sakta hai.
**In Short : Manually Configured or Fixed By DCHP -> Eg : Bank Server , Popular Domains** 

## 8. What is Dynamic Ip Address ?
- Dynamic IP Address wo IP Address hota hai jo automatically assign hota hai aur time ke saath change ho sakta hai.
- Is IP Address ko assign karne ka kaam DHCP (Dynamic Host Configuration Protocol) karta hai.
- Example:
	- Jab tum apne Laptop ko Wi-Fi se connect karte ho, toh Router DHCP ki help se tumhare Laptop ko ek Private IP Address assign karta hai.
	- Kuch time baad DHCP Lease expire ya renew hone par same ya different IP Address mil sakta hai.
- Use Case:
	- Humare ghar ke Wi-Fi, Mobile aur Laptop mein generally Dynamic IP use hota hai.
	- Isse Network Administrator ko har device ka IP Address manually configure nahi karna padta.
	- DHCP automatically available IP Address assign karta hai, jisse Network Management easy ho jata hai.
**InShort : Ips Assigned Automatically **

## 9. What is Subnet Mask ?
- Subnet Mask ek 32-bit number hota hai jo IPv4 Address ke Network Portion aur Host Portion ko identify karne mein help karta hai.
- Simple words mein, ye batata hai ki IP Address ka kaunsa part Network ko represent karta hai aur kaunsa part us Network ke andar specific Device ko.
- Example:
	- Landline Number: 0191-2345678
	- 0191 -> Area Code -> Network ID
	- 2345678 -> Individual Number -> Host ID
- Bilkul isi tarah Subnet Mask batata hai ki IP Address ka kaunsa portion Network ID hai aur kaunsa Host ID.

## 10. Subnet Mask Kam kasa Krta ha?
- Subnet Mask binary AND operation ki help se IP Address ka Network Portion identify karta hai.
- Subnet Mask mein 1 bits Network Portion ko represent karti hain aur 0 bits Host Portion ko represent karti hain.
- Example:
	- IP Address: 192.168.1.10
	- Subnet Mask: 255.255.255.0
	- Binary Subnet Mask: 11111111.11111111.11111111.00000000
	- Yahan first 24 bits Network Portion hain aur last 8 bits Host Portion hain.
	- Isliye Network ID: 192.168.1.0
	- Host ID: 10
	- Is Subnet Mask ko /24 bhi likha jata hai, kyunki ismein 24 bits Network ke liye use hoti hain.

## 11. Why Subnet mask is needed?
- Network Identification: Subnet Mask ki help se Computer identify karta hai ki destination IP Address same Local Network mein hai ya kisi doosre Network mein.
- Routing Decision: Agar destination device same Network mein hai, toh Computer directly us device ko data bhejne ki koshish karta hai. Agar destination doosre Network mein hai, toh data Default Gateway (Router) ke through bheja jata hai.
- Traffic Management: Ek badi Company mein 1,000 computers ko alag-alag Subnets (HR, IT, Sales) mein divide kiya ja sakta hai. Isse har Network ka Broadcast Traffic limited rehta hai.
- Security: Different Departments ko alag Subnets mein rakhkar Firewall aur Access Control Rules ki help se unke beech communication control kiya ja sakta hai.

## Q12 : What is CIDR notation? How Does it Solve Problem ?
- Old Problem
	- Pehle IPv4 Addresses ko fixed-size blocks (Class A, B, C) mein divide kiya jata tha.
	- Iski wajah se IP Addresses waste ho jaate the. Example: Agar kisi company ko 500 IP Addresses chahiye, toh Class C ke 254 addresses sufficient nahi the, aur Class B ke 65,534 addresses bahut zyada the.
	- Saath hi Subnet Mask ko baar-baar 255.255.255.0 jaise long format mein likhna padta tha.
- Is Problem Ko Solve Kiya CIDR Notation Ne.
	- CIDR ka full form Classless Inter-Domain Routing hai.
	- Ye IP Address ko fixed classes (A, B, C) mein divide karne ke bajaye flexible-size networks mein divide karne ki facility deta hai.
	- Ismein IP Address ke saath slash (/) aur ek number likha jata hai, jo batata hai ki kitne bits Network Portion ke liye reserved hain.
	- Example:
		- 192.168.47.20/24
		- 192.168.47.29/16
	- CIDR ki help se hum apni requirement ke according Network Size define kar sakte hain, jisse IP Addresses waste nahi hote.
	- Ye multiple IP Networks ko ek single route mein combine karne (Route Aggregation) mein bhi help karta hai.

## Q13 : Explain /24 And /16 CIDR notation?
- Ek IPv4 Address total 32 bits ka hota hai, jise 4 parts (Octets) mein divide kiya jata hai.
- CIDR notation mein slash ke baad likha number (e.g., /24 ya /16) ye batata hai ki left side se kitne bits Network ID ke liye reserved hain.
- Baaki bache bits (32 - CIDR) Host ID ke liye available hote hain.

- /24 (Example: 192.168.1.0/24)
	- Total 32 bits mein se pehle 24 bits Network ke liye aur baaki 8 bits Host ke liye reserved hain.
	- Subnet Mask Equivalent: 255.255.255.0 (Binary: 11111111.11111111.11111111.00000000).
	- Total IP Addresses: 2^8 = 256.
	- Total Usable IP Addresses: 2^8 - 2 = 254 devices.
	- 2 IPs normally reserved hote hain:
		- Network Address: 192.168.1.0
		- Broadcast Address: 192.168.1.255
	- Use Case: Home Wi-Fi, Small Offices.

- /16 (Example: 172.16.0.0/16)
	- Total 32 bits mein se pehle 16 bits Network ke liye aur baaki 16 bits Host ke liye reserved hain.
	- Subnet Mask Equivalent: 255.255.0.0 (Binary: 11111111.11111111.00000000.00000000).
	- Total IP Addresses: 2^16 = 65,536.
	- Total Usable IP Addresses: 2^16 - 2 = 65,534 devices.
	- 2 IPs normally reserved hote hain:
		- Network Address: 172.16.0.0
		- Broadcast Address: 172.16.255.255
	- Use Case: Large Companies, Universities aur AWS/Azure mein large Virtual Networks (VPC/VNet) define karne ke liye.

## Q14 : What is Default GateWay?
- Jab tumhara Device apne Local Network se bahar kisi doosre Network ke Device se communicate karna chahta hai, toh usko ek Exit Point ki zaroorat hoti hai.
- Isi Exit Point ko Default Gateway kehte hain.
- Normally humare Home Wi-Fi mein Router ka Private IP Address hi Default Gateway hota hai.
- Example:
	- Socho tum ek Gated Colony ke andar rehte ho, jisme 50 ghar hain.
	- Agar Colony ke andar hi kisi doosre ghar se baat karni hai, toh tum directly us ghar tak message bhej sakte ho.
	- Lekin agar kisi doosri Colony ya bahar ke area mein message bhejna hai, toh tumhe Colony ke Main Gate se bahar jaana padega.

- Gate Colony: Home Wi-Fi / LAN Network.
- Colony ke Ghar: Tumhare Local Devices (Mobile: 192.168.1.10, Laptop: 192.168.1.11, Printer: 192.168.1.12).
- Colony ka Main Gate: Default Gateway (Tumhare Wi-Fi Router ka Private IP, usually 192.168.1.1).

## Q15 : Default Gate Way Kam Kasa Krta ha.
1. Jab tumhara Laptop (192.168.1.11) apne hi Network ke Printer (192.168.1.12) ko Print Command bhejta hai, toh Subnet Mask ki help se Laptop check karta hai ki dono same Network mein hain. Agar same Network mein hain, toh Laptop directly Local Network ke through Printer ko Data bhejta hai. Is case mein Default Gateway ki zaroorat nahi padti.

2. Jab tum Browser mein YouTube.com open karte ho, toh pehle DNS YouTube ka IP Address resolve karta hai (e.g., 142.250.190.46). Ab Laptop Subnet Mask ki help se check karta hai ki destination IP uske Local Network mein hai ya nahi. Kyunki YouTube ka Server kisi doosre Network mein hai, isliye Laptop Data ko Default Gateway (192.168.1.1 - Router) ke paas bhej deta hai.

3. Router apni Routing Table ki help se decide karta hai ki Data ko next kahan forward karna hai. Agar hum Private IPv4 Address use kar rahe hain, toh Router NAT (Network Address Translation) ki help se Source Private IP ko Public IP mein translate karta hai aur Data ISP ke through YouTube Server tak pahunchta hai.

4. Jab YouTube Server ka Response wapas aata hai, toh Router NAT Mapping ki help se Response ko correct Local Device tak pahunchata hai.

## Q16 : What is DHCP ?
- Jab bhi LAN mein koi New Device connect hota hai, toh usko Network Communication ke liye kuch important Network Settings ki zaroorat hoti hai:
	- IP Address
	- Subnet Mask
	- Default Gateway
	- DNS Server
- Agar hum ye saari Settings manually configure karein, toh ye Time Consuming aur Error Prone ho sakta hai.
- Example: Agar do Devices ko same IP Address manually assign kar diya, toh IP Address Conflict ho sakta hai.
- Isi Problem ko Solve Karta Hai DHCP.
	- DHCP ka full form Dynamic Host Configuration Protocol hai.
	- Ye ek Network Protocol hai jo Devices ko automatically IP Address aur doosri Network Settings assign karta hai.
	- DHCP Server ke paas ek IP Address Pool hota hai, jisme se wo available IP Address select karke New Device ko assign karta hai.
	- DHCP IP Address ke saath Subnet Mask, Default Gateway, DNS Server aur Lease Time bhi provide karta hai.
	- Isse Network Administrator ko har Device ki Settings manually configure nahi karni padti.

## Q17 : What is DHCP DORA Process ?
- DHCP ek DORA Process follow karta hai, jiske through New Device ko IP Address aur Network Settings assign ki jaati hain.
- DORA ke 4 Steps hote hain:

- D : Discovery (Broadcast)
	- Jab New Device Network se connect hota hai, toh uske paas abhi koi IP Address nahi hota.
	- Isliye wo poore Local Network mein ek Broadcast Message (255.255.255.255) bhejta hai aur DHCP Server ko search karta hai.
	- Message ka meaning hota hai: "Kya is Network mein koi DHCP Server available hai? Mujhe IP Address chahiye."
	- Example: Tum hall mein ghuste hi zor se puchte ho: "Koi Manager hai yahan? Mujhe ek khali table chahiye!"

- O : Offer (Unicast / Broadcast)
	- DHCP Server Discovery Message receive karta hai aur apne IP Pool mein se ek available IP Address select karke Client ko offer bhejta hai.
	- Is Offer mein IP Address, Subnet Mask, Default Gateway, DNS Server aur Lease Time ki information hoti hai.
	- Ye Offer Unicast ya Broadcast dono tarike se bheja ja sakta hai, depending on Client aur Network Configuration.
	- Example: Manager tumhari awaaz sunta hai aur kehta hai: "Haan bhai, main hoon Manager! Table No. 5 khali hai, 2 ghante ke liye le lo."

- R : Request (Broadcast)
	- Client available Offer mein se ek IP Address select karta hai aur DHCP Request Message Broadcast karta hai.
	- Is Message mein Client batata hai ki wo kaunsa IP Address aur kis DHCP Server ka Offer accept kar raha hai.
	- Ye Broadcast isliye hota hai taaki Network ke doosre DHCP Servers ko bhi pata chal jaye ki Client ne ek particular Offer select kar liya hai.
	- Example: Tum sabko sunate hue kehte ho: "Theek hai Manager Sahab, mujhe Table No. 5 hi de do, main ye le raha hoon!"
	- Isse doosre Managers ko pata chal jata hai ki unka Offer select nahi hua, aur wo apna IP Address kisi doosre Client ko offer kar sakte hain.

- A : Acknowledgement (Unicast / Broadcast)
	- DHCP Server Client ki Request receive karne ke baad us IP Address ko Client ke liye reserve/assign karta hai.
	- Uske baad DHCP Server Client ko DHCP ACK (Acknowledgement) Message bhejta hai.
	- Is Message mein final Network Configuration confirm hoti hai, jiske baad Client assigned IP Address use kar sakta hai.
	- Ye ACK bhi Unicast ya Broadcast ho sakta hai, depending on Client aur Network Configuration.
	- Example: Manager apne Register mein likh leta hai ki Table No. 5 tumhe de di gayi hai aur tumhe confirmation de deta hai: "Done! Table No. 5 ab tumhari hai."


## Q18 : NAT Kya ha ?
NAT ka full form **Network Address Translation** hai.

NAT ek technique hai jo router ko private IP addresses ko public IP address mein translate karne ki facility deti hai, jab devices internet par communicate karte hain.

## Q19 : NAT Kyu Chiya ?
-- IPv4 Address Conservation : Ek is Single Public Ip se Ghar ka 20 Devices ya office ke 500 computers ek saath internet chala sakte hain
-- Security And Privacy : Bahar ki duniya (internet) ko tumhare local network ke devices ke asli Private IPs kabhi nahi dikhte. Koi bahar se seedha tumhare laptop ko ping ya attack nahi kar sakta jab tak router mein Port Forwarding na ki gayi ho.

## Q20 : What is NAT (Network Address Translation)? How Does It Work?

### 1. Simple HinEnglish Explanation

**Simple words mein:** Aapke ghar ya office mein multiple devices ho sakte hain, lekin sabhi devices ek hi public IP address ke through internet access kar sakte hain. Router NAT ki help se unki communication manage karta hai.

### 2. Real-World Example – Ek Residential Society

Imagine karo ek residential society hai:

- Society mein total 5 Blocks hain.
- Har Block mein 10 Apartments hain.
- Total 50 Apartments hain.
- Har apartment mein multiple people rehte hain.

Ab imagine karo society ke paas ek **Main Gate aur ek Main Reception Office** hai.

Society ke andar:

- Block A → Apartment A101, A102 ... A110
- Block B → Apartment B101, B102 ... B110
- Block C → Apartment C101, C102 ... C110
- Block D → Apartment D101, D102 ... D110
- Block E → Apartment E101, E102 ... E110

Ab society ke 50 apartments ko bahar ki duniya se communicate karna hai.

Instead of har apartment ka separate public-facing address use karne ke, society ek common external address use karti hai.

#### Society Address Structure

```text
             MAIN SOCIETY
             PUBLIC ADDRESS
              203.0.113.10
                    |
        +-----------+-----------+
        |           |           |
      BLOCK A     BLOCK B     BLOCK C
     10 Apts     10 Apts     10 Apts

        |           |           |
      BLOCK D     BLOCK E
     10 Apts     10 Apts

Total = 5 Blocks × 10 Apartments = 50 Apartments
```

Society ka main reception office external visitors ki requests receive karta hai aur identify karta hai ki request kis apartment ke liye hai.

Lekin main reception ko pata hona chahiye ki kaunsi request kis apartment se aayi thi, taaki reply correct apartment ko mil sake.

Exactly isi tarah NAT router network communication manage karta hai.

### 3. Society Example Ko Technical Networking Se Connect Karo

| Society Example | Technical Networking |
|---|---|
| Complete Society | Private Network / LAN |
| Society Main Gate / Reception | Router |
| Society ka Common External Address | Public IP Address |
| Individual Apartment | Individual Device |
| Apartment ka Internal Address | Private IP Address |
| Re#ception ka Visitor Register | NAT Translation Table |
| Bahar se aane wala Visitor | Internet Server |
| Visitor ka Apartment tak pahunchna | Return Traffic Routing |

#### Private IP Address Assign Karna

Imagine karo har apartment ko ek unique internal address diya gaya hai.

| Block | Apartment | Private IP Address |
|---|---|---|
| Block A | A101 | 192.168.1.10 |
| Block A | A102 | 192.168.1.11 |
| Block B | B101 | 192.168.2.10 |
| Block B | B102 | 192.168.2.11 |
| Block C | C101 | 192.168.3.10 |
| Block D | D101 | 192.168.4.10 |
| Block E | E101 | 192.168.5.10 |

Yahan:

- Har apartment ka apna unique internal address hai.
- Ye addresses private IP addresses ko represent karte hain.
- Ye addresses public internet par directly routable nahi hote.
- Society ka router sabhi apartments ki external communication manage karta hai.

**Note:** Ye IP addresses illustrative hain. Real network mein subnet mask aur DHCP configuration ke according addresses assign hote hain.

### 4. NAT Actually Kaise Kaam Karta Hai?

Ab maan lo Block A ke Apartment A101 mein rehne wala person YouTube open karta hai.

Uske device ka private IP address hai:

`192.168.1.10`

Society ka public IP address hai:

`203.0.113.10`

YouTube server ka IP address example ke liye:

`93.184.216.34`

#### Step 1 – Device Request

Apartment A101 ka device YouTube server ko request send karta hai.

```text
Source IP:      192.168.1.10
Source Port:    51500

Destination IP: 93.184.216.34
Destination Port: 443
```

#### Step 2 – Router Receives Request

- Request society ke main gate (Router) tak pahunchti hai.
- Router identify karta hai ki request kis internal device se aayi hai.

#### Step 3 – NAT Translation

Router private source IP ko apne public IP se replace karta hai.

**Before NAT:**

```text
192.168.1.10:51500
```

**After NAT (PAT):**

```text
203.0.113.10:40001
```

Router ek NAT translation table entry maintain karta hai, taaki response correct device ko forward ho sake.

#### Step 4 – Request Goes to Internet

- Ab internet par request society ke public IP address se jaati hai.
- YouTube server ko public source IP aur translated port dikhta hai.

#### Step 5 – Server Sends Response

YouTube server response send karta hai:

```text
Destination IP:   203.0.113.10
Destination Port: 40001
```

Router response receive karta hai aur NAT table check karta hai.

#### Step 6 – Reverse NAT Translation

Router NAT table se identify karta hai ki ye response Apartment A101 ke device ke liye hai.

**Before Reverse NAT:**

```text
203.0.113.10:40001
```

**After Reverse NAT:**

```text
192.168.1.10:51500
```

Finally, response correct device tak pahunch jata hai.

### 5. NAT Translation Table – Most Important Concept

Ab society ke reception office ka visitor register imagine karo.

Jab bhi koi apartment internet par request send karta hai, router ek entry maintain karta hai.

Isko **NAT Translation Table** kehte hain.

Example:

| Private IP:Port | Public IP:Port |
|---|---|
| 192.168.1.10:51500 | 203.0.113.10:40001 |
| 192.168.1.11:51501 | 203.0.113.10:40002 |
| 192.168.2.10:51502 | 203.0.113.10:40003 |
| 192.168.3.10:51503 | 203.0.113.10:40004 |

Ab observe karo:

- 4 different devices ke private IP addresses hain.
- Lekin sabhi devices same public IP address use kar rahe hain.
- Router different port numbers use karke connections identify kar raha hai.
- Jab response aata hai, router correct private device tak forward kar deta hai.

**Yahi technique Port Address Translation (PAT) kehlati hai.**

PAT ko commonly NAT Overload bhi kaha jata hai.

### 6. Complete NAT Working Diagram

```text
          PRIVATE NETWORK (SOCIETY)

     BLOCK A          BLOCK B
   +-----------+    +-----------+
   | Apartment |    | Apartment |
   |   A101    |    |   B101    |
   |           |    |           |
   |192.168.1.10|   |192.168.2.10|
   +-----+-----+    +-----+-----+
         |                |
         +-------+--------+
                 |
                 v
        +-------------------+
        |   SOCIETY ROUTER  |
        |                   |
        |     NAT / PAT     |
        |                   |
        | Translation Table |
        +---------+---------+
                  |
                  |
             PUBLIC IP
            203.0.113.10
                  |
                  v
               INTERNET
                  |
                  v
          +---------------+
          | Internet      |
          | Server        |
          |               |
          | 93.184.216.34 |
          +---------------+


       RESPONSE COMES BACK

          INTERNET SERVER
                  |
                  v
          SOCIETY ROUTER
                  |
                  v
           NAT TABLE CHECK
                  |
          +-------+-------+
          |               |
          v               v
       BLOCK A          BLOCK B
       A101             B101
    192.168.1.10     192.168.2.10
```



# 4. TCP And UDP  

## Q1. What is TCP?
-- Jab bi Internet pe Koi Important Citical Data Send Krna hota haii.
-- Jaise : BankTranscation , Email , File Download 
-- Tho Hum ko 100% Gurentee Chiya hota hai ki
	- Data Beech Pe Krab na Ho 
	- Gayab na ho 
	- Ek Proper Sequence pe Data mantained reha.
-- TCP Transmission Control Protocol 
	- internet ka wahi bharosemand (reliable) rulebook hai jo data ko surakshit aur sahi sequence mein pahunchane ki zimmedari leta hai.
	- TCP Transport layer (Layer 4) par kaam karta hai.
	- yeh ek connection Oriented aur Reliable Protocol hai
	- HTTP , HTTPS , FTP , SMPT/Email Sab is ko hi use krta ha. 

## Q2. How Does TCP Provide reliable Communcation(5 Pillars of TCP Reliability) ?
-- 5 Core Mechanisms
1. 3-Way Handshake (Connection Establishment) :  Data bhejne se pehle Sender aur Receiver ke beech ek reliable connection banta hai:
	-- SYN (Synchronize) : Client server ko kehta hai, "Kya hum connect kar sakte hain?"
	-- SYN-ACK (Synchronize-Acknowledge): Server KEtha hai , "Haam nain rEady hu , Kya Tum bhi ready ho?"
	-- ACK (Acknowledge): Client kehta hai, "Haan, ab data bhejna shuru karte hain!"
2. Sequencing (Packet Numbering): 
	-- TCP bade data ko chhote Segments/Packets mein todta hai
	-- har packet ko ek Sequence Number deta hai (Seq 1, Seq 2, Seq 3)
	-- Agar packets alag-alag raston se aage-peeche pahunchein, toh receiver unhe sequence number ke hisaab se wapas sahi order mein jod leta hai.
3. Acknowledgements (ACK) & Retransmission:
	-- Har packet milne par receiver ek ACK signal wapas bhejta hai.
	-- Agar sender ko ek fix time (Timeout) ke andar ACK nahi milta, toh TCP samajh jata hai ki packet raste mein drop/lose ho gaya hai, aur wo us packet ko dobara bhejta (Retransmit) hai.
4. Error Detection (Checksum): Har TCP segment mein ek mathematical code (Checksum) hota hai. Receiver data milne par check karta hai ki raste mein data corrupt toh nahi hua. Agar corrupt hai, toh packet drop karke dobara mangwa liya jata hai.
5. Flow Control & Congestion Control:
	- Flow Control (Windowing): Agar receiver slow hai (jaise purana phone) aur sender fast (superfast server), toh TCP data bhejne ki speed kam kar deta hai taaki receiver ka buffer overflow na ho.
	- Congestion Control: Agar internet network mein traffic jam hai, toh TCP sending speed adjust karke packet loss rokta hai.

## Q3. What is UDP ? 
-- Internet pe Har Kam mein 100% accuracy aur confimration zaroori nahi hota .
-- Kahi Barr Speed(tezi) sabse zyada zaroori hoti hai. 
-- UDP (Use Datagram Protocol)
	-- Light weight And Super fast Protocol hai.
	-- Jo Bina kisi connection setup ya delivery receipt ke seedha dta fire karta rehta hai. 
	-- Isme agar 1–2 packets raste mein gir bhi jayein, toh bhi yeh rukta nahi aur na hi unhe dobara bhejta hai—bas live flow chalata rehta hai.
	-- ConnectionLess And Unreliable Protocol
	-- Header Size : 8 Bytes Compare to TCP which is 20 - 60 Bytes
	-- No Handshake and No retransmission.
	-- UDP data ko chhote tukdon (Datagrams) mein tod kar seedha destination IP aur Port par bhej deta hai. Na yeh 3-way handshake karta hai, na ACK ka wait karta hai, aur na hi lost packets ko dobara bhejta hai.

## Q4 : When should we use UDP?
-- Live Video/Audio Calls & Streaming:
-- Online Multiplayer Gaming
-- Stock Market LTP BroadCasting.

## Q5 : Difference In TCP And UDP ? 
-- Connection Set UP :
	- TCP : Connection-Oriented  ,Data bhejne se pehle client aur server ke beech 3-Way Handshake (SYN, SYN-ACK, ACK) hota hai.
	- UDP : eh Connectionless hai. Bina kisi handshake ke seedha data (Datagrams) bhejna shuru kar deta hai.
-- Reliability & Data Recovery
	- TCP: Har packet ka Sequence Number hota hai aur receiver se Acknowledgement (ACK) aata hai. Agar packet kho jaye, toh TCP use Retransmit karta hai.
	- UDP: Na koi sequence number, na koi ACK, aur na hi retransmission. Lost packets hamesha ke liye drop ho jate hain.
-- Speed and Overhead
	- TCP : Header size 20–60 Bytes ka hota hai + handshake + ACK ka wait = Thoda slow (High Latency).
	- UDP : Header size sirf 8 Bytes ka hota hai = Bahut fast (Low Latency).
-- Real World Protocol 
	- TCP : Web Browsing (HTTP/HTTPS), Email (SMTP/IMAP), File Transfer (FTP), SSH.
	- UDP : Video/Voice Calls (Zoom, VoIP), Live Streaming, Online Gaming, DNS, DHCP.

## Q6 : TCP Three Way HandShake?
-- Purpose :
	- Jab do computers internet par TCP ke zariye koi zaroori data bhejna chahte hain
	- toh data bhejne se pehle unhe pakka karna hota hai ki dono taraf ke devices active hain ya nai
	- Is liya TCP three way handshake Concept Use Krta ha
-- Concept :
	- Step 1 : SYN (Synchronize) (Syn : 100)
		- Client -> Server: Client ek packet bhejta hai jisme SYN flag 1 set hota hai aur ek random Initial Sequence Number (ISN) hota hai (maan lo Seq = 100). 
		- Matlab : Client server ko bol raha hai, "Main connection start karna chahta hoon aur mere packets 100 number se shuru honge.
	- Step 2 : SYN-ACK (Synchronize + Acknowledge) (Syn : 300 , Ack : 101)
		- Server -> Client : Server request accept karta hai aur ek packet wapas bhejta hai jisme SYN aur ACK dono flags 1 hote hain.
		- Server Ack = 101 (Client ka Seq + 1) bhejta hai yeh batane ke liye ki "Mujhe tumhara 100 wala packet mil gaya hai, ab 101 bhejna."
		- Saath hi server apna khud ka Sequence Number (Seq = 300) bhejta hai.
	- Step 3 : ACK (Acknowledge) (Ack : 301)
		- Client -> Server: Client server ke SYN-ACK ko confirm karne ke liye ek final packet bhejta hai jisme ACK flag 1 hota hai aur Ack = 301 (Server ka Seq + 1) hota hai.
		- Result: Connection ESTABLISHED ho jata hai! Ab dono taraf se reliable data transfer (HTTP/HTTPS request) shuru ho sakta hai.

## Q7 : Why Does TCP Required Three-Way Handshake? 
1. TCP is Full Duplex Protocol (dono taraf se ek saath data ja aur aa sakta hai)
	- (SYN): Confirm karta hai ki Client data bhej sakta hai Server.
	- (SYN-ACK): Confirm karta hai ki Server data receive kar sakta hai aur wapas bhej bhi sakta hai (Client receive kar sakta hai).
	- (ACK) : Server Ko Confirm krna ki Client Data Recieve bi kr skta ha
2. Initial Sequence Numbers (ISN) Synchronize Karna
	- TCP data packets ko order mein rakhne ke liye sequence numbers use karta hai
	- 3-Way Handshake ke dauran Client aur Server apne-apne starting random Initial Sequence Numbers (ISN) exchange aur sync karte hain (Seq = 100, Seq = 300), taaki aage aane wale packets ka track rakha ja sake.
3. Purane Duplicate SYN Packets (Delayed Packets) se Bachna: Maan lo network slow hone ki wajah se Client ka koi purana SYN packet 10 second der se Server par pahuncha, jabki Client wo connection kab ka band kar chuka tha.
	- Agar sirf 2-Way Handshake hota, toh Server us purane SYN par turant connection khol kar apni memory/resources waste karne lagta.
	- 3-Way Handshake mein: Server jab SYN-ACK bhejta hai, toh Client dekhta hai ki "Maine toh yeh request abhi bheji hi nahi!" aur Client ACK ki jagah RST (Reset) bhej kar us fake/purane connection ko turant band kar deta hai.

## Q8 : Explain the TCP Four Way Connection Termnation.
-- Jab do computers ke beech TCP connection ban jata hai, toh wo Full-Duplex hota hai—yani dono taraf se data aa aur ja sakta hai. 
-- Connection ko cleanly band karne ke liye aisa nahi ho sakta ki ek side achanak taar kaat de, kyunki ho sakta hai doosri side abhi bhi kuch zaroori data bhej rahi ho! Isliye dono sides ko alag-alag ijazat lekar apna-apna connection band karna padta hai,
-- Isi ko TCP Four-Way Connection Termination Ki HElp se Kra Jata ha
-- Step 1 : FIN (Client -> Server)
	- Jab Client ka saara data bhejna khatam ho jata hai, toh wo ek segment bhejta hai jisme FIN = 1 flag set hota hai (Seq = u).
	- Client FIN_WAIT_1 state mein chala jata hai.
	- Eg : (FIN - Tumne apni baat khatam ki): Tum kehte ho: "Bhai, meri taraf se saari baat khatam ho gayi hai, main ab kuch aur nahi bolunga."
-- Step 2 : ACK (Server -> Client)
	- Server ko FIN milta hai aur wo turant ek ACK (Ack = u + 1) wapas bhejta hai yeh batane ke liye ki "Mujhe pata chal gaya ki tumne bhejna band kar diya hai."
	- Ab Client se Server ka rasta band (Half-Closed) ho gaya hai. Client FIN_WAIT_2 state mein wait karta hai, par Server abhi bhi apna bacha hua data Client ko bhej sakta hai.
	- Eg : (ACK - Dost ne suna): Dost kehta hai: "Theek hai bhai, samajh gaya ki tumhari baat khatam ho gayi. Bas 2 second ruko, main apna aakhri point bol doon." (Yahan tumhari side band ho gayi, par dost abhi bhi bol sakta hai).
-- Step 3: FIN (Server -> Client)
	- Jab Server ka bhi bacha hua data bhejna poora ho jata hai, toh Server apni taraf se FIN = 1 (Seq = w) bhejta hai.
	- Server LAST_ACK state mein chala jata hai.
	- Eg : (FIN - Dost ne bhi apni baat khatam ki): 2 second baad dost kehta hai: "Haan, ab meri taraf se bhi baat poori ho gayi hai!"
-- Step 4 : ACK (Client -> Server)
	- Client is FIN ko receive karke final ACK (Ack = w + 1) bhejta hai.
	- Server ACK milte hi connection CLOSED kar deta hai.
	- Client TIME_WAIT state mein 2 MSL (Maximum Segment Lifetime, ~30–120 seconds) rukta hai taaki agar final ACK raste mein kho jaye toh wo dobara bhej sake, aur phir CLOSED ho jata hai.

## Q9 : What are SYN, ACK, FIN and RST flags?
-- Har TCP packet ke header mein 6 se 9 Control Flag bits hote hain (har flag ya toh 1 = Active/ON hota hai, ya 0 = Inactive/OFF):
1. SYN (Synchronize Flag)
	- Kaam: Naya TCP connection shuru (initiate) karne ke liye use hota hai.
	- Technical Role: Yeh dono devices ke Initial Sequence Numbers (ISN) ko synchronize karta hai. Yeh sirf 3-Way Handshake ke pehle aur doosre packet (SYN aur SYN-ACK) mein 1 hota hai.
2. ACK (Acknowledgement Flag):
	- Kaam: Yeh confirm karta hai ki pichla bheja gaya packet successfully receive ho gaya hai.
	- Technical Role: Jab ACK = 1 hota hai, toh packet ke andar Acknowledgement Number valid hota hai (jo batata hai ki receiver ab agla kaunsa byte number expect kar raha hai). Pehele SYN packet ko chhod kar lagbhag har packet mein ACK = 1 hota hai.
3. FIN (Finish Flag):
	- Kaam: Connection ko gracefully (tamiz se / cleanly) band karne ke liye use hota hai.
	- Technical Role: Sender batata hai ki "Meri taraf se saara data bhejna poora ho gaya hai, ab main apni stream band kar raha hoon." Yeh 4-Way Connection Termination mein use hota hai.
4. RST (Reset Flag):
	- Kaam: Connection ko turant aur forcefully (abruptly) todne ke liye use hota hai.
	- Technical Role: Jab koi unexpected error aaye, koi band (closed) port par request bheje, ya firewall/server kisi suspicious connection ko block kare, toh RST = 1 bheja jata hai. Isme 4-way handshake ka wait nahi hota—connection seedha kill ho jata hai.

## Q10 : What are Sequence Numbers and Acknowledgment Numbers?
-- Jab internet par koi badi file ya message bheja jata hai, toh wo ek saath nahi jata—balki chhote-chhote tukdon (Packets/Segments) mein toot kar alag-alag raston se travel karta hai.
-- Raste mein yeh tukde aage-peeche ho sakte hain ya koi tukda kho sakta hai.
-- In tukdon ko sahi order mein wapas jodne aur kaunsa tukda mil chuka hai iska hisaab rakhne ke liye TCP do numbers use karta hai: Sequence Number aur Acknowledgment Number.
-- Sequence Number (Seq - 32-bit field):
	- Yeh batata hai ki is TCP segment ke andar bheje ja rahe data ka pehla (first) byte number kya hai.
	- Maan lo Client ko 300 Bytes ka data bhejna hai (100 bytes per packet), aur starting sequence number 1 hai:
		- Packet 1: Seq = 1 (Carries Bytes 1 to 100).
		- Packet 2: Seq = 101 (Carries Bytes 101 to 200).
		- Packet 3: Seq = 201 (Carries Bytes 201 to 300).
	- Benefit: Receiver in sequence numbers ko dekh kar out-of-order packets ko reassemble karta hai aur duplicate packets ko pehchan kar drop kar deta hai.
-- Acknowledgment Number (Ack - 32-bit field):
	- Yeh receiver ke dwara bheja gaya wo number hai jo batata hai ki "Main is byte number tak ka saara data receive kar chuka hoon, aur ab mujhe agla yeh byte number chahiye."
	- Formula: Ack Number = Last Received Byte Number + 1 (ya Received Seq + Data Length).
	- Example: Jab Server ko Packet 1 (Seq = 1, 100 Bytes) mil jata hai, toh Server wapas bhejta hai Ack = 101.
	- Packet Loss Detection: Agar Packet 2 (Seq = 101) raste mein kho gaya aur Packet 3 (Seq = 201) Server par pahunch gaya, toh Server baar-baar Ack = 101 (Duplicate ACK) bhejta rahega—jisse Client samajh jayega ki byte 101 missing hai aur wo Packet 2 ko turant retransmit kar dega!

## Q11 : How Does TCP handle packet Loss? 
-- TCP packet loss ko detect aur recover karne ke liye 2 main mechanisms use karta hai:
1.  Retransmission Timeout (RTO-Timer Based Recovery) : 
	- Jab bhi TCP sender koi packet bhejta hai, toh wo ek internal countdown timer (RTO - Retransmission Timeout) start kar deta hai.
	- Agar receiver ko packet mil jata hai, toh wo ek ACK wapas bhejta hai aur timer band ho jata hai.
	- Agar packet raste mein kho jaye: Receiver ko kuch nahi milta, isliye wo koi ACK nahi bhejta. Jab sender ka RTO timer zero ho jata hai, toh sender maan leta hai ki packet lost ho gaya hai aur us packet ko retransmit kar deta hai.
2. Fast Retransmit (3 Duplicate ACKs - Without Waiting for Timeout):
	- Kai baar RTO timer khatam hone ka wait karne se speed bahut slow ho jati hai. Isse bachne ke liye TCP Fast Retransmit use karta hai.
	- Kaise kaam karta hai: Maan lo Sender ne Packet 1, Packet 2, Packet 3, Packet 4 bheje, aur beech mein Packet 2 kho gaya:
		- Packet 1 pahuncha -> Receiver ne bheja Ack = 2.
		- Packet 3 pahuncha (Out-of-order!) -> Receiver dekhta hai Packet 2 missing hai, isliye wo phir bhejta hai Ack = 2 (1st Duplicate ACK).
		- Packet 4 pahuncha -> Receiver phir bhejta hai Ack = 2 (2nd Duplicate ACK)
		- Packet 5 pahuncha -> Receiver phir bhejta hai Ack = 2 (3rd Duplicate ACK).
	- Jaise hi Sender ko 3 Duplicate ACKs ek hi number ke liye milte hain, wo timer expire hone ka wait kiye bina turant Packet 2 ko Fast Retransmit kar deta hai!

## Q12 : What is TCP Flow Control?
-- Samjo : 
	-  Internet par har device ki data process karne ki capacity alag hoti hai
	- ek superfast server 1 second mein 100 MB data bhej sakta hai,
	- jabki ek purana smartphone ya slow laptop ek baar mein sirf 5 MB hi handle kar pata hai.
	- Agar sender bina ruke tezi se data bhejta rahe, toh receiver ki memory bhar (overflow) jayegi aur saara data gir kar waste ho jayega.
	- TCP Flow Control ek speed-matching system hai jo Sender ki speed ko Receiver ki capacity ke hisaab se control karta hai.

## Q13 : How TCP Control Flow Works? (Sliding Window Mechanism)
-- Window Size Advertise Karna : Jab bhi Receiver koi ACK packet bhejta hai, toh wo saath mein apna rwnd (Receive Window) size bhi likh kar bhejta hai—jaise rwnd = 4000 Bytes (iska matlab hai: "Mere buffer mein abhi 4000 Bytes ki khali jagah hai, itna hi bhejna").
-- Sender ka Limit mein Rehna: Sender check karta hai ki unacknowledged data kabhi bhi Receiver ke rwnd se zyada na ho. Agar rwnd = 4000 Bytes hai, toh Sender max 4000 Bytes hi bhejega aur ruk jayega.
-- Buffer Full Hone Par (Zero Window): Agar Receiver ki application slow hai aur buffer poora bhar gaya, toh Receiver rwnd = 0 (Zero Window) bhejta hai. Sender data bhejna bilkul rok deta hai.
-- Window Probe & Resume: Sender thodi-thodi der mein 1-byte ka Zero Window Probe bhej kar puchta rehta hai ki "Kya jagah khali hui?". Jaise hi Receiver ka buffer khali hota hai, wo naya rwnd (e.g., rwnd = 3000 Bytes) bhejta hai aur data transfer phir shuru ho jata hai.

# 5. HTTP , HTTPs
## Q1: What is HTTP?

- HTTP ka full form **HyperText Transfer Protocol** hai.
- Ye ek **Stateless Protocol** hai, iska matlab server har HTTP request ko independently treat karta hai. Server automatically previous request ka context yaad nahi rakhta.
- HTTP, **Application Layer** par kaam karta hai.
- HTTP define karta hai ki Client (jaise Web Browser) aur Server ek dusre ke saath web par kaise communicate karenge.
- Ye communication **Request-Response Model** follow karta hai.
- Traditionally, HTTP TCP Port **80** aur HTTPS TCP Port **443** use karta hai. HTTP/3, however, QUIC protocol ke through UDP use karta hai.

**In Short:** HTTP ek set of rules hai jo define karta hai ki Client aur Server ke beech data kaise request aur transfer hoga.

---

## Q2: HTTP Request-Response Cycle

HTTP Request-Response Cycle ko samajhne ke liye hum ek **Restaurant Example** lenge.

Imagine karo tum ek restaurant mein jaate ho aur food order karte ho.

Yahan:
- **You (Customer)** = Client (Browser)
- **Waiter** = Request Handler
- **Kitchen** = Server
- **Food** = Response (Data)

Ab dekhte hain ki jab tum browser mein koi website open karte ho toh background mein kya hota hai.

### Step 1: DNS Lookup and Connection Establishment

- Jab hum browser mein koi website enter karte hain, jaise `www.amazon.com`, toh browser ko us website ke server ka IP Address chahiye hota hai.
- Iske liye browser DNS (Domain Name System) se lookup karta hai.
- DNS domain name ko corresponding IP Address mein resolve karta hai.
- IP Address milne ke baad browser aur server ke beech connection establish hota hai.
- HTTP/1.1 aur HTTP/2 mein generally TCP Three-Way Handshake hota hai.
- HTTPS mein iske baad TLS Handshake bhi hota hai.
- HTTP/3 mein TCP ki jagah QUIC connection establish hota hai.

**Restaurant Example:**

Imagine karo tum restaurant mein enter karte ho. Sabse pehle tumhe restaurant ki location pata honi chahiye.

DNS bhi kuch aisa hi kaam karta hai. Jaise Google Maps kisi restaurant ka address locate karta hai, waise hi DNS website ka IP Address find karne mein help karta hai.

**In Short:** DNS website ka IP Address find karta hai, aur uske baad browser server ke saath connection establish karta hai.

### Step 2: HTTP Request (Client → Server)

- Connection establish hone ke baad browser server ko ek HTTP Request bhejta hai.
- HTTP Request ek structured message hota hai jo server ko batata hai ki client ko kya chahiye.
- HTTP/1.1 mein request ke mainly 3 parts hote hain:

#### 1. Request Line

Ismein 3 cheezein hoti hain:

- **HTTP Method:** Server ko batata hai ki client kya action perform karna chahta hai.
  - GET → Data retrieve karna.
  - POST → Server ko data send karna.
  - PUT → Resource create ya completely update karna.
  - DELETE → Resource delete karna.
- **Path:** Batata hai ki server par kis resource ko access karna hai. Example: `/menu`
- **HTTP Version:** Batata hai ki kaunsa HTTP version use ho raha hai. Example: `HTTP/1.1`

#### 2. Headers

Headers request ke baare mein additional information provide karte hain.

Examples:
- `Host: restaurant.com` → Kis website ko request bhejni hai.
- `User-Agent: Chrome` → Client/browser ki information.
- `Accept: text/html` → Client kis type ka response accept kar sakta hai.
- `Content-Type: application/json` → Request body mein kis type ka data hai.

#### 3. Body (Optional)

- Body mein actual data hota hai jo client server ko send karta hai.
- Mostly POST aur PUT requests mein use hoti hai.
- Example: Login form ka username aur password ya registration form ka data.

**Restaurant Example:**

Imagine karo tum restaurant mein waiter ko bolte ho:

"Mujhe ek Veg Burger order karna hai."

Yahan:
- **Method:** GET (Agar tum menu dekhna chahte ho) ya POST (Agar tum actual order place kar rahe ho).
- **Path:** `/orders`
- **Headers:** Extra information, jaise order kis format mein bheja ja raha hai.
- **Body:** Burger ka naam, quantity aur other order details.

Waiter tumhari request kitchen tak pahucha deta hai.

**Example HTTP/1.1 Request:**

```http
POST /orders HTTP/1.1
Host: restaurant.com
Content-Type: application/json

{
  "item": "Veg Burger",
  "quantity": 2
}
```

**In Short:** HTTP Request client ki taraf se server ko batati hai ki humein kya chahiye ya hum kya data send karna chahte hain.

### Step 3: Server Processing

- Jab server ko HTTP Request receive hoti hai, toh server us request ko process karta hai.
- Server request ka Method, Path aur Headers check karta hai.
- Uske baad application logic execute hota hai.
- Agar required data database mein available hai, toh server database se data retrieve karta hai.
- Agar client ne koi data send kiya hai, toh server usko validate aur process karta hai.
- Finally, server client ke liye HTTP Response prepare karta hai.

**Examples of Web Servers / Server Technologies:**
- Nginx
- Apache
- Node.js (Runtime environment jo server-side applications run kar sakta hai)

**Restaurant Example:**

Waiter tumhara order kitchen tak pahucha deta hai.

Ab chef:
1. Check karta hai ki Veg Burger available hai ya nahi.
2. Burger prepare karta hai.
3. Order ready hone ke baad waiter ko de deta hai.

Exactly isi tarah server client ki request process karta hai aur response prepare karta hai.

**In Short:** Server client ki request ko understand aur process karta hai, required data retrieve karta hai aur response prepare karta hai.

### Step 4: HTTP Response (Server → Client)

- Request process hone ke baad server browser ko HTTP Response bhejta hai.
- HTTP Response mein server client ko batata hai ki request successfully process hui ya nahi.
- HTTP/1.1 Response ke mainly 3 parts hote hain:

#### 1. Status Line

Ismein 3 cheezein hoti hain:

- **HTTP Version:** Kaunsa HTTP version use ho raha hai.
- **Status Code:** Request ka result batata hai.
- **Reason Phrase:** Status Code ka short description.

Examples:
- `200 OK` → Request successfully process hui.
- `201 Created` → New resource successfully create hua.
- `400 Bad Request` → Client ki request mein problem hai.
- `401 Unauthorized` → Authentication required hai ya fail hui hai.
- `404 Not Found` → Requested resource nahi mila.
- `500 Internal Server Error` → Server ke andar error aaya hai.

#### 2. Headers

Response Headers response ke baare mein additional information provide karte hain.

Examples:
- `Content-Type: text/html` → Response body mein HTML hai.
- `Content-Length: 1024` → Response body ka size bytes mein hai.
- `Cache-Control: max-age=3600` → Caching instructions provide karta hai.

#### 3. Body (Optional)

- Body mein actual response data hota hai.
- Ye HTML, CSS, JavaScript, JSON, Image ya other data ho sakta hai.
- Har response mein body hona zaroori nahi hai.

**Restaurant Example:**

Ab chef tumhara Veg Burger prepare karke waiter ko de deta hai.

Waiter tumhare paas aakar bolta hai:

"Sir, aapka order ready hai!"

Yahan:
- **Status Code: 200 OK** → Order successfully prepare ho gaya.
- **Headers:** Order ki additional information.
- **Body:** Actual Veg Burger.

Agar Burger available nahi hota, toh waiter tumhe inform karta ki order complete nahi ho sakta. Ye bhi server response ke similar hai.

**Example HTTP/1.1 Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Order placed successfully",
  "item": "Veg Burger",
  "quantity": 2
}
```

**In Short:** HTTP Response server ki taraf se client ko bheja gaya reply hota hai, jisme request ka result aur requested data hota hai.

### Step 5: Browser Rendering

- Jab browser ko server se HTTP Response milta hai, toh browser response ko process karta hai.
- Agar response mein HTML hai, toh browser HTML ko parse karke DOM (Document Object Model) create karta hai.
- CSS ko process karke CSSOM create karta hai.
- JavaScript ko execute karta hai.
- In sab processes ke through browser webpage ko render karta hai aur user ko screen par display karta hai.

**Restaurant Example:**

Jaise waiter tumhara Veg Burger tumhari table par serve karta hai aur ab tum usse dekh aur enjoy kar sakte ho.

Exactly isi tarah browser server se received data ko process karke tumhari screen par webpage display karta hai.

**In Short:** Browser server se received response ko process karta hai aur user ko webpage display karta hai.

---

## Q3 : What is HTTPs ?
-- HTTPS (HyperText Transfer Protocol Secure) is the secure version of HTTP that encrypts communication between a web browser and a server using TLS (Transport Layer Secirity) - Formerly known as SSL.
-- Jab tum internet par koi password , bank card details , ya personal message bhejta ho , toh wo data beech ke kai routers aur Wi-Fi networks se hokar guzarta hai
-- Normal HTTP mein data bilkul khule aam (plain text) jata hai, jise koi bhi hacker beech mein padh ya badal sakta hai.
-- HTTPS (HyperText Transfer Protocol Secure) usi HTTP ke upar ek suraksha kavach (Encryption layer) laga deta hai taaki tumhara data ek secret code mein badal jaye aur sirf asli website hi use padh sake.
IN SHORT : Secure HTTP With Encryption using TLS

## Q4 : How HTTPs is Different From HTTP ?
1. Sceurity And Enryption
    - HTTP: Data Plain Text mein travel karta hai.
    - HTTPS: Data TLS Encryption (Symmetric + Asymmetric encryption) se scrambled/ciphertext ban jata hai (e.g., password123 ban jata hai x9#fK2@9Lm!). Beech mein koi hacker packet pakad bhi le toh padh nahi sakta.
2. Default Port Number:
    - HTTP: Default TCP Port 80 use karta hai.
    - HTTPS: Default TCP Port 443 use karta hai.
3. Authentication (SSL/TLS Certificate):
    - HTTP: Koi identity check nahi hoti—koi bhi nakli website bank jaisa page bana kar tumhe dhokha de sakti hai.
    - HTTPS: Website ke paas ek trusted Certificate Authority (CA) (jaise DigiCert, Let's Encrypt) ka digital SSL/TLS Certificate hota hai jo prove karta hai ki website asli hai (browser mein Padlock 🔒 icon dikhta hai).
4. Data Integrity & SEO :
    - HTTP: Raste mein ISP ya hacker webpage mein ads inject kar sakta hai ya data badal sakta hai. Google Chrome aisi sites ko "Not Secure" mark karta hai.
    - HTTPS: Hashing (MAC) ki wajah se agar data mein 1 bit ka bhi badlav hua toh browser turant pakad leta hai. Google search rankings (SEO) mein bhi HTTPS websites ko priority milti hai.

## Q5 : Explain GET , POST, PUT , PATCH and DELETE.
-- Jab Bi Browser ya Mobile app kisi server se baat karta hai
-- toh server ko yeh batana zaroori hota hai ki tum uus data ke saath kya action karna chahte ho  
-- Jaise Data Dekhna  hai , naya banana hai , poora badalna hai , thoda sa sudharna hai , ya mitna ha.
-- ya Sab krna ka Liya HTTP ke pas 5 Methods ha , Jin Ko CRUD Operation Ketha hain :
    GET , POST , PUT , PATCH , aur DELETE
-- GET(Read / Fetch Data) :
    - Kaam : Server se data Mangna (jaise user profile ya products list load karna).
    - Properties : Yeh Safe (server par kuch change nahi karta) aur Idempotent (10 baar call karo toh bhi same result milega) hota hai. Data URL query parameters mein jata hai (?id=10), request body nahi hoti.
-- POST(Create New Resource) : 
    - Kaam : Server par naya data create karna (jaise naya account signup karna ya naya order place karna). Data Request Body (JSON) mein jata hai.
    - Properties : Yeh Non-Idempotent hai—agar tum payment ya order ki POST request galti se 2 baar bhej doge, toh 2 alag orders create ho jayenge!
-- PUT (Full Update / Replace) : 
    -  Kaam : Kisi existing resource ko poora replace karna. Isme tumhe object ki saari fields bhejni padti hain (agar koi field chhod di, toh wo null ho sakti hai).
    - Properties: Yeh Idempotent hai—ek hi data ke saath PUT 5 baar bhejo, database mein final result wahi same rahega.
-- PATCH (Partial Update) :
    - Kisi existing resource ki sirf kuch specific fields update karna (jaise sirf user ka password ya email badalna). Isse bandwidth bachti hai kyunki poora object nahi bhejna padta.
-- DELETE (Remove Karna):
    - Exisitng Data Ko System se Remove Krna.

## Q6 : What is Idempotency in HTTP?

### 1. Simple Explanation & Daily Life Example (Purpose)
**Purpose:** Internet kabhi-kabhi unstable hota hai—agar tumne kisi website par button dabaya aur network glitch ki wajah se response nahi aaya, toh tumhara browser ya app automatically us request ko dobara bhej (retry kar) sakta hai. **Idempotency** ek aisi property hai jo guarantee deti hai ki **chahe tum ek hi request ko 1 baar bhejo ya galti se 10 baar bhej do, server par uska final asar (result) bilkul ek jaisa rahega**—koi duplicate entry ya nuksan nahi hoga.

**Daily Life Example:**
Socho tumhare paas **2 alag-alag buttons** hain:
1. **Idempotent Button = Lift (Elevator) ka Call Button (`5th Floor`):**
   Tumne 5th floor par jaane ke liye button ek baar dabaya -> lift 5th floor ke liye book ho gayi. Agar gusse ya jaldi mein tumne us button ko **10 baar aur daba diya**, toh kya 10 alag-alag lifts aa jayengi? **Nahi!** Final result wahi rahega—ek hi lift 5th floor par aayegi.
2. **Non-Idempotent Button = Coffee Vending Machine ka "Order & Pay ₹50" Button:**
   Tumne ek baar button dabaya -> ₹50 kat gaye aur 1 coffee bani. Agar tumne galti se **2 baar button daba diya**, toh ₹100 kat jayenge aur 2 coffees ban jayengi! Yahan har click se naya side-effect ho raha hai, isliye yeh **Idempotent nahi hai**.

---

### 2. Technical Connection
Ab is Lift Button aur Coffee Machine wale example ko HTTP Methods aur REST APIs se relate karte hain:

Technically, ek HTTP method **Idempotent** tab kahlata hai jab **ek hi request ko multiple times bhejne par server ka state (database ka data) bilkul wahi rahe jo pehli baar bhejne par hua tha** (bhale hi response status code alag aaye, jaise pehli baar `200 OK` aur doosri baar `404 Not Found`).

**Kaunse HTTP Methods Idempotent hain aur Kaunse Nahi?**

1. **Idempotent Methods (`GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`):**
   * **`GET` (Idempotent & Safe):** `GET /users/10` ko 1 baar chalao ya 100 baar, database mein kuch change nahi hota—har baar wahi user data read hota hai.
   * **`PUT` (Idempotent):** `PUT /users/10` ke saath `{ "city": "Jammu" }` 5 baar bhejoge, toh har baar `User 10` ki city `"Jammu"` hi set hogi—server ka final state bilkul same rahega.
   * **`DELETE` (Idempotent):** `DELETE /users/10` pehli baar chalaoge toh `User 10` delete ho jayega (`200 OK`). Doosri aur teesri baar chalaoge toh `404 Not Found` aayega, par **server ka state bilkul same rahega** (yani `User 10` deleted hi rahega, koi aur user delete nahi hoga).

2. **Non-Idempotent Methods (`POST` aur usually `PATCH`):**
   * **`POST` (Not Idempotent):** `POST /orders` bhejne par har baar ek **naya** order ID create hota hai. Agar network timeout hone par client `POST /payments` dobara bhej de, toh user ke bank account se **2 baar paise kat jayenge**! (Isliye payment gateways mein developers custom **`Idempotency-Key`** header bhejte hain).
   * **`PATCH` (Usually Not Idempotent, though can be made so):** Agar `PATCH` mein relative operation ho jaise `{ "incrementAgeBy": 1 }`, toh 3 baar chalane par age `+3` badh jayegi (state badal gaya!). Haan, agar sirf `{ "city": "Delhi" }` set karein toh wo idempotent ki tarah behave kar sakta hai.

---

## Q7 : Explain HTTP Status Code ?
1. 200 OK (Success) :  
    - Request bilkul successful rahi aur server ne requested data (HTML page ya JSON response) wapas bhej diya. Usually GET, PUT, ya PATCH ke saath aata hai.
    - Yeh lijiye aapka passbook print ho gaya, kaam done!
2. 201 Created (Resource Created) :
    - Request successful rahi aur server/database mein ek naya record create ho gaya hai (jaise naya user signup ya naya order). Usually POST request ke response mein aata hai.
    - Aapka naya bank account khul gaya hai, yeh rahi nayi account copy!
3. 301 Bad Request (Client Input Error) : 
    - Client ne galat syntax, missing fields, ya invalid JSON bheja hai jise server samajh ya validate nahi kar pa raha (e.g., email field mein bina @ ke text bhej dena).
4. 401 Unauthorized (Authentication Required):
    - Client ne khud ko authenticate (Login) nahi kiya hai, ya uska JWT Token / Session expire ho gaya hai. (Naam "Unauthorized" hai, par asli matlab "Unauthenticated" hota hai—yani "Tum kaun ho? Pehle login karo!").
5. 403 Forbidden (Permission Denied) :
    - Server ko pata hai ki tum kaun ho (tum logged-in ho), par tumhare paas is resource ko access karne ka adhikar (Authorization) nahi hai (jaise ek normal user ka /admin/dashboard kholne ki koshish karna).
6. 404 Not Found (Resource Missing):
    - Server tak connection toh pahunch gaya, par jo URL path ya record ID tum maang rahe ho wo server par exist hi nahi karta.
7. 500 Internal Server Error (Server Crash / Bug):
    - Client ki request bilkul sahi thi, par backend server ke code mein koi unhandled exception, null pointer error, ya database crash ho gaya.

## Q8 : What are HTTP Request and Response Headers?
-- Jab tum internet par koi data maangte ho ya server tumhe koi webpage bhejta hai, toh sirf asli content (Body) bhejna kaafi nahi hota. 
-- Dono ko ek-doosre ko kuch extra jaankari (Metadata) bhi deni padti hai—jaise "Main kaunsa browser use kar raha hoon?", "Mujhe data English mein chahiye ya Hindi mein?", ya "Yeh file kitni badi hai aur kab expire hogi?"
-- Isi extra jaankari ko HTTP Request aur Response Headers kehte hain.
-- HTTP Request Headers (Client -> Server) : Yeh headers Browser ya Mobile App server ko bhejta hai taaki server ko client ki pehchan aur zaroorat pata chale:
    - Host : Kis domain par request ja rahi hai (e.g., Host: www.google.com).
    - User-Agent: Client kaunsa browser, OS, ya device use kar raha hai (e.g., Mozilla/5.0 (Windows NT 10.0) Chrome/120.0).
    - Authorization: User ki login identity ya token bhejne ke liye (e.g., Bearer eyJhbGciOiJIUzI1Ni...).
    - Accept: Client kis format mein response chahta hai (e.g., Accept: application/json ya text/html).
    - Cookie: Purane stored session cookies server ko wapas bhejne ke liye.
-- HTTP Response Headers (Server -> Client) : Yeh headers Server client ko bhejta hai taaki browser ko pata chale ki aane wale data ko kaise dikhana aur store karna hai:
    - Content-Type : Response body Kis format mein hai (e.g. application/json, text/html; charset=UTF-8, image/png)
    - Content-Length: Response body ka exact size bytes mein (e.g., Content-Length: 4520).
    - Set-Cookie: Browser ko bolna ki yeh session ID ya token apne paas save kar le.
    - Cache-Control: Browser ko batana ki is file ko kitni der tak cache (memory) mein save rakhna hai (e.g., max-age=3600).
    - Location: Redirection (301/302) ke case mein naya URL batana.

## Q9 : What we Need Cookies And Session?
-- HTTP ek Stateless Protocol ha.
-- Suppose Tum na Login kiya , phir new page open kiya , toh server bhool jata hai ki tum kaun ho,
-- Is bhulakkadpan ko door karne aur user ko logged-in rakhne (ya shopping cart yaad rakhne) ke liye Cookies aur Sessions ka use hota hai.
-- Cookies and Sessions are used together to maintain user state (like login status and shopping carts) across multiple requests:

## Q10 : What Are Cookies?
-- Client Side Storage 
-- User ke Web Browser (Client machine) mein ek chhoti text file ke roop main store hoti hai (max size ~ 4KB).
-- Kaise Kaam Karti hai ?
    -- Server HTTP response main **Set-Cookie: session_id=xyz987** bhejta hai.
    -- Browser ise save kar leta hai , aur uske baad us website ke har ek HTTP request ke saath automatically **Cookie: session_id=ayz987** header mein wapas bhejta hai.
-- Security & Lifespan :  Kyunki yeh user ke device par hoti hai, user ise dekh, edit, ya delete kar sakta hai (isliye sensitive password kabhi cookie mein seedha nahi rakhte). Iski expiry set ki ja sakti hai (days/months).
-- Example : Tumhari Kalai par Bandha Entry Wristband / Token Number (Band #505):
    - Jab tum ticket counter par apna ID card dikha kar entry lete ho, toh guard tumhare haath par ek chhota sa paper wristband (Band #505) baandh deta hai.
    - Yeh wristband tumhare paas (Client side) rehta hai. Ab jab bhi tum kisi ride par jaoge, tumhe baar-baar apna Aadhaar card dikhane ki zaroorat nahi—bas apna wristband dikhao aur entry mil jayegi!

## Q11 : What are Session 
-- Server Side Storage
-- Web Server ki memory (RAM), database, ya Redis cache mein store hota hai.
-- Kaise Kaam Karta ha 
    - Jab user login karta hai, toh server ek unique random Session ID banata hai aur us ID ke against user ka saara data (User ID, Role, Cart items, Permissions) server par save kar leta hai.
    - Phir sirf woh Session ID ek cookie ke zariye browser ko bhej diya jata hai.
-- Security And LifeSpan : Yeh bahut secure hota hai kyunki client ko asli data nahi milta, sirf ek random reference ID milti hai. Jaise hi user Logout karta hai ya browser close/timeout hota hai, server par session destroy ho jata hai.
-- Example : Hotel/Park ke Computer Register mein Likha Tumhara Poora Record
    - Park ke main computer (Server side) mein Band #505 ke saamne tumhari poori details save hain: "Naam: Amit, VIP Package: Yes, Wallet Balance: ₹2,000, Entry Time: 10 AM".
    - Tumhe sirf ek chhota sa number (Band #505) diya gaya hai taaki koi tumhare haath ka band badal kar apna wallet balance ₹2,000 se ₹50,000 na kar le—asli sensitive data server ke andar safe rehta hai!

## Q12 : What is JWT ? 
-- JWT ka full form JSON Web Token hai.
-- JWT ek compact aur URL-safe token format hai jo Client aur Server ke beech information securely transfer karne ke liye use hota hai.
-- JWT Authentication mein user successfully login karta hai, toh server ek JWT Token generate karke client ko send karta hai.
-- Client is token ko future requests ke saath server ko send karta hai.
-- Server token verify karke identify karta hai ki request authenticated user ki taraf se aayi hai ya nahi.
-- JWT commonly authentication aur authorization workflows mein use hota hai.
-- In Short: JWT ek token-based authentication mechanism hai jisme server user ko authenticate karne ke baad ek token issue karta hai, aur client future requests mein us token ko send karta hai.
1. Header (Metadata)
    - Batata hai ki token ka type JWT hai aur signing ke liye kaunsa algorithm use hua hai (e.g., HS256 ya RS256).
2. Payload (Claims / User Data):
    - Isme user ki details hoti hain (e.g., userId: 101, role: "admin", exp: 1735689600).
    - Important Security Rule: Payload sirf Base64Url Encoded hota hai, Encrypted nahi! Koi bhi ise decode karke padh sakta hai, isliye JWT payload mein kabhi bhi password ya credit card number nahi rakhte.
3. Signature (Tamper-Proof Lock):
    - Server Header + Payload ko apne ek Secret Key ke saath hash karke Signature banata hai. Agar hacker payload mein role: "user" ko badal kar "admin" kar de, toh signature toot jayega aur server request reject kar dega.

## Q13 : Why Need JWT ?
-- Purane Session-based login system mein server ko har logged-in user ka record apni memory (RAM/Database) mein sambhal kar rakhna padta tha.
-- Agar ek saath 10 lakh users login kar lein, toh server ki memory full ho jati hai aur multiple servers ke beech session share karna mushkil ho jata hai.
-- JWT (JSON Web Token) ek aisa Stateless (bina server memory kharch kiye) digital pass hai jisme user ki saari zaroori pehchan likhi hoti hai aur uspar server ki ek secret digital mohar (signature) lagi hoti hai—taaki server ko database check kiye bina hi pata chal jaye ki user asli hai!
-- Example : Socho tum kisi VIP Concert ya Airport mein ja rahe ho:
    - Purana Session System: Security guard ke paas ek mota register hai. Tum apna token number dete ho, guard har baar register khol kar tumhara naam check karta hai tab entry deta hai (Bahut time aur mehnat lagti hai!).
    - JWT System = Hologram Stamp Wala VIP Boarding Pass:
        - Jab tum ticket counter (Login) par apna ID card dikhate ho, toh officer tumhe ek printed VIP Pass deta hai jisme likha hai: "Naam: Amit | Seat: VIP-1 | Valid Till: 10 PM", aur neeche officer apna unique secret digital signature (stamp) laga deta hai.
        - Ab jab tum concert ke kisi bhi gate par jaoge, toh guard ko koi register check karne ki zaroorat nahi! Wo bas pass par laga Signature verify karega. Agar kisi ne pen se Seat: Normal ko kaat kar VIP-1 likhne ki koshish ki, toh signature match nahi hoga aur guard turant pakad lega ki pass nakli hai!

## Q14 : JWT Authentication Kaise Kaam Karta Hai? (Step-by-Step Flow):
-- Imagine karo tum ek restaurant ki website par login karte ho, jahan tum food order kar sakte ho.
-- Yahan : 
    - Customer = User
    - Restaurant Website = Client (Browser)
    - Restaurant Server = Backend Server
    - Entry Pass = JWT Token
-- Ab samajhte hain complete flow:
Step 1: User Login (Client → Server)
    - Sabse pehle user website par login karta hai.
    - User apna Email/Username aur Password enter karta hai.
    - Browser ye credentials HTTP POST Request ke through server ko send karta hai.
    - Ye request HTTPS ke through send honi chahiye taaki credentials encrypted rahen.
    Example : 
    POST /login HTTP/1.1
    Host: restaurant.com
    Content-Type: application/json

    {
        "email": "user@gmail.com",
        "password": "mypassword123"
    }
Step 2 : Server Validates User Credentials
    - Jab server ko login request receive hoti hai, toh server database mein user ko search karta hai.
    - Agar user exist karta hai, toh server provided password ko database mein stored password hash ke saath verify karta hai.
    - Password verification ke liye bcrypt ya Argon2 jaise password hashing algorithms use kiye ja sakte hain.
    - Agar credentials valid hain, toh user successfully authenticate ho jata hai.
    - Agar credentials invalid hain, toh server 401 Unauthorized response return karta hai.
Step 3 : Server Generates JWT Token
    - User successfully authenticate hone ke baad server ek JWT Token generate karta hai.
    - Is token mein user se related information store hoti hai, jise Payload (Claims) kehte hain.
    - Example: User ID, Role, Issued At Time aur Expiration Time.
    - Server token ko apne Secret Key (Symmetric Algorithm) ya Private Key (Asymmetric Algorithm) se sign karta hai.
    - Is signing process ki wajah se server future mein verify kar sakta hai ki token genuine hai aur uske contents modify nahi hue hain.
    Example JWT Payload:
    {
        "userId": 101,   -> User ki Unique ID 
        "role": "customer", -> User ka Role 
        "iat": 1796380800, -> Token kab Issue hua
        "exp": 1796384400   -> Token kab Expire.
    }
Step 4 : Server Sends JWT to Client
    - JWT generate hone ke baad server token ko HTTP Response ke through client ko send karta hai.
    - Client token receive karta hai aur future requests ke liye securely store karta hai.
    - Commonly JWT ko HttpOnly, Secure aur appropriate SameSite attributes wale Cookie mein store kiya ja sakta hai.
    Example : 
        HTTP/1.1 200 OK
        Content-Type: application/json

        {
            "message": "Login Successful",
            "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
        }
Step 5 : Client Sends JWT with Future Requests
    - Ab jab bhi user koi protected resource access karna chahta hai, toh client apni request ke saath JWT Token send karta hai.
    - Usually JWT ko HTTP Request ke Authorization Header mein send kiya jata hai.
    - Iske liye commonly Bearer authentication scheme use hoti hai.
    - Example Request
        GET /profile HTTP/1.1
        Host: resturant.com
        Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Step 6: Server Verifies JWT Token
    - Jab server ko JWT Token receive hota hai, toh server token ki verification karta hai.
    - Server verify karta hai:
        1. Token ka signature valid hai ya nahi.
        2. Token expire toh nahi ho gaya
        3. Token expected issuer aur audience ke liye hai ya nahi, agar ye claims configured hain.
        4. Token ka algorithm expected algorithm se match karta hai ya nahi.
    - Agar token valid hai, toh server token ke payload se user ki information extract karta hai.
    - Uske baad server check karta hai ki user requested resource access karne ke liye authorized hai ya nahi.
    - Agar token invalid hai, toh server generally 401 Unauthorized return karta hai.
    - Agar user authenticated hai lekin uske paas required permission nahi hai, toh 403 Forbidden return kiya ja sakta hai.
Step 7 : Server Sends Protected Resource (Response)
    - Agar JWT valid hai aur user authorized hai, toh server requested resource access karne deta hai.
    - Server database se required information retrieve karta hai.
    - Finally, server client ko successful HTTP Response send karta hai.
    - Example :
       HTTP/1.1 200 OK
       Content-Type: application/json

       {
            "userId": 101,
            "name": "Rahul",
            "email": "user@gmail.com",
            "role": "customer"
        }

## Q15 : What is CORS ?
-- CORS = Cross-Origin Resource Sharing
-- CORS browser ka security system hai jo check karta hai ki ek website ko doosre server se data access karne ki permission hai ya nahi.
-- Example
    - Imagine karo tum ek E-commerce application bana rahe ho.
    - Frontend: React application
    - Backend: C# ASP.NET Core Web API
    - Ab frontend backend ko request bhejta hai :   
        fetch("https://localhost:5000/api/products");
    - Browser check karega:
        "Kya localhost:3000 ko localhost:5000 se data access karne ki permission hai?"
    - Agar permission nahi hai, toh browser CORS error dega.

## Q14 : Where do we configure CORS in ASP.NET Core?
-- We configuare CORS in Program.cs using :
    - AddCors() – To define CORS policies.
    - UseCors() – To enable CORS middleware.

## Q15 : Can we solve CORS from frontend?
-- No. CORS permissions must be provided by the server. The browser enforces those permissions.

## Q16 : Browsers CORS Kyun Enforce Karte Hain? 
-- Imagine karo tumhara ek bank account hai, aur tumne apni banking website open kar rakhi hai.
-- Tum bank ki website par login ho: "https://mybank.com"
-- Ab imagine karo: Tum ek unknown website open karte ho:
    https://hackersite.com
-- Ye website background mein tumhare bank ko request bhejne ki koshish karti hai.
-- Example : POST https://mybank.com/transfer
    - Request ka purpose hai tumhare bank account se kisi doosre account mein money transfer karna.
-- Problem Kya Ho Sakti Hai ?
    - Browser ke paas tumhare bank ke login cookies ho sakte hain.
    - Agar browser bina security check ke har website ko bank ka response read karne de, toh malicious website tumhare private bank data ko access karne ki koshish kar sakti hai.
-- CORS kya karta hai?
    -- CORS browser ka security guard hai.
    -- Jaise bank ka security guard check karta hai ki kaun bank ke andar aa sakta hai, waise hi browser check karta hai ki kaunsi website doosre server ka response read kar sakti hai.
        - Trusted website → Permission mil sakti hai.
        - Untrusted website → Response access karne se browser rok sakta hai.

## Q17 : What is the Same-Origin Policy?
-- Jab tum ek hi browser mein ek saath kai tabs khol kar rakhte ho—maan lo ek tab mein tumhara Bank Account khula hai aur doosre tab mein tum kisi anjani website (ya blog) par click kar dete ho
-- toh browser ko yeh pakka karna hota hai ki anjani website ka code chupke se tumhare Bank wale tab ka data na padh le
-- Isi security deewar ko Same-Origin Policy (SOP) kehte hain

## Q18 : What is  HTTP/1.1?
-- Was Introduced in 1997
-- Text Based ha And Sequential ha.
-- Transport Protocol: TCP.
-- Kaam karne ka tarika: Yeh Plain Text format use karta hai. Ek TCP connection par ek waqt mein sirf ek request-response hi chal sakta hai (Pipelining mein HTTP Head-of-Line Blocking hoti thi).
-- Workaround: Browsers ek hi domain ke liye 6 parallel TCP connections kholte the (jisse bahut zyada CPU/RAM waste hoti thi) aur har baar heavy text headers repeat hote the.

## Q19 : HTTP/2 :
-- Was introduced in 2015 
-- Binary Framing & Multiplexing over TCP
-- Transport Protocol: TCP (usually with TLS/HTTPS).
-- Major Upgrades:
    - Binary Protocol: Text ke bajay 0 aur 1 (Binary frames) mein data bhejta hai—fast aur error-free parsing.
    - Multiplexing: Ek hi single TCP connection par multiple streams (requests & responses) parallel mein bhej sakta hai—6 alag connections kholne ki zaroorat khatam!
    - HPACK Header Compression: Baar-baar repeat hone wale headers ko compress karke bandwidth bachata hai.
-- Limitation: Kyunki neeche abhi bhi TCP hai, agar 1 TCP packet loss ho jaye toh saari parallel HTTP/2 streams freeze ho jati hain (TCP Head-of-Line Blocking).

## Q20 : HTTP/3 ?
-- 2022
-- QUIC Protocol over UDP
-- Transport Protocol: QUIC (built on top of UDP), jisme TLS 1.3 encryption andar hi built-in hoti hai.
-- Major Upgrades:
    -- Zero TCP Head-of-Line Blocking: QUIC mein har stream independent hoti hai. Ek stream ka packet loss baaki streams ko block nahi karta.
    -- Faster Connection Setup (0-RTT / 1-RTT): TCP + TLS ke alag-alag handshakes (2–3 round trips) ke bajay QUIC ek hi step mein connection aur encryption dono setup kar leta hai.
    -- Connection Migration: Agar tum ghar ke Wi-Fi se nikal kar Mobile 5G par switch hote ho, toh IP badalne par bhi tumhara download ya video call nahi tootti—kyunki QUIC IP ke bajay ek unique Connection ID use karta hai!

# 6. DNS 
## 1. What is DNS ?
-- DNS stands for Domain Name System.
-- DNS internet ki phone directory ki tarah hota hai.
-- Jaise tum apne mobile mein kisi person ka naam save karte ho, aur phone uska number find kar leta hai.
-- Waise hi DNS website ke naam ko uske IP address mein convert karta hai.
-- Example : www.google.com  ==> 142.250.x.x (illustrative IP)

## 2. why do we need it?
-- Imagine karo agar DNS nahi hota.
-- Tumhe har website ka IP address yaad rakhna padta
-- Bahut difficult hota, right?
-- DNS ki wajah se humein IP addresses yaad nahi rakhne padte. Hum easy domain names use kar sakte hain.
-- DNS = Human-friendly name → Machine-friendly IP address.

## 3. How to Get Ip Address of a WebSite In C# ?
-- IPHostEntry entry = Dns.GetHostEntry("WebSite.com");

## 4. Explain the complete DNS Resolution Process.
- Step 1 : Browser and Operating System check
    -- Tum browser mein enter karte ho: https://www.mybank.com
    -- Browser aur operating system check karte hain ki is domain ka IP address already available hai ya nahi.
    -- Common Places To Check :
        - Browser DNS Cache
        - Operating System DNS cache
        - Hosts file
    -- Agar IP address mil gaya: DNS resolution ke further steps ki zaroorat nahi ho sakti.
    -- Agar nahi mila: Request DNS resolver ko bheji jaati hai.
    **InShort : check Own or opearting system cache , if not avilable pass to DNS Recursive Resolver**

- Step 2 : DNS Recursive Resolver
    -- Ab request DNS Recursive Resolver ke paas jaati hai.
    -- Example : 
        Google DNS : 8.8.8.8
        Cloudfare DNS : 1.1.1.1
    -- Resolver ka kaam hai domain ka IP address find karna.
    -- Sabse pehle resolver apna DNS cache check karta hai.
    -- Agar cache mein IP available hai aur TTL expire nahi hua, toh wahi IP return kar deta hai.
    -- Otherwise, resolver DNS hierarchy se answer find karta hai.
    **InShort : Check Own Cache , If Not Found Go To Root DNS Server**

- Step 3: Root DNS Server
    -- Agar resolver ko IP nahi milta, toh woh Root DNS Server se query karta hai.
    -- Resolver poochta hai: "www.mybank.com ka IP address kahan milega?"
    -- Root server directly IP address nahi deta.
    -- Woh batata hai: "Is domain ka extension .com hai. Tum .com TLD DNS servers se contact karo."
    **InShort : This Provide The Extention ".com , .org" And Tell DNS Resolvr To Connect with TLD DNS Server**

- Step 4 : TLD DNS Server
    -- TLD stands for Top-Level Domain.
    -- Example : .com , .org , .in , .net
    -- Ab resolver .com TLD DNS Server ko query karta hai.
    -- TLD server check karta hai ki mybank.com ka authoritative DNS server kaunsa hai.
    -- Woh resolver ko authoritative name server ki information deta hai.
    **InShort : Provide the Authorized DNS Server For Website**

- Step 5 : Authoritative DNS Server
    -- Finally resolver authoritative DNS server ke paas pahunchta hai.
    -- Ye server domain ke actual DNS records maintain karta hai.
    -- Resolver poochta hai : "What is the A record for www.mybank.com?"
    -- Authoritative server response deta hai:
        www.mybank.com

        Type: A
        IP: 203.0.113.10
        TTL: 3600 seconds
    -- Ab resolver IP address ko cache karta hai aur client ko return kar deta hai.
    **InShort : Resolve the DNS name And Provide With Ip and TTL Time**

- Step 6 : Browser connects to the server
    -- Ab browser ke paas IP address aa gaya.
    -- Browser us IP address se connection establish karta hai.
    -- Agar HTTPS hai, toh aage TCP connection aur TLS handshake jaise steps hote hain.
    -- Finally browser HTTP request bhejta hai aur bank website ka response receive karta hai.

## 5. What are Recursive and Iterative DNS Queries?
-- Resursive DNS Query : Client resolver se kehta hai: "Mujhe final IP address chahiye. Tum poora process complete karke do."

-- Iterative Query: Resolver DNS servers se kehta hai: "Agar tumhare paas answer nahi hai, toh mujhe next DNS server ka address bata do."

## 6. What are Root, TLD and Authoritative DNS Servers?
- Root DNS Server : This Provide The Extention ".com , .org" And Tell DNS Resolvr To Connect with TLD DNS Server.

- TLD DNS Server : Provide the Authorized DNS Server For Website

- Authoritative DNS Servers : This Provide the Actual Ip Address To DNS Recursive Resolver

## 7. What is DNS Caching and TTL?
-- Imagine tumne ek baar www.mybank.com ka IP address find kar liya.
-- Agar tum dobara same website open karte ho, toh har baar Root, TLD aur Authoritative DNS servers ko query karne ki zaroorat nahi hoti.
-- DNS result cache mein store ho sakta hai.
-- TTL = Time To Live
-- TTL batata hai ki DNS record kitne time tak cache mein valid reh sakta hai.
-- Example
     Domain: www.mybank.com
    IP: 203.0.113.10
    TTL: 3600 seconds (1 Hour)

## 8. What are A, AAAA, CNAME and MX Records?
- A Record – Domain to IPv4 Address - Ye domain name ko IPv4 address se map karta hai.
- AAAA Record – Domain to IPv6 Address - Ye domain name ko IPv6 address se map karta hai.
- CNAME Record – Domain to Another Domain - CNAME ek domain name ko doosre domain name ka alias banata hai.
- MX Record – Mail Exchange Record - MX Record batata hai ki kisi domain ke emails receive karne ke liye kaunsa mail server responsible hai.

## 9. What happens when DNS resolution fails?
When DNS resolution fails, the client cannot resolve the domain name into an IP address. Therefore, it cannot establish a new connection to the destination server using that hostname. Common reasons include DNS server unavailability, incorrect domain names, network issues, and DNS configuration problems. In C#, we handle these failures using exception handling, controlled retries, logging, and monitoring.

## 10. Why does DNS use UDP? Can DNS use TCP?
DNS primarily uses **UDP (port 53)** because DNS queries and responses are usually small, and UDP has low overhead.

### Why does DNS use UDP?
1. UDP is connectionless; it does not require a TCP three-way handshake.
2. It has a smaller header (8 bytes), so overhead is low.
3. DNS queries and responses are generally small.
4. It provides faster communication for typical DNS lookups.

**Example:** When we access `www.google.com`, our system sends a DNS query to resolve the domain into an IP address. UDP allows this request-response communication without establishing a TCP connection first.

### Can DNS use TCP?
Yes. DNS can also use TCP on port 53.

TCP is used in situations such as:
1. **Large DNS responses:** If a UDP response is truncated, the client may retry using TCP.
2. **Zone transfers:** DNS servers use TCP to transfer DNS zone data.
3. **Reliable data transfer:** TCP provides ordered and reliable delivery.

### UDP vs TCP in DNS

| UDP | TCP |
|---|---|
| Connectionless | Connection-oriented |
| Low overhead | Higher overhead |
| Usually used for normal DNS queries | Used for zone transfers and large responses |
| No delivery guarantee | Reliable delivery |

### Interview-ready answer

DNS primarily uses UDP because most DNS queries and responses are small, and UDP provides low overhead without requiring a connection setup. However, DNS can also use TCP, especially for zone transfers and when a DNS response is too large or gets truncated over UDP.

**Important:** DNS uses both UDP and TCP, generally on port 53.

# 7. Network Security
## Q1 : What is Encryption ?
-- Internet pe Koi bi bheja jua message Jasa OTP , Password , Whatsapp message .
-- Hum nahi chata koi vo data bich pe padh saka.
-- Tho data hacker se bachna ka liya secret code (Ciphertext) mein badla jata hai—ise Encryption kehte hain.
-- Types : Symmetric And Asymmetric.

## Q2 : What is Symmetric Encryption ?
-- Symmetric Encryption (Single Shared key) : 
    - Mechanism: Sender aur Receiver dono ke paas ek hi Secret Key hoti hai. Sender Plaintext + Secret Key se data encrypt karta hai, aur Receiver Ciphertext + Same Secret Key se decrypt karta hai.
    - Speed & Efficiency: Yeh mathematical calculations mein bahut lightweight hoti hai—isliye 100x se 1000x faster hoti hai aur bade files, video streams, ya poora HTTPS web traffic encrypt karne ke liye use hoti hai.
    - Famous Algorithms: AES (Advanced Encryption Standard - AES-128, AES-256), ChaCha20, DES (purana).
    - Main Challenge: Key Exchange Problem — internet par pehli baar dono parties ke beech wo single secret key safely kaise share ki jaye?

## Q3 : What is Asymmetric Encryption ?
-- Asymmetric Encryption (Public Key + Private Key Pair):
    - Mechanism: Isme mathematically linked 2 keys ka pair banta hai:
        - Public Key : Duniya mein kisi ke saath bhi openly share ki ja sakti hai (e.g., website ke SSL Certificate mein hoti hai).
        - Private Key: Server ya owner apne paas strictly secret rakhta hai—kabhi internet par nahi bhejta.
        - Rule: Jo data Public Key se encrypt hota hai, wo sirf Private Key se decrypt ho sakta hai (aur Digital Signatures mein iska ulta hota hai!).
    - Speed & Efficiency: Isme bade prime numbers aur complex math (RSA/Elliptic Curve) lagti hai, isliye yeh bahut slow aur CPU-heavy hoti hai.
    - Famous Algorithms: RSA, ECC (Elliptic Curve Cryptography), Diffie-Hellman (ECDHE).

## Q4 : Difference In Encryption And Hashing ?
-- Encryption (Confidentiality — Two-Way Reversible Process) :
    - Kaise kaam karta hai? Plaintext data ko ek Encryption Algorithm (e.g., AES, RSA) aur ek Key ki madad se unreadable Ciphertext mein badla jata hai. Sahi Decryption Key hone par use wapas original Plaintext mein recover kiya ja sakta hai.
    - Goal: Data Confidentiality (Data in transit aur data at rest ko chori hone se bachana).
    - Use Cases: HTTPS/TLS traffic, WhatsApp end-to-end encrypted messages, VPN tunnels, aur cloud disk encryption.

-- Hashing (Integrity & Password Verification — One-Way Irreversible Process):
    - Kaise kaam karta hai? Kisi bhi size ke input data (ek word ya 10 GB ki movie file) ko ek Cryptographic Hash Function (e.g., SHA-256, bcrypt, Argon2) se guzara jata hai, jo ek fixed-length unique string (Hash Digest) banata hai.
    - Key Properties:
        - One-Way (Irreversible): Hash se original input kabhi wapas nahi nikala ja sakta (koi decryption key nahi hoti).
        - Deterministic: Same input hamesha exact same hash output dega.
    - Goal: Data Integrity (file tampering check karna) aur Secure Password Storage (Salted Hashing ke saath).

## Q5 : What is SSL and TSL ?
-- Defination
    - Jab tum kisi website par HTTPS aur browser mein Padlock 🔒 icon dekhte ho,
    - toh tumhara data ek secure tunnel ke andar encrypt hokar jata hai.
    - Is security system ka purana naam SSL (Secure Sockets Layer) tha, aur jab isme purani galtiyan aur security holes mile, toh scientists ne ise upgrade karke ek naya, super-strong naam aur version banaya jise TLS (Transport Layer Security) kehte hain.

-- SSL 
    - Secure Sockets Layers
    - Legacy & Deprecated
    - History : Netscape ne 1990s mein develop kiya(SSL 1.0 kabhi releae nahi hua , SSL 2.0 1995 mein aur SSL 3.0 1996 mein aaya).
    - Status Today : 100% Deprecated (Banned) by IETF (Internet Engineering Task Force). Isme serious cryptographic vulnerabilities thin (jaise POODLE, DROWN, aur weak RC4/MD5 ciphers), isliye modern browsers aur servers SSL ko completely block karte hain.

-- TLS
    - Transport Layer Security
    - Modern Standard
    - History: 1999 mein IETF ne SSL 3.0 ko upgrade karke standard banaya aur iska naam TLS 1.0 rakha (yani TLS 1.0 basically SSL 3.1 tha). Uske baad TLS 1.1 (2006), TLS 1.2 (2008), aur TLS 1.3 (2018) aaye.
    - Status Today: Aaj ke internet par sirf TLS 1.2 aur TLS 1.3 hi active aur secure maane jaate hain (TLS 1.0 aur 1.1 bhi 2020–2021 mein retire ho chuke hain).

-- TLS Mein SSL Ke Muqable Kya Bade Upgrades Hue?
    - Faster Handshake (TLS 1.3): Purane SSL aur TLS 1.2 mein handshake ke liye 2 Round-Trips (2-RTT) lagte the; modern TLS 1.3 ne ise sirf 1-RTT (aur repeat visits par 0-RTT) kar diya hai, jisse HTTPS websites bahut fast khulti hain.
    - Stronger Cipher Suites: TLS ne purane kamzor algorithms (MD5, SHA-1, RC4, static RSA key exchange) ko hata kar modern AEAD ciphers (AES-GCM, ChaCha20-Poly1305) aur Perfect Forward Secrecy (ECDHE) ko mandatory kar diya.
    - Better Message Authentication: SSL mein purana MAC (Message Authentication Code) use hota tha, jabki TLS modern HMAC use karta hai taaki data tampering bilkul na ho sake.

## Q6 : What is a Digital Certificate ?
-- Jab tum kisi website (jaise sbi.co.in ya amazon.in) par apna password ya card number daalte ho, toh sirf encryption kaafi nahi hai—tumhe yeh bhi 100% pakka karna padta hai ki saamne wala server asli SBI hi hai, koi hacker nakli website bana kar tumhari chabi toh nahi le raha! Is identity ko verify karne ke liye website ke paas ek digital ID card hota hai jise Digital Certificate (SSL/TLS Certificate) kehte hain, aur jis bharosemand sanstha ne us par apni sarkari mohar lagayi hoti hai use Certificate Authority (CA) kehte hain.
-- Yeh ek cryptographically signed electronic file hoti hai jo kisi website ki public key ko uske asli Domain Name / Organization ke saath bind (jodti) hai.
-- Iske andar kya-kya hota hai?
    - Subject / Domain Name: Kis website ke liye hai (e.g., *.google.com).
    - Subject's Public Key: Website ki Public Key (taaki browser TLS handshake mein encrypted session key bhej sake).
    - Issuer: Kis CA ne is certificate ko issue kiya hai.
    - Validity Period: Issue date aur Expiry date.
    - CA's Digital Signature: Sabse zaroori hissa—CA ne apni Private Key se is certificate ke hash ko sign kiya hota hai taaki koi isme badlav na kar sake.

## Q7 : What is a Certificate Authority (CA — The Trusted Third Party)?
-- Kaam: CA ek globally trusted organization hoti hai (jaise DigiCert, Let's Encrypt, GlobalSign, Sectigo) jo certificate issue karne se pehle verify karti hai ki apply karne wala insaan waqai us domain ka malik hai (via DNS record ya HTTP file challenge).
-- Browser Kaise Verify Karta Hai? (Chain of Trust):
    - Tumhare Operating System (Windows/macOS/Android) aur Web Browser (Chrome/Safari) ke andar pehle se hi duniya ki top trusted Root CAs ke Public Keys (Root Store) installed hote hain.
    - Jab website apna certificate bhejti hai, toh browser apne Root Store mein maujood CA ki Public Key se us certificate ka Digital Signature verify karta hai.
    - Agar signature valid hai, domain name match karta hai, aur certificate expire nahi hua hai—toh browser URL bar mein Padlock 🔒 icon dikha deta hai! (Agar match nahi hua, toh "Your connection is not private" ka red warning screen aa jata hai).

## Q8 : What is a Man-in-the-Middle Attack?
-- Jab tum apne phone ya laptop se internet par koi message, password, ya bank detail bhejte ho, toh wo data hawa (Wi-Fi signals) aur kai cables/routers se hokar server tak pahunchta hai. 
-- Agar is raaste ke beech mein koi hacker chupke se baith jaye aur tumhare aur server ke beech jaane wale har message ko chori se padhe ya badal de (aur tumhe aur server ko lage ki tum dono seedha ek-doosre se baat kar rahe ho), toh is cyber attack ko Man-in-the-Middle (MitM) Attack kehte hain.
-- MitM Attack Kya Hai?
    "Man-in-the-Middle (MitM) ek eavesdropping aur tampering attack hai jisme attacker khud ko Client (User) aur Server (Website/Router) ke beech position kar leta hai—data ko intercept karne, padhne (sniffing), ya modify karne ke liye."

## Q9 : Hackers Beech Mein Kaise Ghuste Hain? (Common MitM Techniques):
-- Unsecured Public Wi-Fi / Evil Twin Attack:
    "Hacker railway station ya cafe mein "Free_Airport_WiFi" naam ka nakli hotspot bana leta hai. Jaise hi tum connect hote ho, tumhara poora internet traffic hacker ke laptop se hokar guzarta hai!"

-- ARP Spoofing / Poisoning (Local Network):
    "Local Wi-Fi par hacker fake ARP messages bhej kar tumhare laptop ko bolta hai "Main hi Wi-Fi Router hoon" aur Router ko bolta hai "Main hi tumhara laptop hoon"."

-- DNS Spoofing / Cache Poisoning:
    "Hacker DNS record badal kar sbi.co.in ko apne fake server ke IP par redirect kar deta hai."

-- SSL Stripping (HTTPS Downgrade):  
    "Agar website par HSTS enabled nahi hai, toh hacker user ke connection ko HTTPS se force karke plain-text HTTP par le aata hai taaki password saaf padh sake."

## Q10 : MitM Attack Se Kaise Bacha Jata Hai? (Defense Mechanisms):
-- HTTPS with TLS 1.2 / 1.3:
    "End-to-end encryption ki wajah se hacker agar packet pakad bhi le, toh use sirf unreadable gibberish dikhega (aur Certificate Authority signature check nakli website ko pakad lega)."

-- HSTS (HTTP Strict Transport Security):
    "Browser ko force karta hai ki wo sirf aur sirf HTTPS par hi connect kare—SSL Stripping attack ko rokta hai."

-- VPN (Virtual Private Network): 
    "Public Wi-Fi par bhi tumhare device se VPN server tak ek encrypted tunnel bana deta hai."

-- DNSSEC & Certificate Pinning:
    "Fake DNS responses aur fake certificates ko block karta hai."

## Q11 : Explain DDos Attack ?
-- Purpose : 
    - Jab koi website ya online service (jaise bank, e-commerce app, ya gaming server) chalti hai, toh uske server ki ek fixed capacity hoti hai—jaise ek second mein 10,000 users ko handle karna.
    - Agar koi attacker jaan-boojh kar ek hi samay par laakhon-karodon fake requests us server par bhej de, toh server ki capacity full ho jati hai aur asli (genuine) users us website ko open hi nahi kar paate. Isi cyber attack ko DDoS (Distributed Denial of Service) Attack kehte hain.

-- Example : 
    -- Socho ek Famous Restaurant (Web Server) hai jisme sirf 10 tables hain aur 1 counter hai:
    -- DoS (Denial of Service — Ek Akela Shararti Insaan):
        - Ek akela banda counter par khada hokar baar-baar nakli orders bolta rehta hai ("100 pizza likho... nahi cancel karo... 200 burger likho..."), 
        - jisse cashier itna busy ho jata hai ki peeche khade asli customers order hi nahi de paate! 
        - (Lekin restaurant guard us 1 bande ko pakad kar bahar nikal sakta hai—yani 1 IP block karna aasan hai).
    -- DDos  (Distributed Denial of Service — 50,000 Bhaade ki Bheed / Botnet):
        - Ab dushman ne poore shehar se 50,000 nakli customers bhej diye jo ek hi second mein restaurant ke gate, phone lines, aur tables par bheed laga kar khade ho gaye (bina kuch kharide)!
        - Ab guard ko samajh hi nahi aa raha ki in 50,000 logon mein se asli customer kaun hai aur nakli bheed kaun hai—aur poora restaurant thapp (crash) ho gaya!

## Q12 : DDoS Kaise Kiya Jata Hai? (Botnet Architecture) ?
-- Attacker pehle malware ke zariye duniya bhar ke laakhon computers, routers, CCTV cameras, aur IoT devices ko hack karke apne control mein le leta hai—is army ko Botnet (Zombies) kehte hain.
-- Phir attacker ek command bhejta hai, aur wo saare lakhon devices ek saath target server par traffic ki baadh (flood) chhod dete hain. Kyunki traffic hazaaron alag-alag IP addresses se aata hai, isliye sirf ek IP block karke ise roka nahi ja sakta!

# 8. Routing_Switching_NAT
## Q1 : What is Routing? 
Concept : 
   - Jab tum Jammu mein baithe apne laptop se kisi Mumbai ya USA ke server ko data bhejte ho, toh tumhara data seedha ek lambi taar se wahan nahi jaata
   - balki beech mein 15–20 alag-alag networks aur intersections se hokar guzarta hai. 
   - Har intersection par ek intelligent device khada hota hai jise Router kehte hain, jo decide karta hai ki is data packet ko manzil tak pahunchane ke liye kaunsa rasta (path) sabse best aur fastest hai.
   - Isi rasta chunne aur data aage bhejne ke process ko Routing kehte hain.

Defination : 
    - Routing ek Network Layer (Layer 3) Process hai jisme Routers alag - alag IP networks ko aapas mein jodte hain.
    - Routing Algorithms/ Protocols Jaise OSPF , BGP , RIP ke use karke source se destination tak optimal Path calcaute karte hain.

## Q2 : Router Packet Ko Step-by-Step Kaise Forward Karta Hai? 
-- Total 5 Steps Hota ha 
-- Step 1 — Layer 2 Header Strip & Checksum Verify:
    - Router incoming Ethernet frame ke MAC header hatata hai .
    - packet ke IP header ka Checksum check karta hai ki data corrupt toh nai hua,

-- Step 2 — Destination IP Address Read:
    - Router IP header ke andar se Destination IP Address (e.g., 142.250.190.46) padhta hai.

-- Step 3 - Routing Table Lookup (Longest Prefix Match):
    - Router apni memory mein maujood Routing Table check karta hai ki is Destination IP ke liye kaunsa network subnet sabse exact match karta hai (Longest Prefix Match rule).
    - Isse use Next-Hop IP Address aur Outgoing Interface mil jata hai. (Agar koi route match nahi hota, toh packet Default Gateway (0.0.0.0/0) par bhej diya jata hai, ya drop karke ICMP Destination Unreachable bheja jata hai).

-- Step 4 - Decrement TTL (Time-To-Live): 
    - Router IP header ki TTL value ko 1 se kam karta hai (TTL = TTL - 1). Agar TTL == 0 ho jaye, toh infinite network loop rokne ke liye packet drop kar diya jata hai!

-- Step 5 — Layer 2 Re-Encapsulation (ARP Lookup) & Forward: 
    - Next-Hop Router ka MAC Address dhoondhne ke liye router apna ARP Table check karta hai, ek naya Ethernet Frame (New Source & Dest MAC) lagata hai, aur packet ko outgoing port se aage bhej deta hai!

## Q3 : What is ARP ?
-- Concept :
    - Jab tumhare laptop ko apne hi Wi-Fi network par kisi doosre computer ya router ko data bhejna hota hai,
    - toh uske paas saamne wale ka IP Address (jaise 192.168.1.1) toh hota hai—lekin local network (LAN/Wi-Fi) ki cables aur switches IP address nahi samajhte
    - unhe device ka Physical Hardware Address (MAC Address) chahiye hota hai! Isliye IP address se us device ka asli MAC address pata lagane ke liye ek protocol kaam karta hai jise ARP (Address Resolution Protocol) kehte hain.

-- Defination :
    - ARP Means Address Resolution Protocol.
    - fundamental network protocol hai jo ek 32-bit IPv4 Address ko uske corresponding 48-bit Physical MAC Address mein resolve karta hai (within the same Local Area Network / Subnet).
    - Yeh OSI Layer 2 aur Layer 3 ke beech bridge ka kaam karta hai (IPv6 mein ARP ki jagah NDP — Neighbor Discovery Protocol use hota hai).

## Q4 : ARP Kaise Kaam Karta Hai?
Concept : 
    -- Maan lo Host A (192.168.1.10) ko Host B (192.168.1.20) ko packet bhejna hai:
    -- Step 1  — Check Local ARP Cache:
        - Host A sabse pehle apne OS ki ARP Table / Cache (arp -a command) check karta hai ki kya 192.168.1.20 ka MAC address pehle se saved hai.
        - Agar mil gaya -> seedha frame bhej deta hai!
    -- Step 2 - ARP Request (Broadcast — FF:FF:FF:FF:FF:FF):
        - Cache miss hone par Host A ek ARP Request packet banata hai: "Who has 192.168.1.20? Tell 192.168.1.10 (MAC: AA:AA...)."
        - Kyunki Host B ka MAC address nahi pata, isliye Layer 2 frame ka Destination MAC FF:FF:FF:FF:FF:FF (Layer 2 Broadcast) rakha jata hai—jise network switch us subnet ke har ek device ko bhej deta hai.
    -- Step 3 — ARP Reply (Unicast) :
        - Saare devices packet khol kar Target IP check karte hain. Sirf Host B (192.168.1.20) dekhta hai ki yeh IP usi ka hai!
        - Host B ek ARP Reply bhejta hai: "I am 192.168.1.20, and my MAC is BB:BB:BB:22:22:22." Yeh reply Unicast hota hai (seedha Host A ke MAC address par).
    -- Step 4 - Update ARP Cache & Send Data:
        - Host A apne ARP Cache mein 192.168.1.20 -> BB:BB:BB:22:22:22 store kar leta hai (kuch minutes ke TTL ke liye, usually 2–20 mins) aur ab asli IP packet ko Ethernet frame mein pack karke bhej deta hai.

Example : 
    -- Socho tum ek 50 Students wale Classroom (Local LAN Network) mein khade ho aur tumhe "Roll No. 15 (IP: 192.168.1.15)" ko ek notebook deni hai, par tumhe uska chehra nahi pata:
    -- Step 1 — ARP Request (Poore Class mein Zor se Bolna / Broadcast)
        - Tum class ke darwaze par khade hokar sabko sunai de itni zor se poochte ho: "Hello Class! Jiska bhi Roll No. 15 hai, please apna haath uthaye aur apna naam/bench bataye!"
    -- Step 2 — ARP Reply (Sirf Asli Bande ka Jawab / Unicast)
        - Baaki 49 students apna-apna roll number check karte hain—match nahi hota toh chup rehte hain.
        - Sirf Roll No. 15 wala student khada hota hai aur seedha tumhe kehta hai: "Main hoon Roll No. 15, aur mera chehra/bench yeh hai (MAC: AA:BB:CC:11:22:33)!"
    -- Step 3 — ARP Cache (Apni Diary mein Note Kar Lena)
        - Tum apni diary mein likh lete ho ki Roll No. 15 = AA:BB:CC:11:22:33, taaki agli baar poore class mein chillana na pade!

## Q5 : What is the difference between Layer 2 and Layer 3 Switching?
"Sir, the core difference between Layer 2 and Layer 3 Switching lies in the OSI layer they operate at and the addresses they use to forward traffic:

1. Layer 2 Switching operates at the Data Link Layer and forwards Ethernet frames within a single local subnet or VLAN using MAC addresses stored in a MAC Address (CAM) table. It cannot route traffic between different subnets. 
2. Layer 3 Switching (Multilayer Switching) combines Layer 2 switching with Layer 3 Network Layer routing inside a single device. It inspects IP addresses to perform high-speed Inter-VLAN routing between different subnets using specialized ASIC hardware, making it significantly faster for internal LAN routing than a traditional CPU-based router."

## Q6 : What is ICMP? How do Ping and Traceroute work?
"Sir, ICMP (Internet Control Message Protocol) is a Layer 3 (Network Layer) protocol used by network devices and routers to send diagnostic messages and report errors—such as 'Destination Unreachable' or 'Time Exceeded'—since IP itself lacks built-in error reporting.

1. Ping tests host reachability and round-trip latency by sending an ICMP Echo Request (Type 8) to a target IP and measuring the time it takes to receive an ICMP Echo Reply (Type 0). 2. Traceroute maps the exact hop-by-hop path to a destination by exploiting the IP TTL (Time-To-Live) field. It sends packets starting with TTL = 1, incrementing by 1 for each step. Every router along the path decrements the TTL to zero, drops the packet, and returns an ICMP Time Exceeded (Type 11) message—revealing that router's IP and latency until the final destination is reached."