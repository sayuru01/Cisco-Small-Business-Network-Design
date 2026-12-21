# Small Business Network Design & Deployment (Cisco Packet Tracer)

This project simulates a complete, secure, real-world network deployment for a **Coffee Shop / Small Business** using **Cisco Packet Tracer**. Approached from a business-requirements perspective, it implements network segmentation, automated IP management, secure remote administration, wireless guest access, and traffic filtering.

## 🌐 Network Topology
![Network Topology](topology.png)

## 📋 VLAN & IP Addressing Table

| Department / Purpose | VLAN ID | Network / Subnet | Router Sub-Interface (Gateway) | IP Allocation & Security |
| :--- | :--- | :--- | :--- | :--- |
| **Management Office** | `VLAN 10` | `192.168.10.0/24` | `Gi0/1.10` (`192.168.10.1`) | DHCP (`192.168.10.21 - .254`) |
| **POS Systems** | `VLAN 20` | `192.168.20.0/24` | `Gi0/1.20` (`192.168.20.1`) | DHCP (`192.168.20.21 - .254`) |
| **Guest Wi-Fi** | `VLAN 30` | `192.168.30.0/24` | `Gi0/1.30` (`192.168.30.1`) | DHCP + Extended ACL (`GUEST_RESTRICTIONS`) |
| **Switch Management** | `VLAN 99` | `192.168.99.0/24` | `Gi0/1.99` (`192.168.99.1`) | Static (`192.168.99.2`) + SSHv2 |

## ⚙️ Key Technologies & Configurations Implemented
* **Network Segmentation (VLANs):** Isolated Management Office (`VLAN 10`), POS Devices (`VLAN 20`), Guest Wi-Fi (`VLAN 30`), and Switch Management (`VLAN 99`) into separate broadcast domains.
* **Router-on-a-Stick (Inter-VLAN Routing):** Configured 802.1Q encapsulation on router sub-interfaces (`Gi0/1.10`, `.20`, `.30`, `.99`) to route traffic between authorized VLANs.
* **Switchport Optimization & Security:** Configured Trunk ports, Access ports, and enabled **Spanning-Tree PortFast** on edge access ports for immediate host connectivity.
* **Centralized DHCP Server:** Configured router-based DHCP pools (`MANAGEMENT_OFFICE`, `POS`, `GUEST_WIFI`) with excluded gateway/static IP ranges (`.1 - .20`).
* **Guest Wi-Fi Deployment:** Configured a Wireless Access Point on `VLAN 30` to provide isolated internet access for customers.
* **Traffic Filtering (Extended ACL):** Implemented an Extended Access Control List (`GUEST_RESTRICTIONS`) on `Gi0/1.30` inbound to allow DHCP/Internet access while blocking Guest Wi-Fi users from reaching internal VLANs (`10`, `20`, and `99`).
* **Secure Remote Management (SSH):** Disabled Telnet and configured **SSHv2** with local user authentication and VTY line security on the multilayer switch.

## 📂 Repository Contents
* `router-config.txt` - Running configuration (`show running-config`) for `CofeeShop-RTR`.
* `switch-config.txt` - Running configuration (`show running-config`) for `coffeeshop-SW`.
* `topology.png` - Network topology diagram.

## ✅ End-to-End Verification
* Verified VLAN database (`show vlan brief`) and 802.1Q trunking (`show interfaces trunk`).
* Audited active DHCP bindings (`show ip dhcp binding`) and verified automatic IP leasing on wired PCs, printers, and wireless laptops.
* Tested **SSHv2** remote login to `192.168.99.2` from the management network.
* Validated Extended ACL security rules using `ping` (confirming Guest Wi-Fi isolation from internal corporate VLANs).
