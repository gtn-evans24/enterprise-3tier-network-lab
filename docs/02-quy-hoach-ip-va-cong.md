# Quy hoạch địa chỉ IP và bảng cổng kết nối

## 1. Địa chỉ mạng của 7 Switch (5 Access + 2 Distribution)

| Tên thiết bị | VLAN quản lý | IP Switch | Subnet Mask | Địa chỉ mạng (Network ID) | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SW-ACC-TECH** | VLAN 10 | `192.168.10.11` | `255.255.255.0` (`/24`) | `192.168.10.0/24` | `192.168.10.1` |
| **SW-ACC-HR** | VLAN 20 | `192.168.20.11` | `255.255.255.0` (`/24`) | `192.168.20.0/24` | `192.168.20.1` |
| **SW-ACC-FIN** | VLAN 30 | `192.168.30.11` | `255.255.255.0` (`/24`) | `192.168.30.0/24` | `192.168.30.1` |
| **SW-ACC-SALE** | VLAN 40 | `192.168.40.11` | `255.255.255.0` (`/24`) | `192.168.40.0/24` | `192.168.40.1` |
| **SW-ACC-SRV** | VLAN 99 | `192.168.99.13` | `255.255.255.0` (`/24`) | `192.168.99.0/24` | `192.168.99.1` |
| **SW-DIST1** | VLAN 10, 20, 30, 40, 99 + P2P | `192.168.10.1` / `.20.1` / `.30.1` / `.40.1` / `.99.1` (`Gi0/1`: `10.10.1.1`) | `/24` (SVI) và `/30` (`Gi0/1`) | `192.168.10.0/24` – `.99.0/24` và `10.10.1.0/30` | — |
| **SW-DIST2** | VLAN 10, 20, 30, 40, 99 + P2P | `192.168.10.2` / `.20.2` / `.30.2` / `.40.2` / `.99.2` (`Gi0/1`: `10.10.2.1`) | `/24` (SVI) và `/30` (`Gi0/1`) | `192.168.10.0/24` – `.99.0/24` và `10.10.2.0/30` | — |

## 2. Bảng chi tiết cổng thiết bị Cisco (`Fa` / `Gi` / `SVI`)

