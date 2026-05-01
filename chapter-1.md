# Chapter 1 Introduction to Networks

---

## 1. What is a Network?

A network is a group of interconnected devices (such as computers, servers, printers, and mobile devices) that are able to communicate and share resources.

### Key Points

* Devices are called **nodes**.
* Communication happens through **wired or wireless connections**.
* Networks allow sharing of:

  * Files
  * Applications
  * Internet access
  * Hardware (e.g., printers)

---

## 2. Why Do We Need Networks?

Networks are essential for modern communication and business operations.

### Main Purposes

* **Resource Sharing**
  Multiple users can access shared files, printers, and applications.

* **Communication**
  Enables email, messaging, VoIP, and video conferencing.

* **Cost Reduction**
  Sharing resources reduces hardware and operational costs.

* **Centralized Management**
  Easier control of users, data, and security.

---

## 3. Types of Networks

### 3.1 LAN (Local Area Network)

A LAN is a network that covers a small geographic area.

#### Characteristics

* High speed
* Low latency
* Privately owned
* Examples: home network, office network

---

### 3.2 WAN (Wide Area Network)

A WAN connects multiple LANs over large geographic distances.

#### Characteristics

* Covers cities, countries, or continents
* Uses service providers (ISPs)
* Higher latency than LAN
* Example: The Internet

---

## 4. Network Communication Basics

Communication in a network involves sending and receiving data between devices.

### 4.1 MAC Address (Physical Address)

* Unique identifier assigned to a network interface card (NIC)
* Used for communication **within the same local network (LAN)**
* Works at the **Data Link Layer**

---

### 4.2 IP Address (Logical Address)

* Identifies devices across different networks
* Used for **end-to-end communication**
* Works at the **Network Layer**

---

### 4.3 How Communication Happens

1. A device sends data using the destination IP address.
2. The data is encapsulated into frames.
3. MAC addresses are used for local delivery.
4. Routers forward data between networks using IP addresses.

---

## 5. Network Topology

Topology defines how devices are arranged and connected in a network.

---

### 5.1 Star Topology

All devices connect to a central device (switch or hub).

#### Advantages

* Easy to manage
* Failure of one device does not affect others

#### Disadvantages

* Central device failure brings down the network

---

### 5.2 Bus Topology

All devices share a single communication cable.

#### Advantages

* Simple and low cost

#### Disadvantages

* Cable failure affects entire network
* Limited scalability

---

### 5.3 Hybrid Topology

A combination of two or more topologies.

#### Advantages

* Flexible
* Scalable

#### Disadvantages

* More complex design

---

## 6. Point-to-Multipoint Networks

A single central device connects to multiple remote devices.

### Example

* Corporate headquarters connected to branch offices

---

## 7. Physical Media (Network Cables)

Physical media refers to the cables used to connect devices.

### Importance

* Directly affects performance and reliability
* Poor quality cables can cause:

  * Data loss
  * Slow speeds
  * Network instability

### Common Types

* Twisted Pair (Ethernet cables)
* Fiber Optic
* Coaxial

---

## 8. Network Design Considerations

Designing a network requires careful planning.

### Key Factors

* **Scalability** (future growth)
* **Performance**
* **Cost**
* **Reliability**
* **Security**

---

## 9. Backbone and Segments

* A **Backbone** is the main connection that links different parts of a network.
* A **Segment** is a smaller part of a network.

### Purpose

* Improves performance
* Reduces traffic
* Makes troubleshooting easier

---

## 10. Summary

This chapter introduced the fundamental concepts of networking:

* Definition of networks and their purpose
* Types of networks (LAN and WAN)
* Basic communication using MAC and IP addresses
* Network topologies and their structures
* Importance of physical media
* Basic network design principles

Understanding these concepts is essential before moving to advanced networking topics.
