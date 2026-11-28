<div align="center">

# 🌐 OSI Model & TCP/IP Model
### সম্পূর্ণ নেটওয়ার্কিং গাইড, আর্কিটেকচার তুলনা ও বাস্তব উদাহরণ

![Networking](https://img.shields.io/badge/Domain-Computer_Networking-0284c7?style=for-the-badge)
![OSI Model](https://img.shields.io/badge/OSI_Model-7_Layers-16a34a?style=for-the-badge)
![TCP/IP Model](https://img.shields.io/badge/TCP%2FIP_Model-4_Layers-ea580c?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Bangla-7c3aed?style=for-the-badge)

*নেটওয়ার্ক ইঞ্জিনিয়ারিং শেখা, ইন্টারভিউ প্রস্তুতি এবং ধাপে ধাপে নেটওয়ার্ক ট্রাবলশুটিংয়ের একটি পূর্ণাঙ্গ রেফারেন্স ডকুমেন্ট।*

</div>

---

## 📑 সূচিপত্র

- [১. OSI Model কী এবং এর ৭টি স্তর](#-১-osi-model-কী-এবং-এর-৭টি-স্তর)
- [২. TCP/IP Model কী এবং এর ৪টি স্তর](#-২-tcpip-model-কী-এবং-এর-৪টি-স্তর)
- [৩. OSI বনাম TCP/IP মডেলের ভিজ্যুয়াল তুলনা](#-৩-osi-বনাম-tcpip-মডেলের-ভিজ্যুয়াল-তুলনা)
- [৪. বাস্তব উদাহরণ: ব্রাউজারে ওয়েবসাইট লোড হওয়ার পুরো যাত্রা](#-৪-বাস্তব-উদাহরণ-ব্রাউজারে-ওয়েবসাইট-লোড-হওয়ার-পুরো-যাত্রা)
- [৫. নেটওয়ার্ক ট্রাবলশুটিং চেকলিস্ট (Bottom-Up অ্যাপ্রোচ)](#-৫-নেটওয়ার্ক-ট্রাবলশুটিং-চেকলিস্ট-bottom-up-অ্যাপ্রোচ)

---

## 🧱 ১. OSI Model কী এবং এর ৭টি স্তর

**OSI (Open Systems Interconnection)** মডেল হলো ISO কর্তৃক প্রণীত একটি **৭-স্তর বিশিষ্ট (7-Layer)** কনসেপচুয়াল ফ্রেমওয়ার্ক। এটি ব্যাখ্যা করে একটি নেটওয়ার্কে দুটি ডিভাইস কীভাবে সফটওয়্যার অ্যাপ্লিকেশন থেকে শুরু করে ফিজিক্যাল কেবল বা ওয়াই-ফাই সিগন্যাল পর্যন্ত একে অপরের সাথে ডেটা আদান-প্রদান করে।

### 📊 OSI মডেলের ৭টি স্তরের বিস্তারিত কাঠামো

| স্তর | লেয়ারের নাম | ডেটা ইউনিট (PDU) | মূল কাজ (Core Responsibility) | প্রোটোকল, প্রযুক্তি ও ডিভাইস |
| :---: | :--- | :---: | :--- | :--- |
| **L7** | 🖥️ **Application** | `Data` | সরাসরি ইউজার অ্যাপ্লিকেশনকে নেটওয়ার্ক সার্ভিস প্রদান করা | `HTTP`, `HTTPS`, `DNS`, `FTP`, `SMTP`, `SSH`, `DHCP` |
| **L6** | 🔐 **Presentation** | `Data` | ডেটা ফরম্যাটিং, এনক্রিপশন/ডিক্রিপশন এবং কম্প্রেশন | `SSL/TLS`, `UTF-8`, `ASCII`, `JPEG`, `MP4`, `GZIP` |
| **L5** | 🤝 **Session** | `Data` | দুটি ডিভাইসের মধ্যে সেশন তৈরি, নিয়ন্ত্রণ ও সমাপ্ত করা | `NetBIOS`, `RPC`, `PPTP`, `API Session`, `SQL Session` |
| **L4** | 🚚 **Transport** | `Segment` / `Datagram` | এন্ড-টু-এন্ড ডেলিভারি, পোর্ট অ্যাড্রেসিং, ফ্লো কন্ট্রোল ও এরর রিকভারি | **TCP**, **UDP**, Ports (`80`, `443`, `22`, `53`) |
| **L3** | 🌍 **Network** | `Packet` | লজিক্যাল অ্যাড্রেসিং (IP) এবং সেরা পথ নির্ধারণ করে রাউটিং করা | **IPv4**, **IPv6**, `ICMP`, `OSPF`, `BGP`, **Router** |
| **L2** | 🔗 **Data Link** | `Frame` | ফিজিক্যাল অ্যাড্রেসিং (MAC), ফ্রেমিং ও লোকাল এরর ডিটেকশন | `Ethernet (802.3)`, `VLAN (802.1Q)`, `ARP`, **Switch** |
| **L1** | ⚡ **Physical** | `Bit` (`0` / `1`) | বাইনারি বিটগুলোকে ইলেকট্রিক্যাল, অপটিক্যাল বা রেডিও সিগন্যালে রূপান্তর | `Fiber Optic`, `Cat6 Cable`, `Wi-Fi Radio`, `Hub` |

> 💡 **মনে রাখার সহজ সূত্র (Mnemonic):**
> - **নিচ থেকে ওপরে (L1 → L7):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
> - **উপর থেকে নিচে (L7 → L1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

---

## ⚙️ ২. TCP/IP Model কী এবং এর ৪টি স্তর

**TCP/IP Model** (যাকে **DoD Model** বা **Internet Protocol Suite**-ও বলা হয়) হলো আধুনিক ইন্টারনেট ও বাস্তব নেটওয়ার্ক যোগাযোগের মূল কার্যকর কাঠামো। OSI মডেল যেখানে শেখা ও বিশ্লেষণের রেফারেন্স, সেখানে পুরো ইন্টারনেট বাস্তবে TCP/IP প্রোটোকল স্ট্যাকের ওপর চলে।

### 📊 TCP/IP মডেলের ৪টি স্তরের বিস্তারিত কাঠামো

| স্তর | লেয়ারের নাম | OSI-এর সমতুল্য স্তর | মূল কাজ ও দায়িত্ব | প্রধান প্রোটোকল ও উদাহরণ |
| :---: | :--- | :---: | :--- | :--- |
| **L4** | 📱 **Application** | `L7` + `L6` + `L5` | ইউজার ইন্টারফেস, ডেটা এনকোডিং/এনক্রিপশন ও সেশন ম্যানেজমেন্ট | `HTTP/HTTPS`, `DNS`, `DHCP`, `FTP`, `SSH`, `TLS` |
| **L3** | 📦 **Transport** | `L4` (Transport) | পোর্ট নম্বরের মাধ্যমে নির্দিষ্ট অ্যাপ্লিকেশনে ডেটা পৌঁছানো | **TCP** (Reliable), **UDP** (Fast/Connectionless) |
| **L2** | 🧭 **Internet** | `L3` (Network) | IP অ্যাড্রেস প্রদান এবং এক নেটওয়ার্ক থেকে অন্য নেটওয়ার্কে প্যাকেট রাউট করা | **IPv4**, **IPv6**, `ICMP`, `ARP`, `BGP`, `OSPF` |
| **L1** | 🔌 **Network Access** | `L2` + `L1` | লোকাল নেটওয়ার্কে MAC অ্যাড্রেসিং ও ফিজিক্যাল মাধ্যমে ডেটা প্রেরণ | `Ethernet`, `Wi-Fi (802.11)`, `PPP`, **Switch**, `NIC` |

---

## 🔄 ৩. OSI বনাম TCP/IP মডেলের ভিজ্যুয়াল তুলনা

![OSI vs TCP/IP Model Comparison](./osi-vs-tcpip-model-mapping.png)

### ⚖️ মূল পার্থক্যসমূহ

| তুলনার বিষয় | OSI Model | TCP/IP Model |
| :--- | :--- | :--- |
| **স্তরের সংখ্যা** | ৭টি স্বতন্ত্র স্তর | ৪টি স্তর (কিছু রেফারেন্সে ৫-স্তর হাইব্রিড ভিউ থাকে) |
| **মডেলের ধরন** | কনসেপচুয়াল ও রেফারেন্স মডেল | প্র্যাকটিক্যাল ও ইমপ্লিমেন্টেশন মডেল |
| **প্রোটোকল নির্ভরতা** | প্রোটোকল-নিরপেক্ষ (Protocol Independent) | সুনির্দিষ্ট প্রোটোকল স্যুট (`TCP`, `IP`, `UDP`) নির্ভর |
| **বাস্তব ব্যবহার** | নেটওয়ার্ক শেখা এবং ধাপে ধাপে ট্রাবলশুটিংয়ের জন্য সেরা | বাস্তব ইন্টারনেট ও অপারেটিং সিস্টেমের নেটওয়ার্ক স্ট্যাকে ব্যবহৃত |

---




### 📊 Visual Flow: Data Encapsulation

![TCP/IP Data Encapsulation Flow](./tcp-ip-data-encapsulation-flow.png)

### ✉️ Simplified Concept: How a Web Request is Wrapped

![Simplified Web Request Encapsulation](./web-request-encapsulation-simple.png)



## 🚀 ৪. বাস্তব উদাহরণ: ব্রাউজারে ওয়েবসাইট লোড হওয়ার পুরো যাত্রা

ধরুন, আপনি আপনার কম্পিউটার (`192.168.1.10`) থেকে ব্রাউজারে **`https://example.com`** লিখে এন্টার চাপলেন। ডেটাটি আপনার পিসি থেকে বের হয়ে সার্ভারে (`93.184.216.34`) পৌঁছাতে কীভাবে **Encapsulation** প্রক্রিয়ায় ধাপে ধাপে হেডার যুক্ত হয় তা নিচে দেখুন:

```text
[ User Request: https://example.com ]
       │
       ▼  (L7-L5 / TCP-IP L4) : HTTP GET তৈরি + DNS Lookup + TLS Encryption
[ Encrypted Data ]
       │
       ▼  (L4 / TCP-IP L3)    : TCP Header যুক্ত (Src Port: 54321 → Dst Port: 443)
[ TCP Header | Data ] ──► (Segment)
       │
       ▼  (L3 / TCP-IP L2)    : IP Header যুক্ত (Src IP: 192.168.1.10 → Dst IP: 93.184.216.34)
[ IP Header | TCP Header | Data ] ──► (Packet)
       │
       ▼  (L2 / TCP-IP L1)    : MAC Header ও FCS যুক্ত (PC MAC → Router MAC)
[ MAC Header | IP Header | TCP Header | Data | FCS ] ──► (Frame)
       │
       ▼  (L1 / TCP-IP L1)    : Cable / Fiber / Wi-Fi সিগন্যালে রূপান্তর
[ 0100101101110010101... ] ──► (Bits)
```

### 🔍 প্রতিটি ধাপের বিস্তারিত ব্যাখ্যা

1. **Application, Presentation ও Session (`OSI L7–L5` / `TCP-IP L4`):**
   - **Application:** ব্রাউজার `HTTP GET` রিকোয়েস্ট তৈরি করে এবং **DNS**-এর মাধ্যমে `example.com`-এর IP (`93.184.216.34`) খুঁজে বের করে।
   - **Presentation:** `HTTPS` হওয়ায় **TLS** প্রোটোকল দিয়ে ডেটা এনক্রিপ্ট করা হয়।
   - **Session:** ক্লায়েন্ট ও সার্ভারের মধ্যে একটি নিরাপদ সেশন তৈরি হয়।
2. **Transport Layer (`OSI L4` / `TCP-IP L3`):**
   - ডেটা ছোট **Segment**-এ ভাগ হয় এবং নির্ভরযোগ্য ডেলিভারির জন্য **TCP** ব্যবহৃত হয় (`Source Port: 54321`, `Destination Port: 443`)।
3. **Network / Internet Layer (`OSI L3` / `TCP-IP L2`):**
   - সোর্স IP (`192.168.1.10`) এবং ডেস্টিনেশন IP (`93.184.216.34`) যুক্ত হয়ে **Packet** তৈরি হয়। রাউটার সেরা পথ (Route) নির্ধারণ করে।
4. **Data Link Layer (`OSI L2` / `TCP-IP L1`):**
   - পিসির NIC MAC এবং গেটওয়ে রাউটারের MAC অ্যাড্রেস যুক্ত হয়ে **Frame** তৈরি হয় এবং ত্রুটি যাচাইয়ের জন্য `FCS` যুক্ত হয়।
5. **Physical Layer (`OSI L1` / `TCP-IP L1`):**
   - পুরো Frame বাইনারি **Bits** (`0` ও `1`)-এ রূপান্তরিত হয়ে Cat6 কেবল, ফাইবার অপটিক বা Wi-Fi তরঙ্গের মাধ্যমে রাউটারে চলে যায়।

> 🔄 **De-encapsulation:** সার্ভার প্রান্তে পৌঁছালে ঠিক উল্টো প্রক্রিয়ায় (**L1 → L7**) প্রতিটি স্তরের হেডার খুলে মূল `HTTP GET` রিকোয়েস্টটি ওয়েব সার্ভার গ্রহণ করে এবং একইভাবে রেসপন্স পাঠায়।

---

## 🛠️ ৫. নেটওয়ার্ক ট্রাবলশুটিং চেকলিস্ট (Bottom-Up অ্যাপ্রোচ)

বাস্তব জীবনে ইন্টারনেট বা নেটওয়ার্ক ডাউন হলে ইঞ্জিনিয়াররা নিচ থেকে ওপরে (**Layer 1 → Layer 7**) সমস্যা শনাক্ত করেন:

- [ ] **Layer 1 (Physical):** ল্যান কেবল ঠিকমতো লাগানো আছে কি না, পোর্টে লিংক লাইট জ্বলছে কি না, বা ফাইবার অপটিকের সিগন্যাল পাওয়ার (`dBm`) ঠিক আছে কি না।
- [ ] **Layer 2 (Data Link):** সুইচে সঠিক **VLAN** কনফিগার করা আছে কি না এবং ডিভাইসের MAC অ্যাড্রেস লার্ন হচ্ছে কি না।
- [ ] **Layer 3 (Network):** ডিভাইসে সঠিক **IP Address**, **Subnet Mask** ও **Default Gateway** বসানো আছে কি না (`ping 8.8.8.8` বা `traceroute` দিয়ে যাচাই)।
- [ ] **Layer 4 (Transport):** ফায়ারওয়ালে নির্দিষ্ট TCP/UDP পোর্ট (যেমন `80`, `443`, `22`) ব্লক করা আছে কি না।
- [ ] **Layer 5–7 (Application):** DNS ঠিকমতো রেজলভ হচ্ছে কি না (`nslookup example.com`) অথবা নির্দিষ্ট ওয়েব সার্ভার/অ্যাপ্লিকেশন সার্ভিস চালু আছে কি না।