| Thiết bị | Dòng thiết bị | Giao diện | IP Address | Subnet Mask | Default Gateway | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SW-ACC-TECH** | `2960-24TT` | `Fa0/1` | *(Access VLAN 10)* | — | — | Nối `PC-TECH` |
| **SW-ACC-TECH** | `2960-24TT` | `Gi0/1`, `Gi0/2` | *(Trunk 802.1Q)* | — | — | Trunk tới `SW-DIST1` (`Gi0/10`), `SW-DIST2` (`Gi0/10`) |
| **SW-ACC-TECH** | `2960-24TT` | `Vlan10` | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` | IP quản lý |
| **SW-ACC-HR** | `2960-24TT` | `Fa0/1` | *(Access VLAN 20)* | — | — | Nối `PC-HR` |
| **SW-ACC-HR** | `2960-24TT` | `Gi0/1`, `Gi0/2` | *(Trunk 802.1Q)* | — | — | Trunk tới `SW-DIST1` (`Gi0/11`), `SW-DIST2` (`Gi0/11`) |
| **SW-ACC-HR** | `2960-24TT` | `Vlan20` | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` | IP quản lý |
| **SW-ACC-FIN** | `2960-24TT` | `Fa0/1` | *(Access VLAN 30)* | — | — | Nối `PC-FIN` |
| **SW-ACC-FIN** | `2960-24TT` | `Gi0/1`, `Gi0/2` | *(Trunk 802.1Q)* | — | — | Trunk tới `SW-DIST1` (`Gi0/12`), `SW-DIST2` (`Gi0/12`) |
| **SW-ACC-FIN** | `2960-24TT` | `Vlan30` | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` | IP quản lý |
| **SW-ACC-SALE** | `2960-24TT` | `Fa0/1` | *(Access VLAN 40)* | — | — | Nối `PC-SALE` |
| **SW-ACC-SALE** | `2960-24TT` | `Gi0/1`, `Gi0/2` | *(Trunk 802.1Q)* | — | — | Trunk tới `SW-DIST1` (`Gi0/13`), `SW-DIST2` (`Gi0/13`) |
| **SW-ACC-SALE** | `2960-24TT` | `Vlan40` | `192.168.40.11` | `255.255.255.0` | `192.168.40.1` | IP quản lý |
| **SW-ACC-SRV** | `2960-24TT` | `Fa0/1–Fa0/5` | *(Access VLAN 99)* | — | — | Nối 5 Server VLAN 99 |
| **SW-ACC-SRV** | `2960-24TT` | `Gi0/1`, `Gi0/2` | *(Trunk 802.1Q)* | — | — | Trunk tới `SW-DIST1` (`Gi0/14`), `SW-DIST2` (`Gi0/14`) |
| **SW-ACC-SRV** | `2960-24TT` | `Vlan99` | `192.168.99.13` | `255.255.255.0` | `192.168.99.1` | IP quản lý |
| **SW-DIST1** | `3560-24PS` | `Gi0/10–Gi0/14` | *(Trunk 802.1Q)* | — | — | Nhận trunk từ 5 Access Switch |
| **SW-DIST1** | `3560-24PS` | `Vlan10` | `192.168.10.1` | `255.255.255.0` | — | Gateway VLAN 10 + `ip helper-address` |
| **SW-DIST1** | `3560-24PS` | `Vlan20` | `192.168.20.1` | `255.255.255.0` | — | Gateway VLAN 20 + `ip helper-address` |
| **SW-DIST1** | `3560-24PS` | `Vlan30` | `192.168.30.1` | `255.255.255.0` | — | Gateway VLAN 30 + `ip helper-address` |
| **SW-DIST1** | `3560-24PS` | `Vlan40` | `192.168.40.1` | `255.255.255.0` | — | Gateway VLAN 40 + `ip helper-address` |
| **SW-DIST1** | `3560-24PS` | `Vlan99` | `192.168.99.1` | `255.255.255.0` | — | Gateway VLAN 99 |
| **SW-DIST1** | `3560-24PS` | `Gi0/1` | `10.10.1.1` | `255.255.255.252` | — | `no switchport`, OSPF tới `SW-CORE` (`Gi0/1`) |
| **SW-DIST2** | `3560-24PS` | `Gi0/10–Gi0/14` | *(Trunk 802.1Q)* | — | — | Nhận trunk từ 5 Access Switch |
| **SW-DIST2** | `3560-24PS` | `Vlan10` | `192.168.10.2` | `255.255.255.0` | — | SVI dự phòng VLAN 10 + `ip helper-address` |
| **SW-DIST2** | `3560-24PS` | `Vlan20` | `192.168.20.2` | `255.255.255.0` | — | SVI dự phòng VLAN 20 + `ip helper-address` |
| **SW-DIST2** | `3560-24PS` | `Vlan30` | `192.168.30.2` | `255.255.255.0` | — | SVI dự phòng VLAN 30 + `ip helper-address` |
| **SW-DIST2** | `3560-24PS` | `Vlan40` | `192.168.40.2` | `255.255.255.0` | — | SVI dự phòng VLAN 40 + `ip helper-address` |
| **SW-DIST2** | `3560-24PS` | `Vlan99` | `192.168.99.2` | `255.255.255.0` | — | SVI dự phòng VLAN 99 |
| **SW-DIST2** | `3560-24PS` | `Gi0/1` | `10.10.2.1` | `255.255.255.252` | — | `no switchport`, OSPF tới `SW-CORE` (`Gi0/2`) |
| **SW-CORE** | `3560-24PS` | `Gi0/1` | `10.10.1.2` | `255.255.255.252` | — | `no switchport`, OSPF tới `SW-DIST1` (`Gi0/1`) |
| **SW-CORE** | `3560-24PS` | `Gi0/2` | `10.10.2.2` | `255.255.255.252` | — | `no switchport`, OSPF tới `SW-DIST2` (`Gi0/1`) |
| **SW-CORE** | `3560-24PS` | `Gi0/3` | `10.10.3.1` | `255.255.255.252` | — | `no switchport`, OSPF tới `R-EDGE` (`Gi0/0/0`) |
| **R-EDGE** | `2911` | `Gi0/0/0` | `10.10.3.2` | `255.255.255.252` | — | OSPF LAN + `ip nat inside` |
| **R-EDGE** | `2911` | `Gi0/0/1` | `203.0.113.2` | `255.255.255.252` | `203.0.113.1` | WAN + `ip nat outside` + PAT + Forward TCP 443 |
| **R-ISP** | `2911` | `Gi0/0/0` | `203.0.113.1` | `255.255.255.252` | — | Nối WAN tới `R-EDGE` (`Gi0/0/1`) |
| **R-ISP** | `2911` | `Gi0/0/1` | `8.8.8.1` | `255.255.255.0` | — | Gateway mạng Internet |

## 3. Địa chỉ IP máy chủ và thiết bị đầu cuối

| Thiết bị | Vị trí | IP Address | Subnet Mask | Default Gateway | DNS / Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **INTERNAL-SRV** | VLAN 99 (`Fa0/1`) | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` | DNS `192.168.99.20`, tài nguyên nội bộ |
| **DHCP-SRV-1 (Active)** | VLAN 99 (`Fa0/2`) | `192.168.99.11` | `255.255.255.0` | `192.168.99.1` | Pool chính (`.50–.149`), DNS `192.168.99.20` |
| **DHCP-SRV-2 (Standby)** | VLAN 99 (`Fa0/3`) | `192.168.99.12` | `255.255.255.0` | `192.168.99.1` | Pool dự phòng (`.150–.249`), DNS `192.168.99.20` |
| **AD-DC** | VLAN 99 (`Fa0/4`) | `192.168.99.20` | `255.255.255.0` | `192.168.99.1` | Domain `corp.local` + Internal DNS |
| **VPN-SSTP** | VLAN 99 (`Fa0/5`) | `192.168.99.25` | `255.255.255.0` | `192.168.99.1` | Nhận TCP `443`, cấp IP VPN `172.16.50.x` |
| **PC-TECH / HR / FIN / SALE** | VLAN 10, 20, 30, 40 | DHCP | `255.255.255.0` | `.1` của từng VLAN | Nhận IP động qua DHCP Relay |
| **DNS-SERVER** | Internet (`R-ISP`) | `8.8.8.53` | `255.255.255.0` | `8.8.8.1` | DNS phía Internet |
| **WEB-SERVER** | Internet (`R-ISP`) | `8.8.8.10` | `255.255.255.0` | `8.8.8.1` | Web Server phía Internet |
| **REMOTE-CLIENT** | Internet (`R-ISP`) | `8.8.8.100` | `255.255.255.0` | `8.8.8.1` | Client từ xa quay số SSTP tới `203.0.113.2` |