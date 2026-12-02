# QUY HOẠCH ĐỊA CHỈ IP, VLAN & CỔNG KẾT NỐI

## 1. Bảng quy hoạch VLAN & Subnet nội bộ

| VLAN ID | Tên VLAN | Phân vùng / Chức năng | Subnet | Default Gateway (SVI) | Dải cấp phát DHCP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `TECH` | Phòng Kỹ thuật | `192.168.10.0/24` | `192.168.10.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | `.50 – .149` (Active) / `.150 – .249` (Standby) |
| **VLAN 20** | `HR` | Phòng Nhân sự | `192.168.20.0/24` | `192.168.20.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | `.50 – .149` (Active) / `.150 – .249` (Standby) |
| **VLAN 30** | `FIN` | Phòng Tài chính – Kế toán | `192.168.30.0/24` | `192.168.30.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | `.50 – .149` (Active) / `.150 – .249` (Standby) |
| **VLAN 40** | `SALE` | Phòng Kinh doanh | `192.168.40.0/24` | `192.168.40.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | `.50 – .149` (Active) / `.150 – .249` (Standby) |
| **VLAN 50** | `WIFI` | Mạng không dây văn phòng (AP) | `192.168.50.0/24` | `192.168.50.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | `.50 – .149` (Active) / `.150 – .249` (Standby) |
| **VLAN 99** | `SERVERS` | Vùng máy chủ nội bộ (DC, DHCP, VPN) | `192.168.99.0/24` | `192.168.99.1` (`SW-DIST1`) / `.2` (`SW-DIST2`) | Cấp IP tĩnh (Static IP) |

---

## 2. Bảng quy hoạch liên kết Point-to-Point (L3) & Mạng ngoài (WAN / VPN)

| Phân đoạn kết nối | Thiết bị A (Cổng) | IP Thiết bị A | Thiết bị B (Cổng) | IP Thiết bị B | Subnet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dist1 $\leftrightarrow$ Core** | `SW-DIST1` (`Gi1/0/24`) | `10.10.1.1` | `SW-CORE` (`Gi1/0/1`) | `10.10.1.2` | `10.10.1.0/30` |
| **Dist2 $\leftrightarrow$ Core** | `SW-DIST2` (`Gi1/0/24`) | `10.10.2.1` | `SW-CORE` (`Gi1/0/2`) | `10.10.2.2` | `10.10.2.0/30` |
| **Core $\leftrightarrow$ Edge** | `SW-CORE` (`Gi1/0/3`) | `10.10.3.1` | `R-EDGE` (`Gi0/0`) | `10.10.3.2` | `10.10.3.0/30` |
| **Edge $\leftrightarrow$ ISP (WAN)** | `R-EDGE` (`Gi0/1`) | `203.0.113.2` | `R-ISP` (`Gi0/0`) | `203.0.113.1` | `203.0.113.0/30` |
| **Mạng Internet mô phỏng (`SW-ISP`)** | `R-ISP` (`Gi0/1`) | `8.8.8.1` | `SW-ISP` (`Gi0/1`) | — | `8.8.8.0/24` |
| **Dải IP cấp cho SSTP VPN** | `VPN-SSTP` (`192.168.99.25`) | `172.16.50.1` | `REMOTE-CLIENT` (Tunnel) | `172.16.50.10 – .50` | `172.16.50.0/24` |

---

## 3. Bảng địa chỉ IP các Máy chủ, Thiết bị mạng & Đầu cuối

| Nhóm thiết bị | Tên thiết bị | Loại thiết bị | Địa chỉ IP | Subnet Mask | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Máy chủ nội bộ (`VLAN 99`)** | `INTERNAL-SRV` | Server-PT | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` | `192.168.99.20` |
| **Máy chủ nội bộ (`VLAN 99`)** | `DHCP-SRV-1` (Active) | Server-PT | `192.168.99.11` | `255.255.255.0` | `192.168.99.1` | `192.168.99.20` |
| **Máy chủ nội bộ (`VLAN 99`)** | `DHCP-SRV-2` (Standby) | Server-PT | `192.168.99.12` | `255.255.255.0` | `192.168.99.1` | `192.168.99.20` |
| **Máy chủ nội bộ (`VLAN 99`)** | `AD-DNS-SRV` (`corp.local`) | Server-PT | `192.168.99.20` | `255.255.255.0` | `192.168.99.1` | `127.0.0.1` / `.20` |
| **Máy chủ nội bộ (`VLAN 99`)** | `VPN-SSTP` | Server-PT | `192.168.99.25` | `255.255.255.0` | `192.168.99.1` | `192.168.99.20` |
| **IP Quản trị Switch L2** | `SW-ACC-TECH` | 2960-24TT | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` | — |
| **IP Quản trị Switch L2** | `SW-ACC-HR` | 2960-24TT | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` | — |
| **IP Quản trị Switch L2** | `SW-ACC-FIN` | 2960-24TT | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` | — |
| **IP Quản trị Switch L2** | `SW-ACC-SALE` | 2960-24TT | `192.168.40.11` | `255.255.255.0` | `192.168.40.1` | — |
| **IP Quản trị Switch L2** | `SW-ACC-SRV` | 2960-24TT | `192.168.99.13` | `255.255.255.0` | `192.168.99.1` | — |
| **Thiết bị ngoài Internet (`SW-ISP`)** | `DNS-SERVER` | Server-PT | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` | `8.8.8.8` |
| **Thiết bị ngoài Internet (`SW-ISP`)** | `WEB-SERVER` | Server-PT | `8.8.8.10` | `255.255.255.0` | `8.8.8.1` | `8.8.8.8` |
| **Thiết bị ngoài Internet (`SW-ISP`)** | `REMOTE-CLIENT` | Laptop / PC | `8.8.8.100` | `255.255.255.0` | `8.8.8.1` | `8.8.8.8` |

