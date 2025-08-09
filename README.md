# paradise Project: Enterprise Network Replication (APRIL, 2024)

This project is a complete simulation of the "paradiSE project" enterprise network, designed and built in Cisco Packet Tracer. It replicates the network infrastructure of two separate branches, a Main Office in Jakarta and a Branch Office in Bandung, complete with complex routing, security, and service configurations.

The topology is designed for high availability, security, and scalability, following modern network engineering principles.



---

## Core Requirements & Features

This network implementation adheres to a strict set of technical and functional requirements applicable across the entire enterprise.

### **High Availability & Redundancy**
* **No Single Point of Failure**: The network is designed to prevent service interruptions by eliminating single points of failure.
* **First-Hop Redundancy Protocol (FHRP)**: Configured between the core and distribution layers to ensure gateway reliability for end-users.
* **Spanning Tree Load Balancing**: Implemented to optimize bandwidth and provide redundant paths between the core and access network layers.

### **Security & Access Control**
* **Secure Remote Management**: All network devices (routers, switches) are configured for secure remote access via **SSH** with hashed passwords.
* **Port Security**: Ports connecting to end devices are configured to connect instantly without negotiation.
* **Network Vulnerability Prevention**: The network is hardened against common attacks, including:
    * **DHCP Snooping**
    * **ARP Poisoning**
* **Authenticated Wireless Access**: Wireless networks utilize **802.1x authentication** to ensure only authorized users can connect to access points.

### **IP Addressing & Services**
* **Automated IP Allocation**: End-user devices (hosts) automatically receive IP addresses via DHCP, while network devices and servers are statically assigned.
* **Private IP Addressing**: The internal network uses private addresses as specified by RFC 1918.
* **Centralized Logging**: A centralized log storage system is in place, with limited access for the network department.
* **VoIP Telephony**: Voice over IP is enabled, allowing calls between the Jakarta and Bandung branches.

---

## Jakarta Main Office

The Jakarta Main Office is a 3-story building with its own dedicated DHCP and AAA servers.

* **Routing**: Inter-VLAN routing is handled using **Switched Virtual Interfaces (SVIs)** on Layer 3 switches, with one L3 switch per floor.
* **Services**:
    * A public-facing web application is available at `www.paradise.com`.
    * Internal web applications for various departments are hosted with domain names like `marketing.com` and `development.com`.
    * Internal file-sharing storage is available to all units.
    * High-speed bandwidth is required for all service Ethernets.
* **Departments & Layout**:
    * **1st Floor**: Finance, Marketing, Receptionist, Promotion departments.
    * **2nd Floor**: Web Developer, Mobile Developer, and a Server room.
    * **3rd Floor**: Board of Directors.

---

## Bandung Branch Office

The Bandung Branch is a 3-story building that also contains its own local DHCP and AAA servers.

* **Routing**: Inter-VLAN routing is implemented using the **Router-on-a-Stick** method, with one router per floor.
* **Connectivity**:
    * The 1st floor is a fully wireless environment, designed for pro-players and streamers.
    * High-speed bandwidth is a requirement for all service Ethernets.
* **Services**:
    * The branch hosts internal web applications for streaming, visual communication, and IT, with domains like `streaming.com` and `visual.com`.
* **Departments & Layout**:
    * **1st Floor**: Rooms designated SE, SK, LR, CP, JO for pro-players/streamers.
    * **2nd Floor**: Visual Communication, 3D Modelling, Animation, and Network departments, plus a Server room.
    * **3rd Floor**: Software, Asset, and Manager departments.

---

## Inter-Branch Connectivity

The Jakarta and Bandung offices are connected to each other and the internet using secure and standardized protocols.

* **VPN Tunnel**: A secure **IPsec VPN** tunnel virtually connects the Jakarta and Bandung offices, allowing for secure inter-branch communication.
* **Internet Connection**:
    * The connection to the internet from the enterprise network is established using an **exterior gateway protocol (EGP)**.
    * Public IP addresses for the internet connections are specified as `100.50.50.64/27` for Jakarta and `100.50.51.0/27` for Bandung.
