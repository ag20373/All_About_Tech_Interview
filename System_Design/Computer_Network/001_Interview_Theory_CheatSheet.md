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



# TCP And UDP 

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

# 