---

## 4. Bảng đấu nối cổng chi tiết trên tầng Access, Distribution (3650), Wi-Fi & Biên ISP (`SW-ISP`)

### Đấu nối thiết bị đầu cuối, AP & máy chủ trên tầng Access
| Switch Access | Cổng Switch | Thiết bị đấu nối | Chế độ cổng / VLAN | Bảo mật cổng |
| :--- | :--- | :--- | :--- | :--- |
| `SW-ACC-TECH` | `Fa0/1 – Fa0/23` | `PC-TECH-1`, `PC-TECH-2`... | Access / `VLAN 10` | PortFast, BPDU Guard, DHCP Snooping (Untrusted), DAI |
| `SW-ACC-TECH` | `Fa0/24` | `AP-OFFICE` (`Port 0`) | Access / `VLAN 50` (`WIFI`) | Tách riêng VLAN 50 cho Wi-Fi văn phòng, DHCP Snooping & DAI |
| `SW-ACC-HR` | `Fa0/1 – Fa0/24` | `PC-HR-1`, `PC-HR-2`... | Access / `VLAN 20` | PortFast, BPDU Guard, DHCP Snooping (Untrusted), DAI |
| `SW-ACC-FIN` | `Fa0/1 – Fa0/24` | `PC-FIN-1`, `PC-FIN-2`... | Access / `VLAN 30` | PortFast, BPDU Guard, DHCP Snooping (Untrusted), DAI |
| `SW-ACC-SALE` | `Fa0/1 – Fa0/24` | `PC-SALE-1`, `PC-SALE-2`... | Access / `VLAN 40` | PortFast, BPDU Guard, DHCP Snooping (Untrusted), DAI |
| `SW-ACC-SRV` | `Fa0/1` | `INTERNAL-SRV` (`192.168.99.10`) | Access / `VLAN 99` | PortFast, BPDU Guard |
| `SW-ACC-SRV` | `Fa0/2` | `DHCP-SRV-1` (`192.168.99.11`) | Access / `VLAN 99` | `ip dhcp snooping trust` |
| `SW-ACC-SRV` | `Fa0/3` | `DHCP-SRV-2` (`192.168.99.12`) | Access / `VLAN 99` | `ip dhcp snooping trust` |
| `SW-ACC-SRV` | `Fa0/4` | `AD-DNS-SRV` (`192.168.99.20`) | Access / `VLAN 99` | PortFast, BPDU Guard |
| `SW-ACC-SRV` | `Fa0/5` | `VPN-SSTP` (`192.168.99.25`) | Access / `VLAN 99` | PortFast, BPDU Guard |

