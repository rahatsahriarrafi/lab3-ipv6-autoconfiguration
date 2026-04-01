# 🔧 Cisco IPv6 Autoconfiguration Lab (SLAAC & EUI-64)

## 📌 Overview
This lab demonstrates IPv6 address autoconfiguration using SLAAC (Stateless Address Autoconfiguration) and EUI-64 on Cisco routers.

---

## 🎯 Lab Objective
- Configure IPv6 routing
- Implement SLAAC for automatic address assignment
- Configure EUI-64 for interface addressing
- Verify IPv6 connectivity and interface status

---

## 🖥️ Topology
R1 ↔ R2 (GigabitEthernet0/0/1)

- R1: 2001:abcd:abcd::1/64 (Manual)
- R2: SLAAC (Auto-generated)
- Loopback (R2): 2001:aaaa:aaaa:aaaa::/64 (EUI-64)

---

## ⚙️ Configuration

### 🔹 R1 Configuration
enable
configure terminal
hostname R1

ipv6 unicast-routing

interface GigabitEthernet0/0/1
ipv6 address 2001:abcd:abcd::1/64
no shutdown


---

### 🔹 R2 Configuration
enable
configure terminal
hostname R2

ipv6 unicast-routing

interface GigabitEthernet0/0/1
ipv6 address autoconfig
no shutdown

interface loopback0
ipv6 address 2001:aaaa:aaaa:aaaa::/64 eui-64


---

## 🔍 Verification

### Show IPv6 Interface Summary
show ipv6 interface brief


✔ Expected:
- Interfaces should be **up/up**
- R2 gets IPv6 automatically via SLAAC

---

## 🧪 Connectivity Test
ping 2001:abcd:abcd::1


---

## 💡 Key Concepts

### 🔹 SLAAC
- Router provides network prefix
- Device generates its own IPv6 address automatically

### 🔹 EUI-64
- Generates IPv6 host portion using MAC address
- Ensures unique address creation

---

## ⚠️ Troubleshooting

- Missing `ipv6 unicast-routing`
- Interface shutdown
- Incorrect command:
ipv6 address auto ❌
ipv6 address autoconfig ✅


---

## 🧠 Key Learnings
- IPv6 automatic addressing
- Router Advertisement (RA)
- Link-local vs global addresses
- Practical SLAAC implementation

---

## 🚀 Author
Rahat Sahriar Rafi
