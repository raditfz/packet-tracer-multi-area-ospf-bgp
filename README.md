# Enterprise Network Topology with Multi-Area OSPF & BGP

Dokumentasi rancangan dan simulasi jaringan enterprise menggunakan Cisco Packet Tracer. Proyek ini mendemonstrasikan penghubungan jaringan kantor cabang ke pusat data melalui infrastruktur ISP dengan kombinasi protocol **Multi-Area OSPF** dan **BGP**.

---

## 📐 Topologi Jaringan

![Topologi Jaringan](topology.png)

---

## 📑 Skema Pengalamatan IP (IP Addressing Scheme)

| Perangkat | Interface / Sub-interface | IP Address | Subnet Mask | Area OSPF / VLAN | Keterangan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router Cabang** | Gi0/0 | `10.10.10.1` | `255.255.255.252` | Area 0 | Link Interkoneksi ke ISP |
| | Gi0/1.10 | `192.168.0.1` | `255.255.255.0` | Area 1 (VLAN 10) | Gateway VLAN Pegawai |
| | Gi0/1.20 | `192.168.100.1` | `255.255.255.0` | Area 1 (VLAN 20) | Gateway VLAN Administrator |
| | Gi0/1.30 | `192.168.200.1` | `255.255.255.0` | Area 1 (VLAN 30) | Gateway WiFi Public |
| **Router Pusat** | Gi0/0 | `11.11.11.1` | `255.255.255.252` | Area 0 | Link Interkoneksi ke ISP |
| | Gi0/1 | `172.168.0.1` | `255.255.255.0` | Area 1 | Gateway Data Center / Server |

---

## ⚙️ Arsitektur & Konfigurasi Routing

1. **Router Cabang (R-Kantor)**
   - Menggunakan **Router-on-a-Stick (Inter-VLAN Routing)** untuk menghubungkan VLAN 10, 20, dan 30.
   - **OSPF Area 1** dialokasikan untuk segmen internal (VLAN).
   - **OSPF Area 0** digunakan pada interface Point-to-Point menuju ISP.

2. **Infrastruktur ISP**
   - Routing internal ISP menggunakan OSPF Area 0.
   - Pertukaran rute antar-AS (Autonomous System) ISP menggunakan BGP Peering.

3. **Router Pusat (R-Gugle)**
   - **OSPF Area 0** menghubungkan ke ISP.
   - **OSPF Area 1** menghubungkan ke segmen Server Pusat dan DNS Server.

---

## 🧪 Pengujian & Verifikasi

Beberapa langkah verifikasi yang dapat dilakukan dalam Packet Tracer:

1. **Verifikasi OSPF Adjacency:**
   ```bash
   Router# show ip ospf neighbor
   Router# show ip route ospf