### Quy hoạch Access Point & Thiết bị không dây (Wi-Fi Văn phòng – VLAN 50)
| Thiết bị | Giao diện | Đấu nối tới | Chế độ / Địa chỉ IP | Thông số cấu hình Wi-Fi & ACL |
| :--- | :--- | :--- | :--- | :--- |
| **AP-OFFICE** | `Port 0` | `SW-ACC-TECH` (`Fa0/24`) | Access / `VLAN 50` (Bridge L2) | Thuộc `VLAN 50` (`WIFI`), tách biệt khỏi các VLAN có dây |
| **WLAN-LAPTOP-1** | `Wireless0` | `AP-OFFICE` (`Wireless0`) | DHCP (`192.168.50.50 – .149`) | **SSID:** `CORP-OFFICE-WIFI` \| **WPA2-PSK** \| **ACL:** Chỉ ra Internet & DNS (`192.168.99.20`), chặn truy cập nội bộ |

### Đấu nối Uplink Trunk giữa 5 Access Switch và 2 Distribution Switch (3650)
| Access Switch | Cổng Access Switch | Cổng trên `SW-DIST1` (3650) | Cổng trên `SW-DIST2` (3650) | Chế độ Trunk & Trust |
| :--- | :--- | :--- | :--- | :--- |
| `SW-ACC-TECH` | `Gi0/1` $\rightarrow$ Dist1 / `Gi0/2` $\rightarrow$ Dist2 | `GigabitEthernet1/0/1` | `GigabitEthernet1/0/1` | Trunk 802.1Q (`10,20,30,40,50,99`), DHCP Snooping & DAI Trust |
| `SW-ACC-HR` | `Gi0/1` $\rightarrow$ Dist1 / `Gi0/2` $\rightarrow$ Dist2 | `GigabitEthernet1/0/2` | `GigabitEthernet1/0/2` | Trunk 802.1Q (`10,20,30,40,50,99`), DHCP Snooping & DAI Trust |
| `SW-ACC-FIN` | `Gi0/1` $\rightarrow$ Dist1 / `Gi0/2` $\rightarrow$ Dist2 | `GigabitEthernet1/0/3` | `GigabitEthernet1/0/3` | Trunk 802.1Q (`10,20,30,40,50,99`), DHCP Snooping & DAI Trust |
| `SW-ACC-SALE` | `Gi0/1` $\rightarrow$ Dist1 / `Gi0/2` $\rightarrow$ Dist2 | `GigabitEthernet1/0/4` | `GigabitEthernet1/0/4` | Trunk 802.1Q (`10,20,30,40,50,99`), DHCP Snooping & DAI Trust |
| `SW-ACC-SRV` | `Gi0/1` $\rightarrow$ Dist1 / `Gi0/2` $\rightarrow$ Dist2 | `GigabitEthernet1/0/5` | `GigabitEthernet1/0/5` | Trunk 802.1Q (`10,20,30,40,50,99`), DHCP Snooping & DAI Trust |

### Đấu nối cụm mạng ngoài phía ISP (`SW-ISP` – `2960-24TT`)
| Switch Biên | Cổng `SW-ISP` | Thiết bị đấu nối | Loại cáp | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `SW-ISP` | `Gi0/1` | `R-ISP` (`Gi0/1`) | Copper Straight-Through | Uplink lên Router ISP (`8.8.8.1`) |
| `SW-ISP` | `Fa0/1` | `DNS-SERVER` (`8.8.8.8`) | Copper Straight-Through | Máy chủ DNS phía mạng ngoài |
| `SW-ISP` | `Fa0/2` | `WEB-SERVER` (`8.8.8.10`) | Copper Straight-Through | Máy chủ Web kiểm thử NAT/PAT |
| `SW-ISP` | `Fa0/3` | `REMOTE-CLIENT` (`8.8.8.100`) | Copper Straight-Through | Thiết bị giả lập kết nối từ Internet / SSTP VPN |